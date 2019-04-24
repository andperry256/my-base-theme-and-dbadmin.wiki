# My Base Theme - Files

This page gives a brief description of the files within the theme that either differ from or are additional to the standard files imported from the _Underscores_ theme.

## footer.php
If a custom footer script exists for the given page (see <a href=./My-Base-Theme-Basics>My Base Theme Basics</a>) then this will be loaded.

## header.php
The following points are to be noted:-
* A global variable for "link version" is set up.This is set by default to "yymm01" where "yymm" is the year and month of the current date, unless it has already been set to a later date in the child theme. This is used in stylesheet references to force periodic refreshing of the browser cache.
* An additional &lt;div&gt; _super_container_ is wrapped around the whole page and can be used for example to set the maximum width of the site.
* Any header image file detected during page load (see <a href=./My-Base-Theme-Basics>My Base Theme Basics</a>) will be displayed.
* The output of the page title in the header is suppressed. 
* The ID of the menu established during  the page load (see <a href=./My-Base-Theme-Basics>My Base Theme Basics</a>)  will be used.

## page.php
The custom page script will be loaded if present. Otherwise the standard WordPress loop is executed.

## shared/functions.php
This file contains the following functions:-

### output_page_header()
This is described under <a href=./My-Base-Theme-Basics>My Base Theme Basics</a>.

### get_content_part($part_no)
This is described under <a href=./My-Base-Theme-Basics>My Base Theme Basics</a>.

### output_meta_data()
This is called to set up HTML meta tags during page load. Please see <a href=./Handling-of-Meta-Data>Handling of Meta Data</a> for further details.

### output_stylesheet_link($path,$sub_path)
This function is called to load the stylesheet from a given point in the page/category hierarchy. The directory location is determined from the two parameters - $path is typically the base directory of the page/category hierarchy and $sub_path is therefore the appropriate sub-directory.

### define_supercategory_taxonomy()
This function is called to register the _supercategory_ taxonomy if this has been globally enabled by the child theme. See  <a href=./Supercategories>Supercategories</a> for more details on the handling of supercategories.

### wpb_remove_loginshake()
This function is called to remove the shaking of the login screen on a failed login (deemed to be irritating!).

## shared/setup_params.php
This file contains the code for executing the various page load operations as described in <a href=./My-Base-Theme-Basics>My Base Theme Basics</a>.
