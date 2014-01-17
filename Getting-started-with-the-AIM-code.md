### Code organization
The adapt-it-mobile project repository is organized in the standard PhoneGap / Cordova 3.x directory layout as it exists _before_ creating local platforms. This is to account for differences in intermediate files when you create a local build, as well as to allow the PhoneGap Build service to hook into our repository.

Development efforts will be focused on the files in the **www** directory. This directory contains platform-generic html, css, js, resources and test files. Some files and directories of note:

- **config.xml**: this file contains packaging information used by the PhoneGap Build service, and conforms to the [W3C web widget specification](http://www.w3.org/TR/widgets/).

- **index.html**: this file is the landing point for the adapt-it-mobile app. It's mostly empty, as the other parts of the code (app.js, router.js) will swap pieces of HTML in and out of this page at runtime.

- **js directory**: this directory contains the javascript "code" part of the application. We are using [backbone.js](http://backbonejs.org/) to give us a model - view/controller pattern, and [require.js](http://requirejs.org/) to handle javascript dependencies. Some highlights:
  - **app.js**: the landing page that glues the parts together.
  - **router.js**: handles the routing between pages.
  - **models**: contains both json (remote) and memory versions of the model. The memory versions are used for testing, and return some static data for Ruth.
  - **utils**: contains any utility functions (currently only a page slider utility).
  - **views**: contains view/controller classes

- **lib directory**: this contains the 3rd party javascript libraries we rely on:
  - [backbone.js](http://backbonejs.org/): for Model / View/Controller framework
  - [fastclick.js](https://github.com/ftlabs/fastclick): html tweak to speed up the click response on mobile browsers
  - [handlebars.js](http://handlebarsjs.com/): html templating support
  - [jquery.js](http://jquery.com/): document object model (DOM) manipulation, event handling, etc.
  - [require.js](http://requirejs.org/): dependency management
  - [text.js](https://github.com/requirejs/text): for loading text resources (the html templates compiled by handlebars)
  - [underscore.js](http://underscorejs.org/): for generating unique Ids

- **res directory**: this contains the css, icons and images we rely on. The styling framework [Topcoat](http://topcoat.io/) library also resides in here, as does our [icomatic](http://www.icomatic.io/) icon buttons used to create / remove phrases, placeholders and retranslations.

- **tpl directory**: this contains the html _templates_ that get compiled into "real" html and swapped in and out of the main index.html page. We use a library called [handlebars.js](http://handlebarsjs.com/) to do the compiling; the work is controlled by the various javascript files in the code.

### Opening the code in Brackets
We are currently using the open source editor [Brackets](http://brackets.io/) for development, as it fits the workflow for cross-platform web / mobile development pretty well. After installing Brackets -- and setting up your system for developing adapt-it-mobile -- you can open the source code by doing the following:

1. Launch Brackets.

2. Select File > Open Folder...

3. Select the adapt-it-mobile folder.

You should see the directory structure on the left-hand column of the editor. To view a file, select it in the left-hand column.