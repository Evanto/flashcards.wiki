I tried to delete all selfs in this model file, didn't notice any changes. Why should we use self here? Is it necessary? What rule tells us we should use it here?

 * [card.rb](https://github.com/Evanto/flashcards/blob/master/app/models/card.rb)

`class Card < ApplicationRecord`
  `validates :original_text, :translated_text, presence: { message: 'Все поля должны быть заполнены!' }`
  `validate  :fields_equal?`
  `validate  :set_review_date_to_now`

  `private`

  `def fields_equal?`
    `if self.original_text.to_s.downcase == self.translated_text.to_s.downcase`
      `errors.add(:original_text, "Не может совпадать с ответом")`
      `errors.add(:translated_text, "Не может совпадать с вопросом")`
    `end`
  `end`

  `def set_review_date_to_now`
     `self.review_date = Time.current`
  `end`

`end`