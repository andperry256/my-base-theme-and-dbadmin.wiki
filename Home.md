# Introduction
## My Base Theme
_My Base Theme_ is a WordPress theme used in most of the web sites that I have created. It is based on the "Underscores" starter theme (see https://github.com/Automattic/_s). _My Base Theme_ provides a very basic layout consisting of a header, menu bar, content area and sidebar and uses a grey monochrome colour scheme. Whilst it is theoretically usable as a WordPress theme in its own right, it is intended to be used normally as a parent theme to a custom theme for the given site.

One of the main features of _My Base Theme_ is in the ability to easily add custom PHP code to any WordPress page without the use of a specialised WordPress plugin. It operates by the creation and use of a "custom scripts "directory within the site filesystem. This contains a directory hierarchy corresponding to the page hierarchy within the WordPress site. When a given page is loaded, any scripts found at the appropriate point in the custom scripts directory will automatically be activated.

More recently _My Base Theme_ has been used as the basis for the creation of the _DB Admin_ facility, which is described below.
