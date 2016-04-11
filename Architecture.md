# Architecture
Note: the JavaScript architecture will reflects that of pull request [#87](https://github.com/timwis/jkan/pull/87).

JKAN is a [Jekyll](http://jekyllrb.com/) site that uses JavaScript for enhanced functionality.

## Jekyll
JKAN runs on [GitHub pages](https://pages.github.com/) and is thus limited to the versions and plugins [provided by GitHub](https://pages.github.com/versions/), which means you can't use custom plugins at build time. It still provides ample functionality. Here's how JKAN uses it.

### Directory structure
```
.
├── _config.yml
├── data.json
├── datasets.json
├── _data
|   ├── schemas
|   └── categories.yml
├── _datasets
├── _includes
|   ├── addons
|   ├── display
|   └── form
├── _layouts
└── _organizations
```

| File / Directory | Description |
|---|---|
| `_config.yml` | [Jekyll config file](http://jekyllrb.com/docs/configuration/) |
| `data.json` | Generates a [project open data](https://project-open-data.cio.gov/v1.1/schema/)-compliant `data.json` file that can be used to harvest the JKAN site into other data catalogs. |
| `datasets.json` | Generates a list of datasets used to populate the `datasets-list` component (as seen on the `/datasets/` page). |
| `_data/schemas` | [Schema files](Schema Customization) |
| `_data/categories.yml` | A list of dataset categories |
| `_datasets` | A directory of `.md` files containing dataset information in YAML front-matter |
| `_includes` | HTML partials that are included in layouts. `display` and `form` are used by [schema files](Schema Customization) |
| `_layouts` | Page templates |
| `_organizations` | A directory of `.md` files containing organization information in YAML front-matter |

### Development
First, make sure [Jekyll](http://jekyllrb.com) is installed and [clone](https://help.github.com/articles/cloning-a-repository/)/fork/download this repo. To build the Jekyll site, serve it on a local web server, and recompile it when a file changes, use:
```bash
bundle exec jekyll serve --baseurl ""
```
Optionally, use the experimental `--incremental` argument for faster rebuilds.
Also optionally, create your own `_config.dev.yml` file that overrides `_config.yml`, which is handy for setting `incremental`, `baseurl`, `github` project info, and authentication details. Use it via:
```bash
bundle exec jekyll serve --config _config.yml,_config.dev.yml
```
While Jekyll builds to the `_site` directory, the `_site` directory is not committed to source control. Changes in the source files that are committed to the `gh-pages` branch will be built automatically by GitHub pages.

## JavaScript
JKAN's JavaScript is written in [ES6](https://github.com/lukehoban/es6features), the latest version of JavaScript, and uses JavaScript modules to split its logic into separate files. Since ES6 and JavaScript modules are "new" and don't have full support in every browser, JKAN uses build tools including [babel](https://babeljs.io) and [webpack](http://webpack.github.io/) to compile to a basic ES5 JavaScript file. Architecturally, because JKAN is a static site with many `.html` files, the JavaScript takes a component-oriented approach, described below.

### Directory structure
The `scripts/dist` directory contains only the compiled/minified JavaScript files. The source resides inside the `scripts/src` directory:
```
scripts/src
├── index.js
├── util.js
├── models
|   ├── file.js
|   └── user.js
├── components
└── templates
```

| File / Directory | Description |
|---|---|
| `index.js` | Main JavaScript entry point. Initializes the user/authentication mechanism and searches the page for components, initializing each one and passing them a few shared variables. |
| `util.js` | Common/shared helper functions |
| `models/file.js` | A file model housing the logic to read, write, and remove files on github.com. |
| `models/user.js` | A user model housing the logic to login to github.com and fetch user credentials. |
| `components` | A directory of components, described below. |
| `templates` | Tiny JavaScript modules used for dynamic templates. Should probably be folded into `components`. |

### Components
JKAN contains many different `.html` files as a static site, and the JavaScript needs to know which code to execute depending on what's on the page. Rather than having distinct JavaScript files for each page, JKAN's JavaScript architecture searches each page for HTML elements with a `data-component` attribute it recognizes, and initializes each component present on the page.

For example, if there is a `<div data-component="navigation">` on the page, `components/navigation.js` is initialized. Each component that is initialized is passed a handful of shared variables such as its HTML element the `user`, and the current querystring `params`. Some components may require the contents of `datasets.json`, so it's fetched first and shared by any component that needs it.

A component is just an [ES6 class](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Classes). They typically have a `constructor` method so they can use the variables they are passed. They can extend other components, but they don't have to.

By convention, elements within a component's HTML markup that need to be referenced by JavaScript are designated using a `data-hook` attribute, an idea [borrowed from ampersand.js](https://ampersandjs.com/learn/data-hook-attribute/) that helps keep styling and JavaScript concerns separate. For example, the `datasets-list` component looks for 3 elements within it: a place to put the count of datasets, a search box, and the place to list the dataset items themselves.

```html
<div data-component="datasets-list">
  <h3 data-hook="datasets-count"></h3>
  <input data-hook="search-query" type="text" placeholder="Search">
  <div data-hook="datasets-items"></div>
</div>
```
`util.js` provides a helper function for querying by hook, `queryByHook`, which takes the hook as its first parameter and, optionally, an element to limit the search within as its second parameter (such as the component's `el`). This helper function also lets an element be of more than one component (ie. `data-component="foo bar"`).

### Development
First, make sure node and npm are installed, then [clone](https://help.github.com/articles/cloning-a-repository/)/fork/download this repo. Install JavaScript dependencies using:
```bash
npm install
```
While developing, listen for changes to JavaScript files and automatically recompile using:
```bash
npm run watch
```
(Note that the watch command bypasses the `scripts/dist` directory and puts the built files directly into `_site/scripts/dist` for efficiency while developing).

When you're ready to push your changes, create a production build (minified, debugging disabled, etc.) using:
```bash
npm run build
```
The built JavaScript is placed in the `scripts/dist` directory and is committed to source control (this part's easy to forget).
