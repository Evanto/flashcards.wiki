## # 00. Introducing Blocks 
Let's look at one simple operation in Ruby, and then refactor in into a block:
```
puts 5 + 6
# => 11
```
Let's replace numbers with variables:
```
a = 5
b = 6
puts a + b
# => 11
```
```
addition = lambda {|a, b| return a + b }
puts addition.call(5, 6) 
# => 11
```
`lambda` is the most commonly used word to create a block in Ruby. Looks like a method, but there's no class or object. A block is like a method, but one that isn’t associated with any object. Are blocks objects? Yes, like almost everything else in Ruby, they are. Let’s examine blocks more closely.

As you can see, this block has an `object_id`, belongs to the class `Proc` (which is what a block is called in Ruby), which is itself a subclass of `Object`.
```
empty_block = lambda { }
puts empty_block.object_id
puts empty_block.class
puts empty_block.class.superclass
# => 
69868682528720
Proc
Object
```


