## 介绍

### monkey patch
python标准库中的一些网络或IO方法是同步阻塞调用的, gevent的monkey模块提供了对这些对象进行包装, 转换成异步调用的方式. 
如果想要全部包装, 可以直接调用
```python
from gevent import monkey
monkey.patch_all()
```

### 事件循环
不像普通的轮询方式进行阻塞和等待socket操作, gevent采用了底层操作系统的事件派发机制(select, poll等)来处理事件.
不像其他的网络库, gevent隐形的,通过一个很巧妙的greenlet启动了事件循环, 没有reactor, 也看不到run()或dispatch()方法. 当gevent API中的方法要阻塞时, 其会获取一个`gevent.hub.Hub`实例对象, 这个对象控制整个事件循环. 如果没有Hub实例对象, 框架会自动创建一个. 

libev提供的事件循环是底层系统默认最快的polling机制 

### 多任务协作
greentlet运行在同一个线程中并预定的合作. 这就是说除非一个greenlet放弃控制, 否则其他greenlet得不到机会运行. 这对于IO操作不是问题, 但如果是高CPU负载的操作, 或者在调用IO阻塞方法时绕过libev事件循环就需要特别注意. 

### 微线程
gevent.spawn()方法会通过Greenlet类实例生成greenlet对象并调用其start()方法. start()方法会在当前greenlet放弃控制权后被触发. 如果当前没有活跃的greenlet, 它们就会以无序的方式一个个被触发. 

如果执行方法在执行过程中抛出了异常, 它并不会脱离greenlet的控制, 而会打印出异常堆栈信息. 
```python
>>> gevent.spawn(lambda : 1/0)
>>> gevent.sleep(1)
Traceback (most recent call last):
 ...
ZeroDivisionError: integer division or modulo by zero
<Greenlet at 0x7f2ec3a4e490: <function <lambda...>> failed with ZeroDivisionError
```

堆栈信息是在greenlet死亡时异步打印到sys.stderr中的

Greenlet实例有许多有用的方法:
- join – 等待直到greenlet退出
- kill – 终止greenlet的执行
- get – 获取greenlet的返回值或抛出异常并杀死greenlet

可以通过继承Greenlet类并重载`__str__`方法来格式化堆栈信息

要继承green.Greenlet, 可以重载`gevent.Greenlet._run()`方法并在`__init__`方法中调用`Greenlet.__init__`方法:
```python
class MyNoopGreenlet(Greenlet):

    def __init__(self, seconds):
        Greenlet.__init__(self)
        self.seconds = seconds

    def _run(self):
        gevent.sleep(self.seconds)

    def __str__(self):
        return 'MyNoopGreenlet(%s)' % self.seconds
```

Greenlet可被另一个greenlet同步终止. 终止greenlet会抛出GreenletExit异常. 
```python
>>> g = MyNoopGreenlet(4)
>>> g.start()
>>> g.kill()
>>> g.dead       #True
```

gevent.greenlet.GreenletExit及其子类异常处理方式不同于其他异常. 抛出GreenletExit并不会被认为是异常状态, 因此不会打印异常堆栈. GreenletExit可通过get方法获取, 而不是抛出异常. 

kill方法也可以接收其他自定义异常并抛出
```python
>>> g = MyNoopGreenlet.spawn(5) # spawn() creates a Greenlet and starts it
>>> g.kill(Exception("A time to kill"))
Traceback (most recent call last):
 ...
Exception: A time to kill
MyNoopGreenlet(5) failed with Exception
```

kill方法还可以接收一个timeout参数,用于greenlet在等待超时后退出.注意kill方法并不保证目标greenlet不会忽略异常(比如, greenlet会捕获异常).因此,一个好的方法是给kill方法传递timeout参数(否则, greenlet在执行kill操作时可能永久阻塞)  

### 超时
gevent API中的多数方法是同步的, 会一直阻塞当前的greenlet直到操作完成. 比如, kill方法会一直等待目标greenlet死亡并返回(在0.13.0版本前默认是异步的). 这些方法的多数都有`block=False`关键字.
并且, 许多同步方法都有timeout参数, 用于方法阻塞的超时设置(比如gevent.event.Event.wait(),gevent.Greenlet.join(), gevent.Greenlet.kill(), gevent.event.AsyncResult.get()等等).

socket和SSLObject对象也可以通过settimeout方法来设置超时

如果没有timeout参数或方法, 可通过Timeout类在任意地方设置超时