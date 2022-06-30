# Simple Selectors

These selectors grab elements by name, id, and class.

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## Element Selector

To get all HTML elements of the same element name, your selector is simply the tag without the angle brackets `< >`. To get all `<p>` elements in an HTML DOM and make their text red and centered, it would look like this:
```css
p {
  text-align: center;
  color: red;
}
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## ID Selector

The ID Selector uses the ID attribute of an HTML element to select it for styling; since each element's ID must be ***unique*** this will select ***exactly 1 element***. To select an element ID, write a hash (`#`) character, followed by the ID of the element.
```css
#para1 {
  text-align: center;
  color: red;
}
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## Class Selector

The class selector selects all HTML elements belonging to the specified class, if an element belongs to more than 1 class, it will recieve styles from both classes. To select by class attribute you simply put a period (`.`) character, followed by the class name.
```css
.center {
  text-align: center;
  color: red;
}
```

You can also specifiy that only specific HTML elements should be affected by the class style:
```css
p.center {
    text-align: center;
    color: red;
}
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## Universal Selector

The universal selector (`*`) selects all HTML elements on the page.
```css
* {
  text-align: center;
  color: blue;
}
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## Grouping Selectors

If multiple elements have the same style definitions, we can group them together seperated by commas:
```css
h1, h2, p {
  text-align: center;
  color: red;
}
```