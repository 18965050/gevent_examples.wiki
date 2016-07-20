## 介绍
gevent是个基于libev的并发库, 给实时网络和并发任务提供了简洁的API接口

## 核心

### greenlets
在gevent中用到的主要模式是Greenlet, 它是以C扩展模块形式接入Python的轻量级协程。 Greenlet全部运行在主程序操作系统进程的内部，但它们被协作式地调度。。**在任何时刻，只有一个协程在运行. **这与multiprocessing或threading等提供真正并行构造的库是不同的。 这些库轮转使用操作系统调度的进程和线程，是真正的并行

### 同步和异步执行
并发的核心思想在于，大的任务可以分解成一系列的子任务，后者可以被调度成同时执行或异步执行，而不是一次一个地或者同步地执行。两个子任务之间的切换也就是上下文切换。
在gevent里面，上下文切换是通过yielding来完成的. 在下面的例子里， 我们有两个上下文，通过调用gevent.sleep(0)，它们各自yield向对方。
```python
import gevent

def foo():
    print('Running in foo')
    gevent.sleep(0)
    print('Explicit context switch to foo again')

def bar():
    print('Explicit context to bar')
    gevent.sleep(0)
    print('Implicit context switch back to bar')

gevent.joinall([
    gevent.spawn(foo),
    gevent.spawn(bar),
])

# 输出
Running in foo
Explicit context to bar
Explicit context switch to foo again
Implicit context switch back to bar
```

下图将控制流形象化，就像在调试器中单步执行整个程序，以说明上下文切换如何发生。
![调用流程](attachment/img/1/flow.gif)

gevent真正的能力在于我们把它用于网络和IO相关的功能,相互之间协调的工作
```python
import time
import gevent
from gevent import select

start = time.time()
tic = lambda: 'at %1.1f seconds' % (time.time() - start)

def gr1():
    # Busy waits for a second, but we don't want to stick around...
    print('Started Polling: ', tic())
    select.select([], [], [], 2)
    print('Ended Polling: ', tic())

def gr2():
    # Busy waits for a second, but we don't want to stick around...
    print('Started Polling: ', tic())
    select.select([], [], [], 2)
    print('Ended Polling: ', tic())

def gr3():
    print("Hey lets do some stuff while the greenlets poll, at", tic())
    gevent.sleep(1)

gevent.joinall([
    gevent.spawn(gr1),
    gevent.spawn(gr2),
    gevent.spawn(gr3),
])

# 输出
Started Polling:  at 0.0 seconds
Started Polling:  at 0.0 seconds
Hey lets do some stuff while the greenlets poll, at at 0.0 seconds
Ended Polling:  at 2.0 seconds
Ended Polling:  at 2.0 seconds
```

一个比较综合的例子,定义一个task函数,它是不确定的(并不能保证相同的输入输出).在这种情况运行task函数的作用只是暂停其执行几秒钟的随机数.
```python

import gevent
import random

def task(pid):
    """
    Some non-deterministic task
    """
    gevent.sleep(random.randint(0,2)*0.001)
    print('Task', pid, 'done')

def synchronous():
    for i in range(1,10):
        task(i)

def asynchronous():
    threads = [gevent.spawn(task, i) for i in xrange(10)]
    gevent.joinall(threads)

print('Synchronous:')
synchronous()

print('Asynchronous:')
asynchronous()

# 输出
Synchronous:
Task 1 done
Task 2 done
Task 3 done
Task 4 done
Task 5 done
Task 6 done
Task 7 done
Task 8 done
Task 9 done
Asynchronous:
Task 1 done
Task 6 done
Task 5 done
Task 0 done
Task 9 done
Task 8 done
Task 7 done
Task 4 done
Task 3 done
Task 2 done
```

在同步的情况所有任务都会顺序的运行,当每个任务执行的时候导致主程序 blocking.
程序重要的部分是包装起来的函数gevent.spawn , 它是Greenlet的线程. 初始化的greenlets储存在一个数组threads ,然后提交给 gevent.joinall函数,然后阻塞当前的程序去运行所有greenlets.只有当所有greenlets停止的时候程序才会继续运行.

