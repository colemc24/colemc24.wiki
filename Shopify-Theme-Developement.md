Shopify themes are developed by creating HTML templates with Shopify's [***Liquid Template Language***](/ShopifyLiquidNotes/Liquid-Template-Language.md), which can be styled with [***CSS***](../WebDevNotes/css.md), and use ***JSON*** files to store settings and other data for your theme. [***Liquid***](/ShopifyLiquidNotes/Liquid-Template-Language.md) is an open-source templating language created by Shopify and written in Ruby specifically for creating templates. 

A shopify theme is a combination of different templates and other assets like images, CSS, 
and JavaScript files that work together to set up the user experience of your store. These template files are divided into 
four groups and are responsible for loading and managing *"dynamic"*  content for your store:

1. Layouts
2. Template
3. Sections
4. Snippets

You should follow these guidelines to make theme developement easier:
1. Use a starter theme (like Dawn).
2. Use the Shopify CLI.
3. Use Shopify GitHub integration

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## Useful Links
 - [Shopify Theme Documentation](https://shopify.dev/themes)
 - [Shopify Theme Inpector](https://chrome.google.com/webstore/detail/shopify-theme-inspector-f/fndnankcflemoafdeboboehphmiijkgp) (Chrome Extension)
 - [Shopify CLI](/ShopifyLiquidNotes/Shopify-Command-Line-Interface-(CLI).md) can be used to develope, test, and preview themes in a local environment.  


<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Templates:**
Can make templates using `JSON` or [`Liquid`](Liquid-Template-Language.md).

**JSON:**  
 - Give you more flexibility to add, remove, and reorder sections, including app sections.
 - Reduce the amount of data in "*settings_data.json*" as data is stored directly in the template,
    which improves the performance of the theme editor.

**Liquid:**
 - Allows you to leverage sections to output content.
 - Sections defined in these liquid templates will be, ironically, `static`. (literally the opposite of liquid).

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Theme Layouts:**
The "theme.liquid" is the file for shopify layouts. It remains active until a user visits the checkout page. Define the outer 
skin of the web pages in your theme, include opening and closing `HTML` declarations, calls to `CSS` and `JS` files, header and 
footer, and relevant subtemplate codes.  
 > While you *can* create multiple layout files, there can be *only one* active layout at any one point.

The templates/ directory contains liquid/JSON files of different pages in your store, and hold the actual content shown on different pages.  
 - "*product.JSON/.liquid*" will hold information to be displayed on the product page.
 - "*search.JSON/.liquid*" shows search results.
 - "*collection.JSON/.liquid*" shows the product categories.
 - "*gift_card.liquid*" is what the buyer sees this when viewing their purchased gift card online.
 - "*password.liquid*" is only seen when visitors view your storefront while the password is enabled on the online store channel.
 - Alternate templates can be created for more customizability

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Assets, Config, and Locales:**

Assets = House all the images, JavaScript, and CSS files.  
Config  = Provides options as "settings" which configure the global elements of a theme like colors and fonts.  
 - Use the "settings_schema.json" file (in Dawn) to create custom configuration options.  
 - "settings_data.json" is where the merchant's selections for these provided theme settings are stored.

Locales = A set of JSON files that control the translations of text strings used in a theme template file.

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Using Liquid:**
[`Liquid`](Liquid-Template-Language.md) is used to expose backend data to the front end and to render page templates (Sounds similar to javascript).  
It facilitates a safe, customer-facing gateway to pass data to the front-end interface of each shopify store.  
It is safe because Liquid objects are immutable, and therefore data can only pass one way.  
> There are a lot of resources online to help you learn more about liquid.  
> [Getting Started with Liquid](https://www.shopify.com/partners/guides/learning-liquid) and the [Shopify Dev](https://shopify.dev/api/liquid) are two great places
> to start.

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Building with Sections:**
*Sections* are modular, customizable elements of a page, that can be statically included in a theme's templates (header, footer, etc)  
or dynamically added to the theme's homepage from the Theme Editor.  
By using the theme editor, marchants can assemble **pre-made** components into complex, fully responsive page layouts.
*Sections* are integrated into themes, and each section file:
1. Resides in a top-level directory called "sections/"
2. Can be modularly and dynamically added on multiple pages.
3. Is included in a theme template file using a special ```<section>``` tag.
4. Doens't require the .liquid extension when being referenced by the tag.
5. Has access to the same global objects, tags, and filters as other templates.

*Blocks* are essentiall sub-sections, they have their own settings and can be modularly and dynamically added, just like sections.

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Key Pages:**
Unless otherwise specified, all pages use the "theme.liquid" layout file as a container for its contents.

### Home Page
Home page content is defined in the "index.json" template.

### Collection Page
While almost any section can be output to this page, there are 3 main parts which should be considered when building a collection page:
 - Product thumbnails:
   - To output the products, you will want to loop through each product,  
        and use a snippet to define what should be output for each element.
   - Within each snippet, use liquid output content like title, image, and price.
 - Pagination:
   - By default without `paginate`, you will be limited to 50 products per page.
   - You can wrap the collecion product loop in a `paginate` object to alter how many products are out
   - Leverage the settings to give you the ability to control how many products are on each page.
 - Filtering + Sorting:
   - You can filter objects by using the Shopify *Filter* feature.
   - Similarly, you can sort objects by price, rating, recency, etc using Shopify.

### Product Page
This is where users learn details about the product, read reviews, and add the item to their cart.
You should always have:
 - Add to cart form
 - Variant selector
 - Quantity input
 - Dynamic checkout buttons

