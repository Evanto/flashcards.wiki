We write validations in the Model, it's the right place to add them in Rails.
Typically you make custom validation a private method (not accessible outside of the current class (model)).
Errors are present in the errors array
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
We can also make validations that are not attached to any attribute at all. Example:
```
validate :no_users_on_monday, :on  => :create

private

def validate :no_users_on_monday
  if Time.now.wday == 1
    errors.add(:base, “No users on mondays!”)
  end
end
```
Checking validations and errors on the Rails console:
```
c = Card.new(:field_1 => “someword”, field_2 => “someword” )
c.valid? # returns false or true
c.errors.full_messages # see all error messages
```
c.errors # look at the errors themselves
