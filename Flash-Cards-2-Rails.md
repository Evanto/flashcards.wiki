Override default association name: make it so that a post belongs to a "creator" instead of a "user" at the ActiveRecord level:
```
class Post < ActiveRecord::Base
belongs_to :creator, foreign_key: 'user_id', class_name: 'User'
end
```
Rails console: Set a foo variable to the last expression's result 
```
foo = _
```
Creating an associated object: create a new @comment object that belongs to an existing @post object.
@comment = ...(params.require(:comment).permit(:body))
```
@comment = @post.comments.create(params.require(:comment).permit(:body))
```

Empty on Nil gives NoMethodError: Running ... on something that is nil will throw a NoMethodError. That is where .blank? comes in.

Minitest: Run all integration tests with verbose output

rake ... TESTOPTS='-v'
```
rake test:integration TESTOPTS='-v'
```
Resque inline

Call a Resque worker from the Rails console and monitor it inline:
```
Resque.inline = true
```
Hashes

Given a hash, make it possible to access it both as
moo[:test]
and
moo["test"]

moo = {test: bla}....
```
moo = {test: bla}.with_indifferent_access
```

Link_to helper: create a link to the new category path, with the title "Create a new category"
```
<%= link_to "Create a new category", new_category_path %>
```
Iterate over ActiveRecord query results:
```
Account.where(attribute: 'value').find_each do |account|

  puts account_id

end
```

Testing routes from the console: from the console, find the users path:
```
app.users_path
```





VCR syntax
```
VCR.use_cassette 'cassette_name' do

   some code

end
```
Running .empty? on something that is nil will throw a NoMethodError.