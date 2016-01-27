###Map###
多用于要对数组的每个元素进行操作，原始数组元素不会改变，返回操作后的新数组(不过当需要遍历hash的时候本人还是喜欢用map来操作)
map简介写法和语义分析:
现在有对每个字符串儿转换成大写的操作:
```ruby
array.map(&:upcase) 等价于 array.map do{|name| name.upcase} 
```
从字面意思可以看出&:相当于数组里的每个元素。
####如果想深究一下&:到底在整个过程起的什么作用看看这哥们儿的总结:####
http://www.jb51.net/article/57124.htm
###Each###
常用做普通数组的循环操作，也可以对循环的元素进行表达式操作(不过有对每个元素操作的需求建议还是用map)，原数组不会改变，返回的是原始数组
如果只是纯粹的遍历数组，显示元素each绝对是首选
注：通过each衍生出来很多迭代方法如：
```ruby
eason_with_index,each_key,each_value,foreach
```
###Select###
相当于一个数组的过滤器，返回一个新的数组，如果没有一个符合表达式的元素则返回一个空的数组
```ruby
(1..8).select { |x| x % 2 == 0 } #=> [2, 4, 6, 8]
```
###Inject###
一个累加器的作用本人学术尚浅没用过
```ruby
[1, 2, 3, 4].inject(0) { |result, element| result + element } # => 10 有兴趣的可以看看这哥们儿总结的
```
http://biyeah.iteye.com/blog/1286449

###Collect###
可以说它是map的别名函数用法和map一样具体作用是从集合中获得各个元素传递给block，block返回的结果生成新的集合
```ruby
a = [1,2,3,4,5]   b = a.collect{|x| 10*x} puts b    => 10,20,30,40,50 
```
切记它返回的是每个元素经过表达式处理之后的值，并不是一个集合

###Detect###
如果有让集合返回第一个满足表达式的需求时用Detect
```ruby
array = [2,4,6,8] 返回第一个被2整除的元素 array.Detect{|a| a%2==0}  => 返回第一个元素2
```

###Reduce###
将数组变成一个值后返回,具体返回什么值根据自己的表达式而定
```ruby
array = [1,2,3,4]  array.reduce(:+) 返回10
```

###Group_by###
根据表达式组成map
```ruby
langs.group_by { |lang| lang[0] } #=> {"r"=>["ruby"], "p"=>["python", "perl”]}
a=%w(chenxiao chenmin chensiheng xiaochen liyulong)
 a.group_by{|item| item.index("chen") != nil}
false=>["liyulong"], true=>["chenxiao", "chenmin", "chensiheng", "xiaochen”]
```

###Times###
有对特定代码进行N次操作的需求建议使用times
```ruby
10.times{p “code”}
```