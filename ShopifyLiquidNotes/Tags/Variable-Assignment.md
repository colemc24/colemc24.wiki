# **Template**


These Variable tags create new liquid variablse to be used within liquid templates and loops.

<!-- ------------------------------------------------------------------------- ASSIGN -------------------------------------------------------------------------- -->
## **assign**

Creates a new named variable.

### Syntax:
```liquid
{% assign myVar = 3 %}
```
> Wrap values in quotation marks `" "` to save it as a string variable.
```liquid
{% assign foo = "bar" %}
{{ foo }}
```
Output:
```

bar
```

* * *
<!-- ------------------------------------------------------------------------- ------ -------------------------------------------------------------------------- -->
## **capture**

Captures the string inside of the opening and lcosing tags and assigns in to a variable, `capture` always stores values as string variables.
### Syntax:
```liquid
{% capture my_variable %}I am being captured.{% endcapture %}
{{ my_variable }}
```
Output:
```
I am being captured.
```

Using `capture`, you can create complex strings using other variables as parameters, very similar to string templates in other languages like python and JavaScript.
```liquid
{% assign favorite_food = "pizza" %}
{% assign age = 35 %}

{% capture about_me %}
I am {{ age }} and my favorite food is {{ favorite_food }}.
{% endcapture %}

{{ about_me }}
```
Output:
```
I am 35 and my favourite food is pizza.
```

* * *
<!-- ------------------------------------------------------------------------- ------ -------------------------------------------------------------------------- -->
## **increment**

Creates and outputs a new number variable with initial value `0`. On subsequent calls, it increases its value by 1 and outputs the new value.

### Syntax:
```liquid
{% increment my_counter %}
{% increment my_counter %}
{% increment my_counter %}
```
Output:
```
0
1
2
```

> Variables created with `increment` are independant from variables created with `assign` and `capture`, even with the same name.
```liquid
{% assign var = 10 %}
{% increment var %}
{% increment var %}
{% increment var %}
{{ var }}
```
Output:
```

0
1
2
10
```

* * *
<!-- ------------------------------------------------------------------------- ------ -------------------------------------------------------------------------- -->
## **decrement**

Creates and outputs a new number variable with initial value `-1`. On subsequent calls, it decreases its value by 1 and outputs the new value.

### Syntax:
```liquid
{% decrement variable %}
{% decrement variable %}
{% decrement variable %}
```
Output:
```
-1
-2
-3
```
> Like `increment`, variables created with `decrement` are independant from variables created with `assign` and `capture`, even with the same name.
