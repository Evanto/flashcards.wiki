## # 00. Introducing Blocks 
Let's look at one simple operation in Ruby, and then refactor in into a block:
```
puts 5 + 6
=> 11
```
Let's replace numbers with variables:
```
a = 5
b = 6
puts a + b
=> 11
```
```
addition = lambda {|a, b| return a + b }
puts addition.call(5, 6)
```
