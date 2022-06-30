# **Template**

These 'template' tags tell Liquid where to disable processing for comments or non-Liquid markup, and how to establish relations among template files. Overall adding more functionality and ease to liquid coding.

<!-- -------------------------------------------------------------------------- LIQUID ------------------------------------------------------------------------- -->
## **liquid**
This tag can enclose multiple other tags within one set of delimeters, to allow for writing more easily readable and writable liquid code.

### Syntax:
```liquid
{% liquid
case section.blocks.size
when 1
  assign column_size = ''
when 2
  assign column_size = 'one-half'
when 3
  assign column_size = 'one-third'
else
  assign column_size = 'one-quarter'
endcase %}
```
> Because only one set of `{%` and `%}` delimiters are used within a liquid tag, you ***cannot*** use `{{` and `}}` delimiters inside a `liquid` block, you must
> `echo` instead.

* * *
<!-- -------------------------------------------------------------------------- ECHO -------------------------------------------------------------------------- -->
## **echo**
Identical to using the double curly brace delimiters `{{` and `}}`, `echo` outputs and renders an expression in HTML and even supports [`filters`](../liquid#filters), except it works inside `liquid` tags.

### Syntax:
```liquid
{% liquid
for product in collection.products
  echo product.title | capitalize
endfor
%}
```

* * *
<!-- ------------------------------------------------------------------------- RENDER -------------------------------------------------------------------------- -->
## **render**
Inserts the rendered content of another template within the current template. The code within the included template ***does not*** have access to the variables assigned using [`variable tags`](VariableAssignment) within the template and, cannot be accessed by outside code.

### Syntax:
```liquid
{% render "template-name" %}
```
> Note: you don't need to write the files .liquid extension in the render tag.

### Parameters:
Variables can be passed into the included file as parameters on the `render` tag, using a key-value system.

```liquid
{% assign my_foo = "foo" %}
{% render "filename", foo: my_foo, bar: "bar" %}
```
 - `with`:
   - A single object can be passed to a template by using the `with` and optional `as` parameters.
   - In this example `featured_product` will be sent to the included template with the name `product`.
```liquid
{% assign featured_product = all_products["product_handle"] %}
{% render "product" with featured_product as product %}
```
 - `for`
   - A template can be rendered once for each value of an object array by using the `for` and optional `as` parameters.
   - In this example, the template will be rendered once for each variant of the product, each time being sent with the name `variant`.
```liquid
{% assign variants = product.variants %}
{% render "product_variant" for variants as variant %}
```
> When using the `for` parameter, the [`forloop`](https://shopify.dev/api/liquid/objects/for-loops) object is accessible ***within the included template***.

* * *
<!-- ------------------------------------------------------------------------- COMMENT ------------------------------------------------------------------------- -->
## **comment**
This tag allows you to leave unrendered code inside a liquid template. Any text between the tags will not be executed.

### Syntax:
```liquid
{% assign verb = "turned" %}
{% comment %}
{% assign verb = "converted" %}
{% endcomment %}
Anything you put between {% comment %} and {% endcomment %} tags
is {{ verb }} into a comment.
```

* * *
<!-- --------------------------------------------------------------------------- RAW --------------------------------------------------------------------------- -->
## **raw**
This tag temporarily disables tag processing. This is good when generating certain content that uses a conflicting syntax like Mustache or Handlebars.

### Syntax:
```liquid
{% raw %}
In Handlebars, {{ this }} will be HTML-escaped, but {{{ that }}} will not.
{% endraw %}
```
