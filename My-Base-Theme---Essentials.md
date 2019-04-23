# My Base Theme - Essentials
## Essential Files and Directories
* _site_path_defs.php_ - A file of this name must be located within the themes root directory (typically _public_html/wp-content/themes_). This file will normally contain the statement:-<br/><br/>require("{$_SERVER['DOCUMENT_ROOT']}/path_defs.php");<br/><br/>The _path_defs.php_ file typically contains a range of global definitions required by the various custom PHP scripts.

* _wp-custom-scripts_ - A directory of this name must be contained within the root site directory (public_html).

* _wp-custom-scripts/pages_ - This contains a directory structure corresponding to the page structure of the site. So for example for the web address _https://www.mysite.com/mypage_ a sub-directory by the name of _mypage_ would be created to contain any custom scripts for the given page. For the front page of the site, there would need to be a sub-directory whose name corresponds to the page slug for the front page (typically _home_).

* _wp-custom-scripts/categories_ - If the WordPress site contains a blog then this directory can be created to operate in a similar manner to the page hierarchy.

## Header Images
Text goes here

## Footers
Text goes here

## Menus
Text goes here

## Stylesheets
Text goes here

## Authentication
Text goes here

## Metadata
Text goes here

## Custom Initialisation
Text goes here


## Running of Custom Scripts
When a given page is loaded from the site, the theme will check for a custom script for the given page within the hierarchy of the custom pages directory. If such a script is found then this will be run in place of the normal WordPress loop. If there is a sub-directory corresponding to the page address, then the custom script should be contained within the file __home.php_ within that directory. Alternatively the script could be contained in the file _&lt;pagename&gt;.php_ in the sub-directory for the parent page. So for example, the script for _https://www.mysite.com/page1/page2_ could be contained in one of the following two locations:-
* public_html/wp-custom-scripts/pages/page1/page2/_home.php
* public_html/wp-custom-scripts/pages/page1/page2.php

Although the custom script is being run in place of the normal WordPress loop, it is still possible to create page content using the WordPress editor. The two following functions are defined for this purpose:-
* output_page_header - This causes the page title to be output as an HTML level 1header.
* get_content_part(&lt;n&gt;) - Where &lt;n&gt; is an integer parameter. This causes a  given block of text from the WordPress page to be output. The text block within the WordPress page must be enclosed within a tag set of the form:-<br/><br/>[part&lt;n&gt;]<br/>...<br/>[/part&lt;n&gt;]