要注意的是异步的情况程序是无序的,异步的执行时间是远少于同步的.事实上同步去完成每个任务停止2秒的话,结果是要20秒才能完成整个队列.在异步的情况最大的运行时间大概就是2秒,因为每个任务的执行都不会阻塞其他的任务.

一个更常见的情况,是从服务器上异步获取数据,请求之间 fetch() 的运行时间会给服务器带来不同的负载.
```python
import gevent.monkey
gevent.monkey.patch_socket()

'''
Illustrates synchronous vs asynchronous fetching of a remote file via urllib2
'''

import gevent,  simplejson as json
from urllib.request import urlopen

def fetch(pid):
	response = urlopen('http://json-time.appspot.com/time.json')
	result = response.read()
	json_result = json.loads(result)
	datetime = json_result['datetime']
	
	print('Process: ', pid, datetime)
	return json_result['datetime']

def synchronous():
	for i in range(1, 10):
		fetch(i)
		
def asynchronous():
	threads = []
	for i in range(1, 10):
		threads.append(gevent.spawn(fetch, i))
	gevent.joinall(threads)
	
def main():
	print('Synchronous: ')
	synchronous()
	
	print('Asynchronous: ')
	asynchronous()

if __name__ == '__main__': main()

```
### 确定性
正如之前提到的，greenlets是确定性的．给相同的输入就总会提供相同的输出．例如展开一个任务来比较一个multiprocessing pool和一个gevent pool.
```python
import time

def echo(i):
	time.sleep(0.01)
	return i

def main():
	
	# non deterministic process pool
	from multiprocessing.pool import Pool	
	p = Pool(10)	
	run1 = [a for a in p.imap_unordered(echo, range(10))]
	run2 = [a for a in p.imap_unordered(echo, range(10))]
	run3 = [a for a in p.imap_unordered(echo, range(10))]
	run4 = [a for a in p.imap_unordered(echo, range(10))]
	print(run1, run2, run3, run4)	
	print(run1 == run2 == run3 == run4)
	
	
	# deterministic gevent pool
	from gevent.pool import Pool	
	p = Pool(10)	
	run1 = [a for a in p.imap_unordered(echo, range(10))]
	run2 = [a for a in p.imap_unordered(echo, range(10))]
	run3 = [a for a in p.imap_unordered(echo, range(10))]
	run4 = [a for a in p.imap_unordered(echo, range(10))]
	print(run1, run2, run3, run4)	
	print(run1 == run2 == run3 == run4)

if __name__ == '__main__': main()

# 输出
[1, 7, 0, 3, 2, 4, 6, 5, 8, 9] [9, 0, 6, 8, 5, 2, 1, 7, 3, 4] [4, 0, 2, 6, 8, 7, 3, 5, 9, 1] [6, 3, 0, 1, 2, 9, 5, 4, 7, 8]
False
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9] [0, 1, 2, 3, 4, 5, 6, 7, 8, 9] [0, 1, 2, 3, 4, 5, 6, 7, 8, 9] [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
True
```

虽然gevent通常是可确定的, 但当你和外部的服务比如socket或文件交互时,来源的不确定性会潜入你的程序.因此即使gevent是一种"可确定性的并发"形式, 它们依然和POSIX线程和进程一样会遇到相同的问题(这里指顺序不定).
并发的一个老大难问题是"竞态", 比如两线程/进程依赖同一共享资源但同时需要修改资源的值. 资源的结果会变成依赖执行顺序时间的修改后的值. 这是个问题, 通常我们应该避免竞态的出现, 因为这会让程序行为变成不可确定
解决此问题的方法是避免使用全局状态,全局状态和import时状态的副作用会让你感到很头疼

### 生成线程
gevent提供了一些Greenlet初始化的封装.部分比较常用的模块是:
```python
import gevent
from gevent import Greenlet

'''
Spawning Greenlets
gevent has wrappers around Greenlet initialization
'''

def foo(message, n):
	'''
	Each thread will be passed the message 
	and n arguments after its initialization
	'''
	gevent.sleep(n)
	print(message)
	
def main():
	
	# new Greenlet instance running function foo
	thread1 = Greenlet.spawn(foo, 'Hello', 1)
	
	# gevent wrapper
	thread2 = gevent.spawn(foo, 'Word up!', 2)
	
	# Lambda expression instead of named function
	thread3 = gevent.spawn(lambda x: print(x + 1), 2)
	
	threads = [thread1, thread2, thread3]
	
	# block till all threads are complete
	gevent.joinall(threads)

if __name__ == '__main__': main()

# 输出
3
Hello
Word up!
```

