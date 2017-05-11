Require strong parameters in controller, for col_a and col_b of the card table:

```
 private

  def card_params
   params.require(:card).permit(:col_a, :col_b)
end
```
