Require strong parameters in controller, for col_a and col_b of the card table:

```
 private

  def card_params
   params.require(:card).permit(:col_a, :col_b)
end
```
Set before action for find_card's show and edit actions:
```
 before_action :find_card, only: [:show, :edit]
```
Validate presence of my_text with a message "Add info!":
```
validates :my_text, presence: { message: 'Add info!' }
```

