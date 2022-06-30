# **HTML Notes**
### Cole McAnelly | 5/26/2022 | [Guide](https://www.w3schools.com/html/html_intro.asp)

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->

HTML, or "*Hyper Text Markup Language*", is the standard markup language for creating web pages, and is primarily focused on describing the content on the web page, rather than how it looks, which is better suited for [CSS](css.md). HTML consists of elements, which are declared with various opening `<>` and closing tags `</>`, which essentially just tell the browser what kind of content is between that set of tags. In fact, this page (written in markdown `.md`) is a good example of what you can do with HTML, as markdown is just html with shorter notation and a few styles applied. HTML will feel similar to someone who has used any word processor before, just instead of using buttons to define content, you will use tags on either side of that content.  

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Basic**

All HTML documents must start with a document type declaration, to tell the browser with markup language and version its using. For HTML5 the doc-type declaration is very simple `<!DOCTYPE html>`. The actual document begins with `<html>` and ends with `</html>`. Other elements can be created very easily with the following tags:

 - Headings: `<h1>` to `<h6>` tags
```html
<h1>This is heading 1</h1>
<h2>This is heading 2</h2>
<h3>This is heading 3</h3>
```
 - Paragraphs: `<p>` tag
```html
<p>This is a paragraph.</p>
<p>This is another paragraph.</p>
```
 - Links: `<a>` tag