除了用Greenlet的基类，你也可以用Greenlet的子类，重载_run 方法
```python
import gevent
from gevent import Greenlet

'''
Subclass Greenlet and override the _run method
'''

class MyGreenlet(Greenlet):
	
	def __init__(self, message, n):
		Greenlet.__init__(self)
		self.message = message
		self.n = n
		
	def _run(self):
		print(self.message)
		gevent.sleep(self.n)

def main():			
	g = MyGreenlet('Hi There!', 3)
	g.start()
	g.join()


if __name__ == '__main__': main()

# 输出
Hi There!
```

### greenlet状态
像其他编程，Greenlets会以不同的方式失败．一个greenlet可能会抛出一个异常， 失败会使程序停止或者消耗系统很多资源
greenlet内部的状态通常是一个按时间变化的参数.以下几个状态让你可以监听线程的状态
- started -- Boolean值, 表明是否Greenlet已经开始
- ready() -- Boolean值, 表明是否Greenlet已经停止
- successful() -- Boolean值, 表明是否Greenlet已经停止并且没有抛出异常
- value -- 任意，Greenlet返回的值
- exception -- 异常,greenlet内部实例没有被捕抓的异常

```python
import gevent

def win():
	return "you win!"

def fail():
	raise Exception("wee-woo")

def main():
	winner = gevent.spawn(win)
	loser = gevent.spawn(fail)
	
	print(winner.started)		#True
	print(loser.started)		#True
	
	# exceptions that are raised in vegas stay in vegas
	try:
		gevent.joinall([winner, loser])
	except Exception as e:
		print("I never get called")	#这个异常不会被调用, 因为不是主线程抛出的
	
	print(winner.value)		#you win
	print(loser.value)		#None
	
	print(winner.ready())	#True
	print(loser.ready())	#True
	
	print(winner.successful())	#True
	print(loser.successful())	#False
	
	print(loser.exception)		#wee-woo
	
	

if __name__ == '__main__': main()

```

### 程序关闭
当主程序接受到一个SIGQUIT的时候,Greenlets的失败可能会让程序的执行比预想中长时间．这样的结果称为"zombie processes" ，需要让Python解析器以外的程序杀掉．
一个常用的模块是在主程序中监听SIGQUIT事件和退出前调用 gevent.shutdown.
**注: 在gevent-1.1.1版本中已经没有gevent.shutdown()方法. 目前还没找到好的解决方法 **
```python
import gevent
import signal

'''
Listen for SIGQUIT events and invoke gevent.shutdown before exit
'''

def run_forever():
	print("I'm busy, come back later!")
	gevent.sleep(1000)
	
def main():
	gevent.signal(signal.SIGQUIT, gevent.shutdown)
	thread = gevent.spawn(run_forever)
	thread.join()

if __name__ == '__main__': main()

```

### 超时设定
超时是对一推代码或者一个Greenlet运行时间的一种约束.
```python
import gevent
from gevent import Timeout

'''
Illustrates gevent timeout stuff
'''

seconds = 10
time_to_wait = 5

timeout = Timeout(seconds)
timeout.start()

def wait():
	gevent.sleep(10)
	
class TooLong(Exception): pass


def main():
	try:								#方式一: 通过try/except
		gevent.spawn(wait).join()
	except Timeout:
		print("Timeout")
		
	with Timeout(time_to_wait, TooLong):	#方式二: 通过with语句
		gevent.sleep(10)

if __name__ == '__main__': main()

```
另外，gevent同时也提供timeout的参数给各种Greenlet和数据结构相关的调用．例如：
```python
import gevent
from gevent import Timeout

'''
setting timeout args for different calls
'''
def wait():
	gevent.sleep(2)
	
def main():
	timer = Timeout(1).start()
	thread1 = gevent.spawn(wait)
	
	try:
		thread1.join(timeout = timer)
	except Timeout:
		print('Thread1 timed out')
	
	# --
	
	timer = Timeout.start_new(1)
	thread2 = gevent.spawn(wait)
	
	try: 
		thread2.get(timeout = timer)
	except Timeout:
		print('thread2 timedout')
		
	# --
	
	try:
		gevent.with_timeout(1, wait)
	except Timeout:
		print('thread 3 timeout')

if __name__ == '__main__': main()

```

