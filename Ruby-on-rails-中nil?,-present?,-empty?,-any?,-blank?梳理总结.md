####nil?,empty?,any?是ruby的方法 present?,blank?是rails的方法###

####nil? 用来判断对象是否存在####

####empty?和any? 一般用来判断数组和Hash或者对象集合，不同的是两个方法的判断结果是相反的；比如字符串是否为空串，数组Hash里边儿是否有值，其实简单可以理解成判断对象长度是否为0####

####blank? 相当于同时满足nil?和empty?####

####present? 和 blank?判断结果是相反的####

##代码演示：##

```Ruby
(1) “”.nil? => false; false.nil? => false; nil.nil? => true; [].nil? => false; {}.nil? => false; 0.nil? => false
(2)””.present? => false; false.present? => false; nil.present? => false; {}.present? => false; [].present? => false; 0.present? => true
(3)””.empty? => true; {}.empty? => true; [].empty? => true; false.empty? => error; nil.empty? => error; 0.empty? => true
(4)””.any? => error; {}.any? => false; [].any? => false; false.any? => error; nil.any? => error; 0.any? => error 
(5)””.blank? => true; nil.blank? => true; false.blank? => true; [].blank? => true; {}.blank? => true; 0.blank? => false
```