# **Shopify CLI**
### Cole McAnelly | 6/4/2022 | [Guide](https://shopify.dev/themes/tools/cli)

The [Shopify CLI](https://shopify.dev/themes/tools/cli) can be used to develope, test, and preview themes in a local environment. Themes are developed by creating HTML templates with Shopify's [***Liquid Template Language***](Liquid-Template-Language.md), which can be styled with [***CSS***](../WebDevNotes/css.md), and use ***JSON*** files to store settings and other data for your theme.

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Core Commands**

### Install and Setup
```shell
$ gem install shopify-cli                   # Use RubyGems to install Shopify CLI
$ gem update shopify-cli                    # Use RubyGems to upgrade shofiy CLI
$ shopify version                           # Returns version number
$ shopify theme init [ NAME ] [ -u <URL> ]  # Clones Git repo to work on, default is 'Dawn' theme.
```

### Help
```shell
$ shopify help            # -h and --help work too
$ shopify help [command]  # Help for specific command
$ shopify [command] -h    # Alternative
```

### Log in/out
```shell
$ shopify login [--store <DOMAIN>]    # Also accepts [store_name] (prefix)
$ shopify whoami                      # Determines which partner organization you're logged in to (as staff if applicable).
$ shopify store                       # Displays the store you are currently logged in to
$ shopify switch [--store <DOMAIN>]   # Switch between stores without logging in and out again
$ shopify logout                      # Log out of store
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Testing**

### Populate
Adds random example data to your store for testing you app or theme's behavior; can choose which type of data to populate and how many to create.
```shell
$ shopify populate [ products | customers | draftorders ] [ --count <NUMBER> ]  # Default: creates 5 records
```
 - `products` = Creates products with a title and price for your store.
 - `customers` = Creates customers with a name for your store.
 - `draftorders` = Creates draft orders with one custom item for your store.

### Developement Themes
A developement theme is a temporary, hidden theme connected to the store you are working on, allowing you to use that store's data for local testing. Developement themes are ***deleted upon logout***, to get a link that can be used after log out either `share` your theme or `push` it to an unpublished theme in the store.
```shell
$ shopify theme serve [ ROOT ] [ options]  # '--port=<PORT>' to specify the port to preveiw to
```
Which returns the following:
 - An IP Address link to preview the changes you make, which will hot-reload small changes and automatically refresh for larger ones (only available in Chrome).
 - A link to the shopify theme editor
 - A preview link that you can share with others

### Publication
```shell
$ shopify theme check                   # Check code for errors and ensure that it meets theme guidelines.
$ shopify theme list                    # List the themes in your store along with IDs and statuses (live, unpublished, etc).
$ shopify theme open                    # Returns links that let you preview the specified theme
$ shopify theme pull                    # Retrieves theme files for specified Shopify store
$ shopify theme push                    # Uploads your local theme files to Shopify library
$ shopify theme share                   # Uploads your theme as a new, unpublished theme in your store library (random name)
$ shopify theme publish [ THEME_ID ]    # Publishes an unpublished theme from your theme library. Skip confirm with -f
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Staying up to date with Dawn changes:**

Say you're building a new theme off Dawn but you still want to be able to pull in the latest changes, you can add a remote `upstream` pointing to this Dawn repository.

1. Navigate to your local theme folder.
2. Verify the list of remotes and validate that you have both an `origin` and `upstream`:
```shell
$ git remote -v
```
3. If you don't see an `upstream`, you can add one that points to Shopify's Dawn repository:
```shell
$ git remote add upstream https://github.com/Shopify/dawn.git
```
4. Pull in the latest Dawn changes into your repository:
```shell
$ git fetch upstream
$ git pull upstream main
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Updating store Theme:**
Use git to `push` changes to GitHub, since it is connected to shopify, the store will automatically update.
```shell
$ git push
```

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
# **Theme Developement:**
[`Liquid`](Liquid-Template-Language.md) is an open-source templating language created by Shopify and written in Ruby specifically for creating templates.  
Shopify Theme [Documentation](https://shopify.dev/themes) can be useful for developing themes, and the 
[Shopify Theme Inpector](https://chrome.google.com/webstore/detail/shopify-theme-inspector-f/fndnankcflemoafdeboboehphmiijkgp) for 
Chrome is useful in visualizing the code you write. You should follow these guidelines to make developement easier:
1. Use a starter theme (like Dawn).
2. Use the Shopify CLI.
3. Use Shopify GitHub integration

A shopify theme is a combination of different templates and other assets like images, CSS, 
and JavaScript files that work together to set up the user experience of your store. These template files are divided into 
four groups and are responsible for loading and managing `dynamic` content for your store:

1. Layouts
2. Template
3. Sections
4. Snippets

* * *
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

* * *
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

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Assets, Config, and Locales:**

Assets = House all the images, JavaScript, and CSS files.  
Config  = Provides options as "settings" which configure the global elements of a theme like colors and fonts.  
 - Use the "settings_schema.json" file (in Dawn) to create custom configuration options.  
 - "settings_data.json" is where the merchant's selections for these provided theme settings are stored.

Locales = A set of JSON files that control the translations of text strings used in a theme template file.

* * *
<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Using Liquid:**
[`Liquid`](Liquid-Template-Language.md) is used to expose backend data to the front end and to render page templates (Sounds similar to javascript).  
It facilitates a safe, customer-facing gateway to pass data to the front-end interface of each shopify store.  
It is safe because Liquid objects are immutable, and therefore data can only pass one way.  
> There are a lot of resources online to help you learn more about liquid.  
> [Getting Started with Liquid](https://www.shopify.com/partners/guides/learning-liquid) and the [Shopify Dev](https://shopify.dev/api/liquid) are two great places
> to start.

* * *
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

* * *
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

