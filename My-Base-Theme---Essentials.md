# My Base Theme - Essentials
## Essential Files and Directories
_site_path_defs.php_ - A file of this name must be contained within the themes root directory (typically _public_html/wp-content/themes_). This file will normally contain the statement:-

require("{$_SERVER['DOCUMENT_ROOT']}/path_defs.php");

The _path_defs.php_ file typically contains a range of global definitions required by the various custom PHP scripts.
***
_wp-custom-scripts_ - A directory of this name must be contained within the root site directory (public_html).

_wp-custom-scripts/pages_ - This contains a directory structure corresponding to the page structure of the site. So for example for the web address _https://www.mysite.com/mypage_ a sub-directory by the name of _mypage_ would be created to contain any custom scripts for the given page. For the front page of the site, there would need to be a sub-directory whose name corresponds to the page slug for the front page (typically _home_).

_wp-custom-scripts/categories - If the WordPress site contains a blog then this directory can be created to operate in a similar manner to the page hierarchy.
## Running of Custom Scripts
When a given page is loaded from the site, the theme will check for a custom script for the given page within the hierarchy of the custom pages directory. If such a script is found then this will be run in place of the normal WordPress loop. 