### Monkey patching
我们现在来到了gevent的黑暗面. 直到现在需要推动强大的协程(*coroutin*)模式,前面我也一直避免提到monkey patching. 现在我们来说下monkey patching的黑暗艺术. 如果你注意下, 我们已经触发了monkey.patch_socket()命令, 这完全是个有副作用的命令, 因为它会修改标准库中的socket模块 
```python
import socket

'''
Illustrates monkey patching
'''

print(socket.socket)

print('after monkey patch')
from gevent import monkey
monkey.patch_socket()
print(socket.socket)

import select
print(select.select)
monkey.patch_select()
print('after monkey patch')
print(select.select)

# 输出
<class 'socket.socket'>
after monkey patch
<class 'gevent._socket3.socket'>
<built-in function select>
after monkey patch
<function select at 0x000000000153FF28>

```

python运行时运行很多对象在运行时修改, 包括模块, 类和函数. 这其实很不好因为当出现问题需要进行调试时,由于这个副作用会变得非常困难.除非在极端的情况下当一个库需要通过monkey-patch方式来修改其基本行为. gevent可patching标准库中绝大部分的同步调用, 比如socket, ssl,线程, select模块等等.  

## 数据结构

### 事件
事件是Greenlets内部一种异步通讯的形式
```python
import gevent
from gevent.event import Event

'''
Illustrates the use of events
'''


evt = Event()

def setter():
	'''After 3 seconds, wake all threads waiting on the value of evt'''
	print('A: Hey wait for me, I have to do something')
	gevent.sleep(3)
	print("Ok, I'm done")
	evt.set()
	
	
def waiter():
	'''After 3 seconds the get call will unblock'''
	print("I'll wait for you")
	evt.wait()  # blocking
	print("It's about time")
	
def main():
	gevent.joinall([
		gevent.spawn(setter),
		gevent.spawn(waiter),
		gevent.spawn(waiter),
		gevent.spawn(waiter),
		gevent.spawn(waiter),
		gevent.spawn(waiter)
	])

if __name__ == '__main__': main()

# 输出
A: Hey wait for me, I have to do something
I'll wait for you
I'll wait for you
I'll wait for you
I'll wait for you
I'll wait for you
Ok, I'm done
It's about time
It's about time
It's about time
It's about time
It's about time
```

Event对象的一个扩展AsyncResult,可以让你发送一个值连同唤醒调用.这样有时候调用一个将来或者一个延迟,然后它就可以保存涉及到一个将来的值可以用于任意时间表．

```python
import gevent
from gevent.event import AsyncResult
a = AsyncResult()

'''
Illustrates the use of AsyncResult, which is a deferred
'''

def setter():
	"""
	After 3 seconds set the result of a
	"""
	gevent.sleep(3)
	a.set({'msg':'Hello!'})
	
def waiter():
	"""
	After 3 seconds the get call will unblock after the setter
	sets a value on the AsyncResult
	"""
	print (a.get())

def main():
	gevent.joinall([
		gevent.spawn(setter),
		gevent.spawn(waiter),
		gevent.spawn(waiter),
		gevent.spawn(waiter)
	])

if __name__ == '__main__': main()

#输出
{'msg': 'Hello!'}
{'msg': 'Hello!'}
{'msg': 'Hello!'}
```

