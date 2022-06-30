# **Control Flow**

These conditional statements are very similar to C syntax, with a few additional conditions.

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **if**
Executes a block of code only if a condition is `true`.
```liquid
{% if product.title == "Awesome Shoes" %}
  These shoes are awesome!
{% endif %}
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **unless**
The opposite of `if`: executes only if a condition is **not** met.
```liquid
{% unless product.title == "Awesome Shoes" %}
  These shoes are not awesome.
{% endunless %}
```
Is the same as writing:
```liquid
{% if product.title != "Awesome Shoes" %}
  These shoes are not awesome.
{% endif %}
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **elsif / else**
Adds more conditions ***inside*** an `if` or `unless` block.
```liquid
{% if customer.name == "kevin" %}
  Hey Kevin!
{% elsif customer.name == "anonymous" %}
  Hey Anonymous!
{% else %}
  Hi Stranger!
{% endif %}
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **case / when**
Similar to C/C++ switch statement, executesa particule block of code when a variable equals a specified value. `case` initializes the statement and `when` statements define the various conditions. An ***optional*** `else` statement at the end of the `case` provides code to execute if none of the conditions are met.
```liquid
{% assign handle = "cake" %}
{% case handle %}
  {% when "cake" %}
     This is a cake
  {% when "cookie", "biscuit" %}
     This is a cookie
  {% else %}
     This is not a cake nor a cookie
{% endcase %}
```