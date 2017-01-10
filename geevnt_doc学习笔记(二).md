## API Reference

### 基本用法
版本号
```python
print(gevent.__version__)
```

### Greenlet对象
Greenlet是个轻量级的预定协作单元

要启动一个greenlet, 将目标方法和参数传入Greenlet构造方法并调用start()方法:
```python
>>> g = Greenlet(myfunction, 'arg1', 'arg2', kwarg1=1)
>>> g.start()
```

或使用类方法spawn()来实现相同的功能:
```python
>>> g = Greenlet.spawn(myfunction, 'arg1', 'arg2', kwarg1=1)
```

要继承Greenlet, 重载其`_run()`方法并在`__init__`初始化函数中调用`Greenlet.__init__(self)`. 另外,如果`_run()`方法会抛出异常,  重载`__str()__`方法是个不错的主意:这样当异常堆栈产生时会以字符串的形式被打印出来

**注意: 不要重载run()方法**

### Greenlet类结构

- Greenlet.__init__(run=None, *args, **kwargs)
    ```
	构造函数
    参数:	
        args – 传入run方法的参数.
        kwargs – 传入run方法的关键字参数.
        run – 调用对象运行. 当没设置时, 对象的_run()方法会被触发(典型用于继承).

    1.1b1版本的变化: 构造器的run参数会先确认对象是否为callable对象. 在之前的版本中, 传入一个非callable对象会导致greenlet生成失败
	```


- Greenlet.value
	```
    greenlet执行成功后, 保存函数产生的返回值.否则(执行失败), 返回None

    提示

    回忆下当调用kill()方法时, 会认为greenlet执行成功并返回GreenletExit异常对象. 因此GreenletExit异常将会作为返回值
	```

- Greenlet.exception
    ```
	greenlet执行失败后, 保存函数产生的异常对象.否则(执行成功情况), 返回None
	```

- Greenlet.ready()
	```
	当greenlet结束执行时返回true.

	1.1版本的变化: 此方法只保证返回true或false值(比如1表示true,空字符串表示false), 而不是True或False字面量
	```

- Greenlet.successful()
	```
    当greenlet执行成功且没有抛出异常时返回true

    提示

	当greenlet被默认的GreenletExit异常杀死时是认为成功的.也就是说, GreenletExit不被认为是异常错误

    注意

    此方法只保证返回true或false值(比如1表示true,空字符串表示false), 而不是True或False字面量
	```

- Greenlet.start()
	```
    安排greenlet在事件循环中执行
	```

- Greenlet.start_later(seconds)
	```
    安排greenlet在事件循环中seconds秒后执行
	```

- Greenlet.join(timeout=None)
	```
    等待直到greenlet结束或超时.无论何种情况返回None
	```

- Greenlet.get(block=True, timeout=None)
	```
    返回greenlet执行结果或再次抛出异常

	当block=False,如果greenlet依然存活,则抛出gevent.Timeout异常. 当block=True,取消当前greenlet在事件循环中的设定,直到返回结果或超时. 对于后一种情况, 抛出gevent.Timeout异常. 
	```

- Greenlet.kill(exception=GreenletExit, block=True, timeout=None)
	```
    在greenlet中生成异常(应该指GreenletExit).

	当blcok=True(默认情况下),会等待greenlet执行结束或超时; 当block=False, 当前的greenlet会被取消在事件循环中的设定    

    这个方法总是返回None并且不会生成错误.

	注意
	根据执行的greenlet和事件循环的状态不同, 当greenlet恢复执行时异常可能会,也可能不会立即生成. 异常可能会在后续的green调用,或者退出时生成, 或者根本不生成. 对于1.1的版本, 一个异常延后生成的例子是greenlet已经调用sleep(0)方法;而对于greenlet已经调用sleep(0.1)方法时, 异常则是立即生成

	参数:
	exception (type) – greenlet中要生成的异常类型. 默认为GreenletExit,表明greenlet成功结束.

	0.13.0版本中block默认为True.

	1.1a2版本中, 如果greenlet从来没有被执行, kill()方法将会阻止其再执行
	```

- Greenlet.link(callback)
	```
	连接回调函数到greenlet的完成上

	作为实例参数的callback函数将会在greenlet死亡时被调用. 一个callable对象将会在自己的greenlet上被调用
	```

- Greenlet.link_value(callback)
	```
	类似于link()方法, 但callback函数只会在greenlet成功执行后被调用
	```

- Greenlet.link_exception(callback)
	```
	类似于link()方法, 但callback只会在greenlet由于一个未处理的异常而死亡时被调用
	```

- Greenlet.rawlink(callback)
	```
	当greenlet执行后注册一个可调用对象

	作为参数的callback将被实例对象调用

    注意
	callable对象将在HUB greenlet中被调用
	```

- Greenlet.unlink(callback)
	```
    删除由link()或rawlink()设置的callback回调
	```

### Bool上下文
Greenlet对象有个bool值(内部实现了`__nonzero__`或`__bool__`方法), 当前存活时表示为true

一个可能的用法:
```python
>>> g = gevent.spawn(...)
>>> while g:
       # do something while g is alive
```

### 原生gevent方法
当继承Greenlet时,也拥有了switch()和throw()方法. 但这些方法不应当在应用中调用,因为它们很容易使greenlet永久的取消注册. 请使用高阶的安全类, 比如Event和Queue.

### Spawn工具类
- spawn(function, *args, **kwargs): 创建并触发function的调用.可通过gevent.spawn或Greenlet.spawn调用.

	参数被传入到`Greenlet.__init__()`方法中

	1.1b1版本变化: 如果一个函数不是可调用, 会立刻抛出TypeError,而不是生成一个greenlet再抛出TypeError
- spawn_later(seconds, function, *args, **kwargs): 


