[![Guide W3Schools][guide-img]][guide-url]
[![JS Reference][ref-img]][ref-url]

JavaScript is the worlds most popular programming language and used for the web. It is a scripting language with almost no limit on what it can be used for, and throughout the years many ***many*** tools--like runtimes, APIs, and libraries--have been created to extend more functionality to JavaScript. One such example is [NodeJS]() which is an event-driven asynchronous JavaScript runtime, typically used to handle back-end page requests and other, non-visible operations. Other examples of JavaScript APIs include [Vue](), [Angular](), and [React](), which are geared towards front-end design and visual page elements.

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## Strings

JavaScript strings are primitive character strings created by literals, and can be used to template HTML sections, output to the terminal, perform arithmetic operations, and even be searched using Regular Expressions (RegEx). Strings are declared using the keywords `let`, `var`, or `const`, strings objects are redundant and slow, and therefore you should not declare them with the `new` keyword, which would slow down processing time. Strings **immutable** and all string operations actually create a new string with the result.

```js
let mystr = "hello world";              // Do this ...
let word = new String("hello world");   // Not this!
```

[String template literals](https://www.w3schools.com/js/tryit.asp?filename=tryjs_templates_html) allow you to output variables into strings, which can be useful when writing HTML templates.

```js
let user_name = "Cole";
let my_greeting = `<span>Hello ${user_name}!</span>`;   // String template
```

JavaScript will convert `strings` to `numbers` for all numeric operations, except plus (`+`) as it is used for string concatenation:
```js
let x = "100";      // string
let y = "10";       // string
let z = x / y;      // z === 10
let z = x % y;      // z === 0
let z = x * y;      // z === 1000
let z = x ** y;     // z === 100^10
let z = x - y;      // z === 90
let z = x + y;      // z === "10010" (concatenation)
```

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## Numbers

JavaScript Numbers are always 64bit floating point values and are declared identically to strings, as they are a primitive value typically created from literals too. Most JS values have an internal method `.toString()` to convert the value to a string.

```js
let mynum = 24;     // Do not use 'new' to create number objects
this.toString(x)    // Universal object method
```

### Properties:

 - Not a number: `NaN`

```js
isNaN();        // True if not a number
typeof NaN;     // Number
```

 - Infinity: `POSITIVE_INFINITY` and `NEGATIVE_INFINITY`. Returned on Overflow

```js
x = 2 / 0;      // returns:  Infinity
x = -2 / 0;     // returns: -Infinity
```

 - Hexadecimal (Hex): 0-F proceeded by 0x.

```js
let x = 0xFF;   // 255
```

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## Arrays

Arrays are references, so you should ***always*** use the `const` keyword when declaring them; the reference will remain constant but the data is mutable. Do not use the `new` keyword: it will impact perfomance. Elements can be accessed using numeric indeces with brackets `[]` like in C, but not with a string as you would with a hash table, if a string is used, JS will redefine the array to an object. Arrays can have variables of many different types in an array, very similar to a `struct` in C/C++. There are many built-in methods and attributes that can be used when working with arrays.

```js
const myarr = [2020, 2021, 2022, 2023, 2024];   // A-A-A WHOOP!
let len = myarr.length;                         // Built in property
myarr[len] = 2025;                              // Appends '2025' to the back of the array
myarr.push(2025);                               // Built in member function to append value to array
for (let i = 0; i < len; ++i) {...}             // Manually build indexing 'for' loop
myarr.forEach(function);                        // Built in forEach member function to iterate through all items
```

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Dates**

Dates are always objects, declared with `const`; even though time continues the value remains constant.

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## Loops

Reduce accessing/declarating variables, and any calcuations inside loops when possible; every operation slows down iteration time.

```js
for (let i = 0; i < arr.length; i++)    // BAD: calls length property every iteration

let len = arr.length;                   // Declare a variable with the property outside the loop
for (let i = 0; i < len; i++)           // GOOD: doesn't repeatedly call the property
```

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## Objects

In JavaScript, almost everything is an "object"--even numbers, booleans, and strings can be objects if defined using the `new` keyword. "Object Literals" are simply variables that are explicitely declared from a value, and can even contain multiple values by declaring `key : value` pairs. Just like with an `array`, objects are always declared using the `const` keyword and are simply a reference to the object, while the data remains mutable; because of this, the type comparison operator, `===`, will always return `false`. Object attributes do not exist if they have not been declared, and you can create internal methods like "getters" and "setters", just like a `struct` in C/C++.

Properties of an object can be both ***created*** and ***accessed*** 2 different ways; either the 'dot notation' `object.property`, or like you would access a hashmap in C++ `object["key"]`. 'Getters' and 'setters' can also be declared with the `get` and `set` keywords, but are more commonly used for [classes](#classes).

```js
const person = {
    _firstName: "John",
    _lastName: "",
    get fullName() {
        return this._firstName + " " + this._lastName;
    }
    set lastName(name) {
        this._lastName = name;
    }
    fullName: function() {
        return this._firstName + " " + this._lastName;
    }
};
person.lastName = "Doe";
console.log(person.fullName);       // Same as person.fullName(), but provides simpler syntax
```

> Object literals are best suited for explicitely declared, singular objects, and cannot be easily turned into a template.
>
> For multiple objects with the same properties, create an object template using a `class`.

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## Classes:

A JS Class, created with the keyword `class`, is essentially a template for an object which can define properties/methods for an object and be used to create objects. A *constructor*, `constructor()`, is required for every class, if one is not provided an empty constructor will be created. Keywords `get` and `set` can be used in classes, just like with objects, and it is common practice to put an underscore `_` in front of any internal variable names so that getters and setters can be named appropriately. Methods with the keyword `static` cannot be called by any objects created by the class, but rather only called with the class name itself.

```js
class Car {
    constructor(color) { this.color = color; }
    static def() { return "Cars are used to get from location to location faster and more comfortably"; }
}

let rav4 = new Car("silver");
console.log("This works:", Car.def());          // VALID: Called on the original class
console.log("This doesn't:", rav4.def());       // INVALID: Called on an object
```

JavaScript Classes also support inheritance, which can be used with the `extends` keyword; all methods from the parent will be inherited and can be accessed with the keyword `this`. The `super()` method will call the `constructor` of the parent class.

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## Functions

JavaScript functions are defined with the `function` keyword, and you can use either ***function declarations*** or ***function expressions***:

 - Function Declarations have the following syntax:

```js
function foo(param) { /* do something */ }
```

 - Function Expressions store an "anonymous" function in a variable, after initialization the variable name can be used to call the function.

```js
let foo = function(param) { /* do something */ }
```

| **Function Declaration**             | **Function Expression**                      |
|--------------------------------------|----------------------------------------------|
| Allow [Hoisting](#function-hoisting) | Anonymous                                    |
| Global Scope                         | [Arrow Function Syntax](#arrow-functions)    |
|                                      | Allow [Self-Invoking](#self-invoking) (IIFE) |

### Function Hoisting

Function hoisting refers to the concept of a function being lifted to a global scope. This means the function is 'hoisted' to the top of its scope, and can be called before and after it is defined. A function that is not hoisted can only be called after it has been declared and defined as you would expect. Hoisting is done by the interpreter and essentially just rearranges your code to be more suited for execution.

### Arrow Functions

A recent addition to JavaScript is that of *"arrow functions"*, `() => {}`, which allow for shorter syntax than normal function expressions, and provide different functionality to `this`.

 - Default function: `this` refers to the object that called the function (window, document, button, etc).
 - Arrow function:  `this` refers to the object that defined the arrow function (window).

### Self-Invoking (IIFE)

Functions can also be *"self-invoking"* which means that they will be executed automatically, as soon as the function is defined, without being called. The term **Immediately Invoked Function Expression (IIFE)** is another, and perhaps more descriptive, term for a self invoking function: only function expressions can be self-invoking, function declarations cannot be made to self-invoke. Function Expressions will become IIFEs and execute automatically if the expression is **enclosed** and **followed** by parenthesis `(() => {})()`.

```js
let foo = (function () { /* automatically do something */ })();
```

### Closure

Function "closure" allows for a function to return a different function with different functionality. This principle can be applied to allow global variables to be made private by declaring a function that returns a new function's definition. This allows for variable initialization inside the outer function and then used in the innner function without needing to create global variables.

```js
const increment = (function () {
    let counter = 0;                                    // Defines local variable in first iteration (self-invoked).
    return function () { return ++counter }             // Returns definition to new function with different functionality.
})(); // <-- self invoking
```

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## Asynchronous JS

A unique feature of JavaScript is its ability to behave asynchronously and run multiple processes seemingly simultaneously. This typically involves [callback functions](#callbacks) which are passed into asynchronous functions as a parameter and execute after the asynchronous code has finished, ensuring that the code in the callback is not run until the first function finishes executing, at which time the callback is immediately executed.

### Callbacks

Callbacks are functions that are passed as an argument to another function, which will execute the passed function as soon as it finishes running. Instead of calling 2 functions back-to-back we could create a callback argument in the first function, and pass the second function in as the callback:

```js
function myDisplayer(some) {
    document.getElementById("demo").innerHTML = some;
}

function myCalculator(num1, num2, myCallback) {
    let sum = num1 + num2;
    myCallback(sum);
}

myCalculator(5, 5, myDisplayer);
```

### Promises

JavaScript promises link *"producing code"*, code that takes time to run, to *"consuming code"*, code that must wait for a result. Promises have 3 possible states; pending--where the result is undefined, fulfilled--where the result is a value, and rejected--where the result is an error.

```js
let myPromise = new Promise(function(myResolve, myReject) {
    /* producing code .*/
    myResolve();    // when successful
    myReject();     // when error
});

myPromise.then(
    /* consuming code */
    function(value) { /* code if successful */ },
    function(error) { /* code if some error */ }
);
```

### Async / Await


The keywords `async` and `await` are recent additions in the ES6 standard and make promises easier to write. The keyword `async` before a function makes it return a promise:

```js
async function myFunction() { return "hello"; }
```

Which is the same as a typical promise declaration:

```js
function myFunction() { return Promise.resolve("hello"); }
```

And can be treated identically:

```js
myFunction().then(
    function(value) { /* code if successful */ },   // Equivalent: value => doSomething(value)
    function(error) { /* code if some error */ }    // not necessary if you don't expect any possible error.
);
```

Likewise, `await` makes a function **wait** for a promise to be resolved, acting as "consuming code", can only be used inside `async` functions, and will halt the execution of the `async` function until a promise has resolved. This acts differently than `.then()`, which does not stop execution and just executes the function whenever the promise has resolved.

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## HTML DOM


    Document Object Model (DOM)
    Form Validation:
        Use the 'required' attribute to prevent an empty form from being sunmitted
    Data Validation:
        Server side validation => Performed by server, after data is sent
        Client side validation => Performed by browser, before data is sent
    Constraint Validation:
        3 Parts
        HTML Input Attributes: https://www.w3schools.com/html/html_form_attributes.asp
            Attributes available for 'input' elements that add some client side validation.
        CSS Pseudo Selectors: https://www.w3schools.com/css/css_pseudo_classes.asp
        DOM Properties and Methods:
    Events:
        onload/onunload         :: enters/leaves page
        onchange                :: Typically used for feild validation
        onmouseover/onmouseout  :: Mouse goes over/out of an element
        onmousedown/onmouseup   :: Two parts of mouse click events
        onclick                 :: Total act of mouse down and up
        https://www.w3schools.com/jsref/dom_obj_event.asp  <-- list of DOM events
    Event Listener:
        addEventListener("event", callback, useCapture )
            Attaches event handler to HTML element.
            "event"     :: Don't use 'on' prefix (instead of "onclick", use "click").
            callback    :: function to call when event has occurred.
                When passing params use anonymous function ( ex. "function(){ myFunc(p1, p2); }" )
            useCapture  :: Boolean to use event capturing. OPTIONAL (Bubbling is default)
                If you have a <p> inside a <div>, when <p> is clicked, which elements "click" event should be handled first?
                    Bubbling    :: Inner most element's event is handled first, then outer (bubbles up).
                    Capturing   :: Outer event is handled first, then inner.
            **Can use this to add many events to an element without overriding previous ones (even same "event").
        removeEventListener("event", callback)
            Removes event handler(s) that have been attached with addEventListener() method.
    Navigation:
        Navigate using tree relationships (EVERYTHING in an HTML Document is a node).
        ex.
            <html>
            ├── <head>
            │   └── <title>
            │       └── Text: "My Title"
            └── <body>
                ├── <a>
                │   ├── Attribute:  "href"
                │   └── Text: "My Link"
                └── <h1>
                    └── Text: "My Header"
        JavaScript can access all nodes in the DOM Tree.
        Keywords:
            .parentNode
            .childNodes[nodenumber]
            .firstChild  <==> .childNodes[0]
            .lastChild
            .nextSibling
            .previousSibling
            .innerHTML  <==>  .firstChild.nodeValue  <==>  .childNodes[0].nodeValue
            .nodeValue   ==>  Access the information stored in that Node
                Element node    =>  null
                Text node       =>  text
                Attribute node  =>  attribute value
            .nodeName
                Read-only name of node
                Element node    =>  'tag' (ex. H1, BODY, HEAD, TITLE, etc.)
                Attribute node  =>  attribute's name
                Text node       =>  "#text"
                Document node   =>  "#document"
            .nodeType
                Read-only type of node
                1  ::  ELEMENT_NODE         ::  <h1 class="heading">W3Schools</h1>
                2  ::  ATTRIBUTE_NODE       ::  class = "heading" (deprecated)
                3  ::  TEXT_NODE            ::  W3Schools
                8  ::  COMMENT_NODE         ::  <!-- This is a comment -->
                9  ::  DOCUMENT_NODE        ::  The HTML document itself (the parent of <html>)
                10 ::  DOCUMENT_TYPE_NODE   ::  <!Doctype html>
    Nodes:
        Creating new Elements:
            const newChild = document.createElement("p");                   <-- new paragraph element <p>
            const textNode = document.createTextNode("This is new.");   <-- new text node
            newChild.appendChild(textNode);                                 <-- put text into paragraph element: <p>This is new.</p>

            const parent = document.getElementById("div1");            <-- get existing node you want to insert into
            parent.appendChild(newChild);                                  <-- append paragraph to div
        Other functions:
            parent.insertBefore(newChild, curChild)  <-- insert "newChild", as a child of "parent" in front of "curChild"
            parent.remove()
            parent.replaceChild(newChild, curChild)  <-- replace "curChild" with "newChild" as a child of "parent"
    Node Lists / Collection:
        Identical except for some key functionality.
        Not an Array (only .length for size)
        Use bracket [] syntax to access elements at an index.
        HTMLCollection:  ex. "getElementByTagName()"
            List of document elements
            Can access by name, id, or index
            Live collection
        NodeList:  ex. "childNodes()"
            List of document nodes
            Only accessed through index
            Static collection

BROWSER BOM:
    Browser Object Model (BOM)
    Window:
        Everything belongs to the window, even the DOM
        window.document  <==> document
        window.innerHeight  ==> inner height of browser window
        window.innerWidth  ==> inner width of browser window
        Other methods (open, close, moveTo, resizeTo, etc)
    Screen:
        window.screen <==> screen
        Used to get information about the users screen.
        availWidth and height get useful info about usable space.
    Location:
        window.location <==> location
        Can be used to get the current page address/URL and redirect the browser.
    History:
        history.back() ==> back button
        history.forward() ==> forward button
        history.go(num) ==> go 'num' number of pages, in +/- direction (back = -1, forward = +1)
    Navigator:
        Contains information about the users browser
    Popups:
        alert() to alert the user
        confirm() to allow user to press 'ok' or 'cancel'
        prompt() to tell user to enter a value before entering a page
    Timing:
        setTimeout(function, milliseconds)  ::  Executes after waiting a given amount of time
        setInterval(function, milliseconds) ::  Same as timeout, but repeats the execution continuously
        clearTimeout()                      ::  Stops the execution of the function said by setTimeout()
        clearInterval()                     ::  Stops the executions of the function said by setInterval()
    Cookies:
        Data, stored in text files, on the clients computer
        Remembers user information, even after disconnection from server.

WEB APIs:
    Application Programming Interface (API)
    Worker API:
        Works in the background, without impacting performance.
        Web Workers are in external files, so they cannot access 'window', 'document', and its parent.
        Syntax:
            Create worker by creating a worker object: "let w = new Worker("my_worker.js");"
            Listen for events: "w.onmessage = function(event) {...}"
            Stop worker: "w.terminate(); w = undefined;"
    Fetch API:
        Can make HTTP requests to web servers
        Uses a promise/async+await syntax:
            fetch(file)
            .then(result => result.text())    <-- take result of promise, return text
            .then(myText => myDisplay(myText));            <-- take text in, print it
        Could be written as:
            fetch(file)
            .then( function(result) { return result.text(); } )
            .then( function(myText) { display(myText); } )
        Or this: (PREFERRED by ES6)
            async function getText(file) {
                let myObject = await fecth(file);
                let myText = await myObject.text();
                myDisplay(myText);
            }

JSON:
    JavaScript Object Notation (JSON) makes it possible to store JavaScript objects as text.
    Syntax:
        Data is key/value pairs
        Data is separated by commas
        Curly braces hold objects
        Square brackets hold arrays
        ex. "name":"John"
        values cannot be functions, dates, or undefined.
    Parse:      JSON ==> JS
        JSON.parse(text, reviver(key, value) {})  ::  Convert JSON string to JavaScript Objects.
            text    => string to convert
            reviver => function that checks each property
        Cannot parse dates, write as a string and create a date object.
    Stringify:  JS ==> JSON
        JSON.stringify(obj)  ::  Convert object to JSON string.
        Converts any dates to strings.
        Ignored and omits functions (both key and value).

GRAPHICS:
    Canvas:
        Perfect for scatter and line
    Plotly.js:
        Charting library: 40 chart types, 3D charts, stat graphs, and SVG maps.
    Chart.js:
        Multiple built in chart types
    Google Chart:
        Many built in chart types, from simple lines to complex tree maps.


<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
[guide-img]: https://img.shields.io/badge/Guide-W3Schools-04AA6D
[guide-url]: https://www.w3schools.com/js/default.asp
[ref-img]: https://img.shields.io/badge/Reference-W3Schools-04AA6D
[ref-url]: https://www.w3schools.com/jsref/default.asp