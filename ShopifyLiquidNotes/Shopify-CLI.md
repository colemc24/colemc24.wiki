The Shopify Command Line Interface, or [CLI](https://shopify.dev/themes/tools/cli), can be used to develope, test, and preview themes in a local environment. These are some of the basic commands necessary for shopify theme developement in a local environment.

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

<!-- ----------------------------------------------------------------------------------------------------------------------------------------------------------- -->
## **Updating store Theme:**
Use git to `push` changes to GitHub, since it is connected to shopify, the store will automatically update.
```shell
$ git push
```