# Rails ActiveRecord Custom Validations  
* [Rusrails: Валидации ActiverRecord](http://rusrails.ru/active-record-validations)  
* [Hackernoon: Performing custom validations in Rails ](https://hackernoon.com/performing-custom-validations-in-rails-an-example-9a373e807144)  
* [Medium: A quick guide to model errors in Rails](https://medium.com/@rfleury2/a-quick-guide-to-model-errors-in-rails-965e2be3ac93)   

* We write validations in the Model, it's the right place to add them in Rails.
* Typically you make custom validation a private method (not accessible outside of the current class (model)).
* Errors, if there are any, "live" in the errors array  
* If an error message got added to the errors array (are present there), a validation fails. That’s all that .valid? (in rails console) actually does: it runs the validations, lets them add in the errors to the errors array, and at the end it returns true or false based on weather the array is empty (true if the array is empty, false otherwise). So in your custom validation, all you have to do is add an error to make the object invalid and therefore fail validations.
* test_case is any condition you are testing out to see if it’s true or not. If it’s true, then validation fails. In this case it will call errors.add  

Custom validation formula:
```
validate :my_validation

private

def my_validation
  if test_case # anything you want to test
    errors.add(:attribute, "error message")
  end
end
```
for instance, here is my custom validation from flashcards:
```
  validate :fields_equal?

  private

  def fields_equal?
    if self.original_text.to_s.downcase == self.translated_text.to_s.downcase
      errors.add(:original_text, "Не может совпадать с ответом")
      errors.add(:translated_text, "Не может совпадать с вопросом")
    end
  end
```
We can also make validations that are not attached to any attribute at all. In this case, instead of adding errors to specific attribute, we add them to :base. This error is not attached to any attribute, it’s just a general error on an object. Example:

```
validate :no_users_on_monday, :on  => :create

private

def validate :no_users_on_monday
  if Time.now.wday == 1
    errors.add(:base, "No users on mondays!")
  end
end
```
Checking validations and errors on the Rails console:
```
c = Card.new(:field_1 => "someword", field_2 => "someword")
c.valid? # returns false or true
c.errors.full_messages # see all error messages
c.errors # look at the errors themselves
```
## How to show only one validation error message per attribute
* [Rails: how to show only one validation error message per attribute](https://medium.com/@stebo/rails-how-to-show-only-one-validation-error-message-per-attribute-37b931a60447)