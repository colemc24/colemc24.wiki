# **Iteration**

These tags repeatedly run blocks of code, similar to many iterating functions in C/C++.

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **for**
Typically uses ```for variable in range/set/collection``` syntax. The available [`forloop`](https://shopify.dev/api/liquid/objects/for-loops) object can be used inside the for loop tags to access attributes of its parent loop. An ***optional*** ```{% else %}``` statement at the end of the `for` provides code to execute if the loop does not run. Like in C/C++, the tag ```{% break %}``` causes a loop to stop iterating, and the tag ```{% continue %}``` causes te loop to skip to the next iteration. Use the `reversed` tag in the loop's arguments to reverse the order of the iteration through the loop.

### Syntax:
```liquid
{% for i in (1..5) %}
{% for product in collection.products %}
{% for item in array %}
```
```liquid
{% for product in collection.products %}
    {{ product.title }}
    {% else %}
        The collection is empty.
{% endfor %}
```

### Parameters:
 - `limit:x`
   - Limits the loop to the specified number of iterations (`x`).  
 - `offset:x`
   - Begins the loop at the specified index (`x`).

```liquid
<!-- if array = [1,2,3,4,5,6] -->
{% for item in array offset: 2 limit: 2 %}
    {{ item }}
{% endfor %}
```

> If 2 loops use the same iterator, you can start a loop where the last loop left off, just pass the keyword `continue` as an offset:
```liquid
<!-- if array = [1,2,3,4,5,6] -->
{% for item in array limit: 3 %}
    {{ item }}
{% endfor %}
{% for item in array limit: 3 offset: continue %}
    {{ item }}
{% endfor %}
```

 - `range`
   - Defines a range of numbers to iterate through, and look like ```(start..end)```.

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **cycle**
Loops through a group of strings and prints them in the order that they were passed as arguments. Each time `cycle` is called the next string argument is printed, though it can only be used within for loops. 
```liquid
{% cycle "one", "two", "three" %}   ==> one
{% cycle "one", "two", "three" %}   ==> two
{% cycle "one", "two", "three" %}   ==> three
{% cycle "one", "two", "three" %}   ==> one
```

Uses for cycle include:
 - Applying odd/even classes to rows in a table
 - Applying a unique class to the last product thumbnail in a row

Additionally, `cycle` accepts a "cycle group" argument in case you have multiple unrelated `cycle` blocks. This allows each statement to have a name, and each named group to operate independantly of one another allowing for total control over the execution sequence. If no name is supplied for the statement, then it is assumed that multiple calls with the same parameters are the same group.
```liquid
{% cycle 'group 1': 'one', 'two', 'three' %}   ==> one
{% cycle 'group 1': 'one', 'two', 'three' %}   ==> two
{% cycle 'group 2': 'one', 'two', 'three' %}   ==> one
{% cycle 'group 2': 'one', 'two', 'three' %}   ==> two
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **tablerow**
A loop that generates an HTML table. The loop must be wrapped in the opening and closing `<table></table>` HTML tags. The available [`tablerow`](https://shopify.dev/api/liquid/objects/tablerow) object can be used inside the tablerow loop tags to access attributes of its parent loop. 

### Syntax:
The following tablerow loop will generate a table all of the products in the collection in HTML:
```html
<table>
    {% tablerow product in collection.products %}
    {{ product.title }}
    {% endtablerow %}
</table>
```
```html
<table>
  <tr class="row1">
    <td class="col1">
      Cool Shirt
    </td>
    <td class="col2">
      Alien Poster
    </td>
    <td class="col3">
      Batman Poster
    </td>
    <td class="col4">
      Bullseye Shirt
    </td>
    <td class="col5">
      Another Classic Vinyl
    </td>
    <td class="col6">
      Awesome Jeans
    </td>
  </tr>
</table>
```

### Parameters:
 - `cols`
   - Defines how many columns the table should have. ex:
```liquid
{% tablerow product in collection.products cols:2 %}
    {{ product.title }}
{% endtablerow %}
```
 - `limit`
   - Identical to for loop parameter; exits the `tablerow` loop after a specific index.
 - `offset`
   - Identical to for loop parameter; Starts the `tablerow` loop after a specific index.
 - `range`
   - Identical to for loop parameter; Defines a range of numbers to loop through and look like ```(start..end)```.