装饰器@decorator

#### 作用：可以极大地简化代码，避免每个函数编写重复性代码。

```
def f1(x):
  return x*2
def new_fn(f):
  def fn(x):
    print 'call' + f.__name__ + '()'
    return f(x)
  return fn
```
使用方法1：
```
g1 = new_fn(f1)
print g1(5)
```

使用方法2：
```
f1 = new_fn(f1) # f1的原始定义函数被彻底隐藏
print f1(5)
```
### Python内置的@语法就是为了简化装饰器调用
```
@new_fn                                 def f1(x):
def f1(x):               =>               return x*2
  return x*2                            f1 = new_fn(f1)
```

#### 有时需要让装饰器自适应任何参数定义的函数，可以利用Python的*args和**kw，保证任意个数的参数总是能正常调用。

##### 编写带有参数的decorator
```
def log(prefix):
  def log_decorator(f):
    def wrapper(*args, **kw):
      print '[%s] %s()...' % (prefix, f.__name__)
      return f(*args, **kw)
    return wrapper
  return log_decorator

@log('DEBUG')
def test():
  pass
print test()

[DEBUG] test()...
None
```