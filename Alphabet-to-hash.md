array to hash
http://stackoverflow.com/questions/2943422/in-ruby-how-do-i-make-a-hash-from-an-array
Range to array:
```
("a".."z").to_a
# => ["a", "b", "c", "d", "e", "f", "g", "h", "i", "j", "k", "l", "m", "n", "o",
 "p", "q", "r", "s", "t", "u", "v", "w", "x", "y", "z"]

```
```
arr = [[1, "a"], [2, "b"], [3, "c"]]     

hash = {}
arr.each do |x|
   key = x[0]
   val = x[1]
   hash[key] = val
end 
 puts hash
# => {1=>"a", 2=>"b", 3=>"c"}
```
[The Bastards Book of Ruby: Collections](http://ruby.bastardsbook.com/chapters/collections/)
[Using range as a key in a hash](https://www.ruby-forum.com/topic/148494)
```
=======================
```
#('a'..'z').to_a.collect { |v| [v.id, v] }
#('a'..'z').to_a.each_with_index {|v, i| x[i] = v}


#arr = ["a", "b", "c"]
#h = arr.each_with_object({}) { |v,h| h[v] = f(v) }

#a = ["a", "b", "c"].collect { |v| [v, v*2] } # => {"a"=>"aa", "b"=>"bb", "c"=>"cc"}
#p Hash[*a.flatten] # => {1=>2, 2=>4, 3=>6}


words = ["a", "b", "c"]
words.each { |word| frequencies[word] += 1 } 

```
[Несколько полезных ruby-трюков, которые (возможно) улучшат ваш код](https://habrahabr.ru/post/257151/)