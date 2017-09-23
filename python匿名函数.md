在Python中，对匿名函数提供了有限支持。

`
map(lambda x: x*x, [1, 2, 3, 4, 5, 6, 7, 8, 9])
[1, 4, 9, 16, 25, 36, 49, 64, 81]
`

lambda x: x*x相当于：
````
def f(x)：
  return x*x
````

关键字lambda表示匿名函数，冒号前面的x表示函数参数。

匿名函数有个限制，就是只能有一个表达式，不写return，返回值是该表达式的结果。

返回函数的时候，也可以返回匿名函数：
````
myabs = lambda x: -x if x < 0 else x
myabs(-1)
1
````