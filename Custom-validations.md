custom validation formula:
```
validate :my_validation

private

def my_validation
  if test_case # anything you want to test
    errors.add(:attribute, "error message")
  end
end
```