### 队列
Queues是一组数据的排序，有常用的 put / get操作，但也可以以另一种方式写入，就是当他们在Greenlets之间可以安全地操作．
例如如果一个Greenlet在队列中取出一个元素，同样的元素就不会被另一个正在执行的Greenlet取出
```python
import gevent, random
from gevent.queue import Queue

"""
Illustrates the use of a queue

Queues are ordered sets of data that have the usual put / get operations 
but are written in a way such that they can be safely manipulated across Greenlets.
For example if one Greenlet grabs an item off of the queue, the same 
item will not grabbed by another Greenlet executing simultaneously.
"""

tasks = Queue()

def boss():
	for i in range(1, 25):
		tasks.put_nowait(i)

def worker(n):
	while not tasks.empty():
		task = tasks.get()
		print('Worker {0} got task {1}'.format(n, task))
		tasktime = random.randint(1, 3)
		gevent.sleep(tasktime)
	print('all tasks finished')

def main():
	gevent.spawn(boss).join()
	
	gevent.joinall([
		gevent.spawn(worker, 'steve'),
		gevent.spawn(worker, 'john'),
		gevent.spawn(worker, 'nancy')		
	])

if __name__ == '__main__': main()

#输出
Worker steve got task 1
Worker john got task 2
Worker nancy got task 3
Worker john got task 4
Worker john got task 5
Worker steve got task 6
Worker nancy got task 7
Worker john got task 8
Worker john got task 9
Worker nancy got task 10
Worker steve got task 11
Worker john got task 12
Worker steve got task 13
Worker nancy got task 14
Worker john got task 15
Worker nancy got task 16
Worker john got task 17
Worker steve got task 18
Worker john got task 19
Worker nancy got task 20
Worker steve got task 21
Worker john got task 22
Worker steve got task 23
Worker steve got task 24
all tasks finished
all tasks finished
all tasks finished
```

Queues也可以在 put或者get的时候阻塞，如果有必要的话．

每个put和get操作也有对应的非阻塞的操作,即put_nowait和 get_nowait, 它们不会抛出gevent.queue.Empty或gevent.queue.Full异常. 

在这个例子中，我们有一个boss同时给工人任务，有一个限制是说队列中不能超过３个工人，这个限制意味着put操作会阻塞当队伍中没有空间．相反的get操作会阻塞如果队列中没有元素可取，也可以加入一个timeout的参数来允许队列带着一个异常gevent.queue.Empty退出，如果在Timeout时间范围内没有工作
```python
import gevent
from gevent.queue import Queue, Empty

'''
this example illustrates a queue that blocks when the queue size reaches 3
the you can pass a timeout to the get method, and if no items show up in the queue in that timeframe
then it will raise an Empty exception
'''

tasks = Queue(maxsize = 3)

def worker(n):
	try:
		while True:
			task = tasks.get(timeout = 1)
			print('worker {0} got task {1}'.format(n, task))
			gevent.sleep(0)
	except Empty:
		print('Tasks all completed')

def boss():
	"""
	Boss will wait to hand out jobs until an individual worker
	is free since th maxsize of the task queue is 3
	"""
	for i in range(1, 10):
		tasks.put(i)
	print('Assigned all tasks for the first iteration')
	
	for i in range(10, 20):
		tasks.put(i)
	print('assigned all tasks for the 2nd iteration')
	
def main():
	gevent.joinall([
		gevent.spawn(boss),
		gevent.spawn(worker, 'timmay'),
		gevent.spawn(worker, 'kyle'),
		gevent.spawn(worker, 'kenny')
	])

if __name__ == '__main__': main()

# 输出
worker timmay got task 1
worker kyle got task 2
worker kenny got task 3
worker timmay got task 4
worker kyle got task 5
worker kenny got task 6
Assigned all tasks for the first iteration
worker timmay got task 7
worker kyle got task 8
worker kenny got task 9
worker timmay got task 10
worker kyle got task 11
worker kenny got task 12
worker timmay got task 13
worker kyle got task 14
worker kenny got task 15
worker timmay got task 16
worker kyle got task 17
worker kenny got task 18
assigned all tasks for the 2nd iteration
worker timmay got task 19
Tasks all completed
Tasks all completed
Tasks all completed
```

### group和pool
一个分组是一群受管理和控制的运行中的greenlets的集合. 当映射成为python的multiprocessing库进行并发派送时会翻倍
```python
import gevent
from gevent.pool import Group

'''
Illustrates the basic usage of Group
'''

def talk(msg):
	for i in range(3):
		print(msg)
		
def main():
	g1 = gevent.spawn(talk, 'foo')
	g2 = gevent.spawn(talk, 'bar')
	g3 = gevent.spawn(talk, 'baz')
	
	group = Group()
	group.add(g1)
	group.add(g2)
	group.join()	#注,当运行此句时所有线程都执行了, 为什么?
	
	group.add(g3)
	group.join()	#没有任务输出

if __name__ == '__main__': main()

# 输出 (在第一次group.join()时)
foo
foo
foo
bar
bar
bar
baz
baz
baz
```

