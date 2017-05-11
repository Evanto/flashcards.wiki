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
@comment = @post.comments.create(params.require(:comment).permit(:body))

Empty on Nil gives NoMethodError: Running ... on something that is nil will throw a NoMethodError. That is where .blank? comes in.


VCR syntax
```
VCR.use_cassette 'cassette_name' do

   some code

end
```
Running .empty? on something that is nil will throw a NoMethodError.