# Combinators

A combinator is something that explains the relationship between the selectors. A CSS selector and contain multiple simple selectors, between the simple selectors, we can include a combinator.

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## Descendant Selector (` `)

The descendant selector matches all elements that are ***descendants*** of a specified element. The following example selects all paragraph `<p>` elements inside `<div>` elements: 
```html
<style>
    div p {
        color: blue;
    }
</style>

<div>
    <p>BLUE</p>
    <p>BLUE</p>
</div>
<p>NOT BLUE</p>
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## Child Selector (`>`)

The child selector selects all elements that are the ***direct children*** of a specified element. The following example selects all `<p>` elements that are children of a `<div>` element:
```html
<style>
    div > p {
        background-color: yellow;
    }
</style>

<div>
    <p>YELLOW</p>
    <section>
        <p>NOT YELLOW</p>
    </section>
    <p>YELLOW</p>
</div>
<p>NOT YELLOW</p>
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## Adjacent Sibling Selector (`+`)

The adjacent sibling selector is used to select an element that is ***directly after*** another specfic element; siblings must have the same parent, and "adjacent" means *immediately following*. The following example selects the first `<p>` element that are placed immediately after `<div>` elements:
```html
<style>
    div + p {
        background-color: yellow;
    }
</style>

<div>
    <p>NOT YELLOW</p>
</div>
<p>YELLOW</p>
<p>NOT YELLOW</p>
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## General Sibling Selector (`~`)

The general sibling selector is used to select any elements that are next siblings of a specific element; siblings must have the same parent, and "general" means that it can be ***any elements*** following the specific element. The following example selects all `<p>` elements that are next siblings of `<div>` elements: 
```html
<style>
    div ~ p {
        background-color: yellow;
    }
</style>

<p>NOT YELLOW</p>
<div>
    <p>NOT YELLOW</p>
</div>
<p>YELLOW</p>
<p>YELLOW</p>
```