这对于异步任务分组管理非常有用.
如上所述, group对分组的greenlet和采用不同方式收集结果数据的派发任务也提供了一个API

```python
import gevent
from gevent import getcurrent
from gevent.pool import Group

group = Group()

def hello_from(n):
	print('Size of group {0}'.format(len(group)))
	print('Hello from greenlet id: {0}'.format(id(getcurrent())))

def intensive(n):
	gevent.sleep(3 - n)
	return 'task', n

def main():
	
	group.map(hello_from, range(3))
	
	print('Ordered')
	ogroup = Group()
	for i in ogroup.imap(intensive, range(3)):
		print(i)
	
	print('Unordered')
	igroup = Group()
	for i in igroup.imap_unordered(intensive, range(3)):
		print(i)
	

if __name__ == '__main__': main()

# 输出
Size of group 3
Hello from greenlet id: 21643792
Size of group 3
Hello from greenlet id: 21643944
Size of group 3
Hello from greenlet id: 21644096
Ordered
('task', 0)
('task', 1)
('task', 2)
Unordered
('task', 0)
('task', 1)
('task', 2)
```

池用来动态的管理一群有限并发的greenlets. 一般用在网络或IO并发任务中. 
```python
import gevent
from gevent.pool import Pool

pool = Pool(2)

def hello_from(n):
	print("Size: {0}".format(len(pool)))

pool.map(hello_from, range(3))

# 输出
Size: 2		#第一次为1,2
Size: 2		#第二次为2,3
Size: 1		#第三次为3
```

我们使用pool来管理驱动服务, 一个使用poll来管理不同socket的例子是:
```python
from gevent.pool import Pool

'''
Example of a socket server that polls a pool of sockets
'''

class SocketPool(object):
	def __init__(self):
		self.pool = Pool(1000)
		self.pool.start()
		
	def listen(self, socket):
		while True:
			socket.recv()
			
	def add_handler(self, socket):
		if self.pool.full():
			raise Exception('Maximum pool size reached')
		else:
			self.pool.spawn(self.listen, socket)
			
	def shutdown(self):
		self.pool.kill()

```

### 锁和信号量
信号量是greenlets协调和并发控制的低阶原语. 一个信号量有两个方法: acquire和release. 一个信号量每调用acqured或release, 其次数就会加一. 如果信号量值为0,其就会阻塞直到release被调用. 
```python
from gevent import sleep
from gevent.pool import Pool
from gevent.coros import BoundedSemaphore

'''
A bounded semaphore checks to make sure its current value doesn’t exceed its initial value. 
If it does, ValueError is raised. In most situations semaphores are used to guard resources with limited capacity.
number of release() calls - (number of acquire() calls + the value kwarg in the constructor)
'''

sem = BoundedSemaphore(2)

def worker1(n):
	sem.acquire()
	print("Worker: {0} acquired semaphore".format(n))
	sleep(1)
	sem.release()
	print('Worker {0} released semaphore'.format(n))
	
def worker2(n):
	# contextually
	with sem:
		print("Worker: {0} acquired semaphore".format(n))
		sleep(1)
	print('Worker {0} released semaphore'.format(n))
		
def main():
	pool = Pool()
	pool.map(worker1, range(0, 3))
	pool.map(worker2, range(3, 6))

if __name__ == '__main__': main()

# 输出
Worker: 0 acquired semaphore
Worker: 1 acquired semaphore
Worker 0 released semaphore
Worker 1 released semaphore
Worker: 2 acquired semaphore
Worker 2 released semaphore
Worker: 3 acquired semaphore
Worker: 4 acquired semaphore
Worker 3 released semaphore
Worker 4 released semaphore
Worker: 5 acquired semaphore
Worker 5 released semaphore
```

一个信号量值为1时可被当做锁. 锁提供了对greenlet的排他运行. 其通常运行在同一时刻只有一个资源被使用的情况

