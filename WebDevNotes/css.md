# **CSS Notes**
### Cole McAnelly | 5/26/2022 | [Guide](https://www.w3schools.com/css/css_intro.asp)

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->

CSS, or "*Cascading Style Sheets*", is the language we use to style a Web page. [HTML](html.md) was never intended to contain tags for formatting a web page--it was designed to describe ***the content*** of the page with tags like ```<p>``` and ```<div>```--so when tags like `<font>` and color attributes were added to HTML, it made it very difficult to style webpages. To solve this problem W3C created CSS, which seperated a pages style and its content, allowing for easier readability, quicker templating, and better looking webpages. There are 3 ways to apply CSS to a webpage:

1. **External CSS** = Can style a whole website by changing 1 file (Cascading priority).
2. **Internal CSS** = Can style a single page if it has a unique style (Cascading priority).
3. **Inline CSS** = Can style a single element to apply unique styles/features (Top priority).

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Syntax**

CSS consists of 'selectors' which identify the element you want to style, and are followed by various 'key-value' declarations--seperated by semicolons--inside braces `{ }`. This example will make all paragraph (`<p>`) elements center-aligned and the color red.
```css
p {
    color: red;
    text-align: center;
}
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Selectors**

A CSS *selector* selects the HTML element(s) you want to style, and can be divided into 5 categories.

 - [Simple Selectors](./css-selectors/simple.md) = Select elements based on name, id, class
 - [Combinator Selectors](./css-selectors/combinator.md) = Select elements based on a specific relationship between them
 - [Pseudo-class Selectors](./css-selectors/pseudo-class.md) = Select elements based on a certain state
 - [Pseudo-elements Selectors](./css-selectors/pseudo-element.md) = Select and style a part of an element
 - [Attribute Selectors](./css-selectors/attribute.md) = Select elements based on an attribute or attribute value

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Styles**

Almost every HTML element can be customized in so many different ways, a few of the main ways elements are customized are listed below:

- ***Backgrounds*** = Change the background of an element (Shorthand: `background:`).
  - Color
  - Image
  - Size
  - More.
- ***Borders*** = Set the style of the border (Shorthand: `border: width style color`).
  - Width
  - Color
  - Sides
  - Radius
  - More. 
- ***Margins*** = Creates space ***around an element***, outside of its border.
  - Can set for each individual side: `margin-top`, `margin-right`, `margin-bottom`, and `margin-left`.
  - Can use shorthand:
    - `margin: top right bottom left`
    - `margin: top right/left bottom`
    - `margin: top/bottom right/left`
    - `margin: all`
- ***Padding*** = Creates space ***around an element's content***, inside of its border.
  - Padding will add to the specified `width` (undesirable) unless the [`box-sizing: border-box`]() property is used.
  - Can set for each individual side: `padding-top`, `padding-right`, `padding-bottom`, and `padding-left`.
  - Can use a shorthand keyword: `padding`. (Indentical to margins).
- ***Height/Width*** = Sets the height and width of an element.
  - Can use `max-width` to prevent scrolling left-right on smaller screens.
- ***Outline*** = A line drawn **outside** an elements border to draw additional attention to it.
  - Identical syntax to `border`
  - Not part of the elements dimensions (width and height are not affected), thus it might overlap with other content.
- ***Text*** = Change many different elements about how text looks and feels.
  - Color: Text color, background color
  - Alignment: Set where the text sits, and which direction its written in.
  - Decoration: Strikethrough/underline/overline, color, solid/dashed/dotted/etc, and thickness. 
    - (Shorthand: `text-decoration: line color style thickness`)
  - Transformation: Uppercase, lowercase, capitalize first letter of every word, etc.
  - Spacing: Indentation, letter spacing, word spacing, white space, and line height.
  - Shadows: Horizontal and vertical length, amount of blur, color of shadow
  - Fonts, Italics, Bold and more
- 


> The 'box-model' refers to the collective idea of using *margins*, *borders*, *padding*, and content to affect the overall size of an element.

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## ****
