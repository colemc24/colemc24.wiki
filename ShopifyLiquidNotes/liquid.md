# **Liquid Notes**
### Cole McAnelly | 6/4/2022

## Useful Guides
- [Twilio Studio](https://www.twilio.com/docs/studio/user-guide/liquid-template-language)
- [Liquid Docs](https://shopify.github.io/liquid/)
- [Shopify Docs](https://shopify.dev/api/liquid)
- [Shopify Liquid Examples](https://shopify.github.io/liquid-code-examples/?shpxid=6782095f-88BB-4B77-7032-60B7D0DC6E10)
- [Shopify Liquid "Cheat Sheet"](https://www.shopify.com/partners/shopify-cheat-sheet?shpxid=6782095f-88BB-4B77-7032-60B7D0DC6E10)

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Syntax**
There are two types of markup in Liquid: Output and Tag. Double curly brace delimiters ```{{ }}``` denote output, and curly brace percentage delimiters ```{% %}``` denote tag markup, which handles logic and flow control.  

There are three main features of liquid code:
 - [Objects](#objects)
 - [Tags](#tags)
 - [Filters](#filters)

In liquid, ***any and every line*** of liquid 'code' in your template will print a black line in your rendered HTML. To prevent this, you can include a hyphen in your tag syntax ```{{-```, ```-}}```, ```{%-```, and ```-%}``` to strip whitespace from the left of right side of a rendered tag. If you don't want any of your tags to print whitespace, and as a general rule, you should add hyphens to both sides of all your tags (```{%-```, and ```-%}```).


### **Operators**
Liquid operators are almost identical to C syntax:
|  **Operator**  |         **Meaning**         |                |                             |
|:--------------:|:---------------------------:|:--------------:|:---------------------------:|
|    ```==```    |           Is equal          |    ```!=```    |         Is not equal        |
|     ```>```    |       Is greater than       |     ```<```    |         Is less then        |
|    ```>=```    | Is greater than or equal to |    ```<=```    |   Is less than or equal to  |
|    ```or```    |          Logical OR         |    ```and```   |         Logical AND         |
| ```contains``` |    Does Contain (string)    | ```contains``` | Does Contain (String Array) |

### **Order of Operations**
When tags have multiple logical operators, they are evaluated ***from right to left***. You cannot change the order of evaluation with parenthesis; they are invalid characters in liquid and will prevent the tags from working.
```liquid
{% if true or false and false %}
    true OR (false AND false) ==>
    true OR true ==>
    TRUE
{% endif %}
```
```liquid
{% if true and false and false or true %}
    true and (false and (false or true)) ==>
    true and (false and true) ==>
    true and false ==>
    FALSE
{% endif %}
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Objects**
Liquid objects contain the content that is put into the template. In a theme template, objects are wrapped in double curly braces with the following syntax:
```liquid
{{ object.property }}
```

### **Handles**
Most objects in Shopify (products, collections, blogs, articles, menus) have handles, which can be used to access that specific object's attributes of Liquid objects; for example, a page with the title "About us" can be accessed in liquid using its handle `about-us`. Handles are could be thought of as the name of the specific object, conceptually similar to object names in other languages. To get the handle of a product use `product.handle`. Handles are very similar JavaScript in that they can be access using bracket notation `object["handle"]` or with dot notation `object.handle`

### **Types**
You can initialize liquid variables using ```assign``` or ```capture``` tags.
Liquid objects can be one of six types:
 - **`String`**     = Single or Double quotes: ```{% assign my_string = "Hello World!" %}```.
 - **`Number`**     = Integers and floating points: ```{% assign my_int = 25 %}```
 - **`Boolean`**    = ```{% assign foo = true %}```
 - **`Nil`**        = Special empty value that is returned when there is no results. `Nil` returns false, and will not output anything.
 - **`Array`**      = Direct indexing with `[]` brackets, indexing starts at 0. Negative value count from the end.
 - **`EmptyDrop`**  = Returned if a deleted object is accessed. Check existance of object: ```{% unless pages == empty %}```.

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Tags**
Tags create the logic and control flow for templates, the curly brace percentage delimiters ```{% %}``` and the code inside them do
not produce any output when the template is rendered. This can be used to assign variables and create conditions/loops inside the actual
template.  

Tags can be categorized into various types:
 - [Control Flow](./Tags/ControlFlow#control-flow) 
    = Conditional statements that decide which code gets executed: 
   - [`if`](./Tags/ControlFlow#if)
   - [`unless`](./Tags/ControlFlow#unless)
   - [`elsif/else`](./Tags/ControlFlow#elsif--else)
   - [`case/when`](./Tags/ControlFlow#case--when)
 - [Iteration](./Tags/Iteration#iteration) 
    = Repeatedly run blocks of code:
   - [`for`](./Tags/Iteration#for) 
   - [`cycle`](./Tags/Iteration#cycle) 
   - [`tablerow`](./Tags/Iteration#tablerow) 
 - [Template](./Tags/Template#template) 
    = Provide increased functionality to liquid code and means of establishing relations among other template files.
   - [`comment`](./Tags/Template#comment) 
   - [`raw`](./Tags/Template#raw) 
   - [`liquid`](./Tags/Template#liquid) 
   - [`echo`](./Tags/Template#echo) 
   - [`render`](./Tags/Template#render) 
   - ~~`include`~~ (deprecated, prefer `render`)
 - [Variable Assignment](./Tags/VariableAssignment#variable-assignment) 
    = Create and store new liquid variables.
   - [`assign`](./Tags/VariableAssignment#assign)
   - [`capture`](./Tags/VariableAssignment#capture)
   - [`increment`](./Tags/VariableAssignment#increment)
   - [`decrement`](./Tags/VariableAssignment#decrement)

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Filters**
Filters are incredibly useful tools that change the output of a Liquid object or variable, they are used within output tags ```{{}}``` ***or during variable assignment***, and are separated by the pipe character ```|```. Filters are the way to perform arithmetic and many other types of operations in liquid using filters like `plus`, `minus`, `times`, and even `divided_by`.
```liquid
{{ "my/fancy/url" | append: ".html" }}
```
Output:
```liquid
/my/fancy/url.html
```

Filters can also be chained together by adding additional filter statements--the output of the previous filter will be the input for the next one. There are far too many filters available to list here, but there are good [online references](https://shopify.dev/api/liquid/filters) about filters. Filters can somewhat be divided into subgroups as shown below:
 - [Array filters](https://shopify.dev/api/liquid/filters/array-filters)
 - [Color filters](https://shopify.dev/api/liquid/filters/color-filters)
 - [Font filters](https://shopify.dev/api/liquid/filters/font-filters)
 - [HTML filters](https://shopify.dev/api/liquid/filters/html-filters)
 - [Math filters](https://shopify.dev/api/liquid/filters/math-filters)
 - [Media filters](https://shopify.dev/api/liquid/filters/media-filters)
 - [Metafield filters](https://shopify.dev/api/liquid/filters/metafield-filters)
 - [Money filters](https://shopify.dev/api/liquid/filters/money-filters)
 - [String filters](https://shopify.dev/api/liquid/filters/string-filters)
 - [URL filters](https://shopify.dev/api/liquid/filters/url-filters)
 - [Many more](https://shopify.dev/api/liquid/filters/additional-filters)