### Thread Local
gevent运行我们在local上下文中使用数据.其内部实现为全局的查找以greenlet.getcurrent()返回值作为私有名词空间的key
```python
import gevent
from gevent.local import local

'''
Gevent also allows you to specify data which is local to the greenlet context. 
Internally, this is implemented as a global lookup which addresses a private 
namespace keyed by the greenlet's getcurrent() value.
'''
stash = local()
stash.globalstash = 0

def f1():
	stash.f1 = 1
	print(stash.f1, stash.__dict__)
	
def f2():
	stash.f2 = 2
	print(stash.f2, stash.__dict__)
	
	try:
		stash.f1
	except AttributeError as e:
		print('f1 is not local to f2: {0} ({1})'.format(e, stash.__dict__))
	
def main():
	gevent.joinall([
		gevent.spawn(f1),
		gevent.spawn(f2)
	])
	
	print(stash.__dict__)

if __name__ == '__main__': main()

# 输出
1 {'f1': 1}
2 {'f2': 2}
f1 is not local to f2: 'local' object has no attribute 'f1' ({'f2': 2})
{'globalstash': 0}
```
许多web框架使用gevent的thread local来保存HTTP会话对象.

### 子进程
gevent1.0中的subprocess模块是对python subprocess模块的补充. 
```python
import gevent
from gevent.subprocess import Popen, PIPE

def cron():
    while True:
        print("cron")
        gevent.sleep(0.2)

g = gevent.spawn(cron)
sub = Popen(['sleep 1; uname'], stdout=PIPE, shell=True)
out, err = sub.communicate()
g.kill()
print(out.rstrip())

#输出
cron
cron
cron
cron
cron
cron
b'Linux'
```

许多人想混用gevent和multiprocessing, 但一个很大的问题是multiprocessing提供的进程间通信并不是那么好用. 因为基于multiprocessing.Connection的对象(比如Pipe)会潜在的暴露其文件描述符, 而gevent.socket.wait_read 和 wait_write能在进行实际的读/写前很好的配合ready-to-read/ready-to-write事件.
```python
import gevent
from multiprocessing import Process, Pipe
from gevent.socket import  wait_read, wait_write    #Linux gevent版本由此方法

# To Process
a, b = Pipe()

# From Process
c, d = Pipe()

def relay():
    for i in range(10):
        msg = b.recv()
        c.send(msg + " in " + str(i))

def put_msg():
    for i in range(10):
        wait_write(a.fileno())
        a.send('hi')

def get_msg():
    for i in range(10):
        wait_read(d.fileno())
        print(d.recv())

if __name__ == '__main__':
    proc = Process(target=relay)
    proc.start()

    g1 = gevent.spawn(get_msg)
    g2 = gevent.spawn(put_msg)
    gevent.joinall([g1, g2], timeout=1)

#输出
hi in 0
hi in 1
hi in 2
hi in 3
hi in 4
hi in 5
hi in 6
hi in 7
hi in 8
hi in 9
```

### Actors
actor模型是源于Erlang语句的高阶并发模型. 其原理是一群相互独立的actor集合有个公共的由其他actor提供的来源. actor主循环迭代消息并根据对应的行为进行相关的操作.
gevent并不提供actor类型, 但我们可以通过继承Greenlet类并在内部使用Queue对象来模拟
```python
import gevent
from gevent import Greenlet
from gevent.queue import Queue

'''
Actor pattern
'''
	

class Actor(gevent.Greenlet):
	
	def __init__(self):
		self.inbox = Queue()
		Greenlet.__init__(self)
	
	def receive(self, msg):
		'''
		Define in your subclass
		'''
		raise NotImplemented
	
	def _run(self):
		self.running = True
		while self.running:
			msg = self.inbox.get()
			self.receive(msg)

# sample implementation			
class Pinger(Actor):
	def receive(self, msg):
		print(msg, self.inbox)
		pong.inbox.put('ping')
		gevent.sleep(1)
		
ping = Pinger()

class Ponger(Actor):
	def receive(self, msg):
		print(msg, self.inbox)
		ping.inbox.put('pong')
		gevent.sleep(1)
		
pong = Ponger()
	
def main():
	
	ping.start()
	pong.start()
	
	ping.inbox.put('start')
	gevent.joinall([ping, pong])

if __name__ == '__main__': main()

```