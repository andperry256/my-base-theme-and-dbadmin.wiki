# My Base Theme - Essentials
## Essential Files and Directories
_site_path_defs.php_ - A file of this name must be contained within the root directory of the active theme (normally a child theme of _My Base Theme_). This file will typically contain the statement:-

require("{$_SERVER['DOCUMENT_ROOT']}/path_defs.php");

The _path_defs.php_ file contains the various global definitions required by custom PHP scripts.
***
_wp-custom-scripts_ - A directory of this name must be contained within the root site directory (public_html).