```html
<a href="https://www.tamu.edu">I am an Aggie</a>
```
 - Images: `<img>` tag. The source (`src`), alternative text (`alt`), `width`, and `height` are provided as [`attributes`](#attributes).
```html
<img src="w3schools.jpg" alt="W3Schools.com" width="104" height="142">
```

You can view any pages source HTML with the 'inspect element' command, which is `F12` on most keyboards.

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Elements**

An HTML element is defined by a start tag, some content, and an end tag. Some elements have no content (like the break element `<br>`), these elements are called empty elements and don't have an end tag. Unless an element is an empty element, **do not skip the end tag** it creates many unexpected results.
```html
<p>This is a paragraph with lots of text</p>
<!-- Element VS Empty Element -->
<br>
```

> For a complete list of all available HTML tags, visit this [HTML Tag Reference](https://www.w3schools.com/tags/default.asp).

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Attributes**

All HTML elements can have ***attributes*** which provide additional information about that element, attributes are always specified in the start tag and are formatted in a `name="value"` pair.
 - The `style` attribute can be used on most elements, but CSS is better for handling styles than inline style attributes are.
 - The `lang` attribute should *always* be included in the `<html>` tag.
 - The `title` attribute defines some extra information which is displayed as a tooltip when a use mouses over an element.
 - The `target` attribute for links (`<a>`), specifies where to open the link:
   - `_self` = Opens the link in the same window/tab (default)
   - `_blank` = Opens the link in a new window/tab
   - `_parent` = Opens the link in the parent frame (?)
   - `_top` = Opens the link in the full body of the window (?)

## **Text**

Headings `<h1>` always have some whitespace before and after each elements, and even though each heading has a pre-defined size, you can change that using styles. A paragraph element `<p>` is very similar to the heading elements, and will also remove all whitespace around elements, to prevent this you can use the `<pre>` tag to denote pre-formatted text. There are many various tags that can be used to format and display special types of text, a few can be seen below:
 - `<b>` = Bold text
 - `<strong>` = Important text
 - `<i>` = Italic text
 - `<em>` = Emphasized text
 - `<mark>` = Marked Text
 - `<small>` = Smaller text
 - `<del>` = Deleted text (strikethrough)
 - `<ins>` = Inserted text
 - `<sub>` = Subscript text
 - `<sup>` = Superscript text

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Favicon**

A favicon is a small image displayed next to the title in the browser tab, any image can be used and you can create your own on pages like [favicon.cc](https://www.favicon.cc/). To include it in your webpage, put the image in your directory, then in your `<head>` element, beneath your `<title>`, create a `<link>` element like so:
```html
<head>
  <title>My Page Title</title>
  <link rel="icon" type="image/x-icon" href="/favicon.ico">
</head>
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Block and Inline Elements**

Depending on what type of element it is, every HTML element has a default display value, either ***block*** or ***inline***.  

***Block elements*** always start on a new line, and browsers automatically add a margin before and after the element, they always take up the full available width and will stretch as far left and right as it can. Two block elements commonly used are: `<p>` and `<div>`.  

***Inline elements*** do not start on a new line, and only takes up as much width as necessary, an example would be the `<span>` element which can be used inside of paragraphs and will be almost unnoticable. Typically span element can be used to access data using JS or CSS that would not apply to the rest of the paragraph, etc.

> Inline elements cannot contain block elements

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Classes**

The `class` attribute can be used to create identical styled elements. Multiple elements can share the same class making styling with CSS much easier, as you can make the CSS selector the class name and style all elements with that class accordingly.
```html
<style>
.city {
  background-color: tomato;
  color: white;
  padding: 10px;
}
</style>

<h2 class="city">London</h2>

<h2 class="city">Paris</h2>

<h2 class="city">Tokyo</h2>
```

HTML elements can even belong to more than 1 class which will style the element according to both classes, to do so just seperate the class names with a space in the `class` attribute of the element.

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **IDs**

The HTML `id` attribute is used to specify a unique id for ***one*** html element, you cannot have more than one element share the same id in a document. These IDs can also be leveraged in both JS and CSS allowing for the selection of one element which can be very useful. This can also be useful for longer webpages where IDs can act as bookmarks on the page allowing the creator to add links with a reference to that sections specific ID for ease of navigation.
```html
<style>
#city-a {
  background-color: tomato;
  color: white;
  padding: 10px;
}

#city-b {
  background-color: brown;
  color: purple;
  padding: 10px;
}
</style>

<h2 id="city-a">London</h2>

<h2 id="city-b">Paris</h2>
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Head**

The HTML `<head>` element is placed between the `<html>` tag and the `<body>` tag and acts as a container for the following elements, known as '*metadata*' which is not displayed:
 - `<title>`
   - Defines the title of the webpage 
   - Shown in the browser's title & favorites bar
   - ***Very important for Search Engine Optimization:*** used by the browser to decide the order of search results.
 - `<style>`
   - Define the style information for a HTML page
 - `<link>`
   - Defines the relationship between the current document and any external source.
   - Most often used to link to external style sheets
 - `<meta>`
   - Specify the character set, page description, keywords, author of document, and viewport settings
   - Not displayed on the page, but are used by:
     - Browsers to know how to display content and reload the page
     - Search Engines with the keywords to rank search results
```html
<meta charset="UTF-8">                                                  <!-- Character set used -->
<meta name="keywords" content="HTML, CSS, JavaScript">                  <!-- Keywords for search engines -->
<meta name="description" content="Free Web tutorials">                  <!-- Description of your web page -->
<meta name="author" content="John Doe">                                 <!-- Author of a page -->
<meta http-equiv="refresh" content="30">                                <!-- Refresh the document every 30 seconds -->
<meta name="viewport" content="width=device-width, initial-scale=1.0">  <!-- Set viewport to make page format on all devices -->
```
 - `<script>`
   - Used to define client-side JavaScript
 - `<base>`
   - Specifies a base URL and/or target for all relative URLs in a page
```html
<head>
  <base href="https://www.google.com/" target="_blank">     <!-- Default -->
</head>

<body>
<a href="/webhp">HTML base Tag</a>                          <!-- Search -->
</body>
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Responsive**
For more information about Responsive Web Design please check out the section in my notes about [CSS](css.md)

A responsive web design is about creating web pages that look good on all devices, and will automatically adjust for different screen sizes and viewports. Reponsive Web Design is about leveraging HTML and CSS to automatically resize, hide, shrink, or enlarge a website to make it look good on all devices. To start creating a responsive web page, you must first set the viewport which tells the browser how to deal with most content in a responsive manner:
```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

Can also use CSS Frameworks like [Bootstrap](https://www.w3schools.com/bootstrap/bootstrap_ver.asp) and [W3.CSS](https://www.w3schools.com/w3css/default.asp) to easily create responsive web pages.

### Images
You can create responsive images to make images scale nicely to any browser size. When using the `width` property, you can use percentages to make the image responsive, but sometimes if the image is smaller than the specified size, it will scale up; to prevent this you can use the `max-width` property to scale the image down if need be, but never up.

### Text
Text can be sized using `px`, but it can also be sized using the `vw` unit which means "viewport width" which will responsively resize the font size to fit all browsers nicely (`1vw` is equal to 1% of the viewport width).

### Media Queries
Using media queries you can completely change the way a page looks on different size browsers by setting max-width properties on the styles in CSS.

> Personal Thought: Probably easier to design for mobile first, and write HTML accordingly, as mobile will have everything inline-centered and no columns, just like HTML. After that use CSS to style the sections of HTML to look good on desktop.

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Semantics**

Semantic elements are simply elements with a meaning, or where the name of the element tells something about what is inside of it.
 - non-semantic: `<div>` and `<span>` (They tell you nothing about its contents)
 - semantic: `<form>`, `<table>`, and `<article>` (Clearly define the content inside of it)

Among block-level semantic tags, there are 2 main types: 'Sectioning elements', and 'Semantic Flow elements'. Some examples of semantic elements that can be used to define the pages contents within are shown below:

 - ***Sectioning:*** Create a distinct section inside the HTML DOM, treated as seperate blocks and can have their own headers/footers.
   - `<article>` = "independent, self-contained content"
   - `<aside>` = Indirectly related to surrounding content, like a sidebar
   - `<nav>` = Element defines a set of navigation links
   - `<section>` = "A section is a thematic grouping of content, typically with a heading."
 - ***Semantic Flow:*** Have semantic meaning, but don't create their own distinct blocks, and thus cannot have headers/footers
   - `<main>` = Specifies the main content of a document
   - `<header>` = "A container for introductory content or a set of navigational links". Heading elements (`<h1>` - `<h6>`) or logo.
   - `<footer>` = Typically contains: Authors, Copywrite, contant info, sitemap, 'back to top' links, related documents
   - `<audio>` = For audio embeds
   - `<figure>` = Self-contained content, like illustrations, diagrams, photos, code listings, etc
   - `<figcaption>` = Defines a caption for a `<figure>` element, and typically the first or last child of that `<figure>` element.
   - `<details>` = Defines addtional details that the user can view or hide
   - `<mark>` = Defines marked/highlighted text
   - `<summary>` = Defines visible heading for a `<details>` element
   - `<time>` = Defines a date/time

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Entities**

Some characters are reserved for HTML, like the `<` and `>` characters, if you were to try to use them in HTML output, it is possible they could be mistaken for tags. *Character Entities* are used to display reserve characters in HTML, and look very distinct:
```html
&entity_name;
<!-- OR -->
&#entity_number;
```
To display a less than sign `<` we would write `&lt;` or `&#60;`, preferably the number variant, as some browsers struggle with supporting all entity names.

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## ****

###### Left off [here](https://www.w3schools.com/tags/ref_eventattributes.asp)