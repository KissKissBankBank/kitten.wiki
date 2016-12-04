# Webpack configuration

- [Introduction](#introduction)
- [Configuration](#configuration)
  - [Sass setup](#sass-setup)
  - [Separate css file](#separate-css-file)
  - [Image paths for url()](#image-paths-for-url)

## Introduction

Originally, `kitten` was created as a ruby gem and intended to be used in a Rails application. All assets were managed by [Sprockets](https://….com/rails/sprockets). The more we worked on it, the more we realized we needed an separate stack to manage all our front assets. 

So, we created a `kitten` npm module (cf. [Release v0.3.0](https://github.com/KissKissBankBank/kitten/blob/master/CHANGELOG.md#v030---2016-08-01)) to expose `kitten` load paths. This module enable developers to use `kitten` in a NodeJS ecosystem.

We finally decided to use [webpack](https://webpack.github.io/) to manage all our front assets for the styleguide and get rid of Sprockets.

This sheet lists some tips on how to setup your webpack configuration to use `kitten`. If you don't know anything about webpack, you can check out:
- [this tutorial](http://webpack.github.io/docs/tutorials/getting-started/) to understand the basic principles of the bundler;
- [this documentation](http://webpack.github.io/docs/stylesheets.html) to know how to use webpack for stylesheets.

**TODO: update this page with React components compilation configuration.**
 
## Configuration

**Install webpack**:
```
$ npm install webpack --save-dev
```

### Sass setup

You have to use the styling loader [sass-loader](https://github.com/jtangelder/sass-loader) to preprocess `kitten` scss files.

Install the loader and its dependencies:
```
npm install sass-loader node-sass webpack --save-dev
```

Add `kitten` assets paths to the `includePaths` to enable [node-sass](https://github.com/sass/node-sass) to resolve `@import` correctly in your webpack configuration:
```js
// webpack.config.js

var path = require('path');

// Require kitten module
var kitten = require('kitten');

// Your app stylesheets path
var appStylesheetsPaths = path.resolve(__dirname, 'path_to_your_stylesheets');

// Sass load paths for sass-loader (including your app stylesheets and kitten stylesheets)
var sassLoadPaths = kitten.loadPaths.concat(appStylesheetsPaths);

// Configuration
var config = {
  // your app config
  entry: …,
  output: …,
  plugins: [],

  // Sass loader configuration
  module: {
    loaders: [
      {
        test: /\.scss$/,
        loaders: ['style', 'css', 'sass'],
      }
    ],
  },

  sassLoader: {
    includePaths: sassLoadPaths,
  }
};

module.exports = config;
```

### Separate css file

If you want to create a separate css file instead of just requiring your styles in your js files, you can use the [Extract text plugin](https://github.com/webpack/extract-text-webpack-plugin):

Install the plugin:
```
npm install extract-text-webpack-plugin --save-dev
```

Update your webpack configuration:
```js
// webpack.config.js

var ExtractTextPlugin = require('extract-text-webpack-plugin');
var outputCssFilename = 'style.css';

var config = {
  // your configuration
  …,

  // Add extract text plugin
  plugins: [
    new ExtractTextPlugin(outputCssFilename, { allChunks: true }),
  ],
 
  // Sass loader configuration
  module: {
    loaders: [
      {
        test: /\.scss$/,
        loader: ExtractTextPlugin.extract('css-loader!sass-loader'),
      }
    ],
  },

  sassLoader: {
    includePaths: sassLoadPaths,
  }
};
```

### Image paths for url()

As `scss` files are preprocessed by [sass-loader](https://github.com/jtangelder/sass-loader), all image paths in `kitten` are prepended by a `~` to tell webpack to use its resolving paths to find the assets. 

When webpack reads `url('~icons/my-icon.svg')` in a `scss` file:
- It interprets it as `require('icons/my-icon.svg')`.
- It will use the `resolve` option in your webpack configuration to find the asset.

You can read more about that on [sass-loader documentation](https://github.com/jtangelder/sass-loader#imports).

So, in order to compile `kitten` scss files correctly, you have to:
- add kitten assets paths in the `resolve` option;
- use an appropriate loader to read the asset.

_We are going to focus our example with [file-loader](https://github.com/webpack/file-loader). However, depending on how you want to manage the performance, you can also use [url-loader](https://github.com/webpack/url-loader) for small assets._

Install the loader:
```
npm install file-loader --save-dev
```

Update your webpack configuration:
```js
// webpack.config.js

var path = require('path');

// Require kitten module
var kitten = require('kitten');

// Your app modules folder path
var modulesPath = path.join(__dirname, 'path_to_your_modules');

// Webpack resolving paths (including your app modules folder and kitten folders)
var resolvingPaths = kitten.loadPaths.concat(myModulesPath);

var config = {
  // your configuration
  …,

  // This line tells webpack which folders to parse to resolve modules paths
  resolve: {
    root: resolvingPaths,
  },

  // File loader configuration
   module: {
     loaders: [
       // other loaders
       …,

       { test: /\.(svg|png|jpe?g)$/, loaders: ['file'] },
     ],
  },
};
```

By default, all the images that match the regular expression will be created in your in your [public path](http://webpack.github.io/docs/configuration.html#output-publicpath) folder and named by their hashes. 

Example:
- your public path is `public/assets`;
- `my-icon.svg` will be written as `public/assets/f8bc006cd590a4ed339aecd937665bc8.svg`.

If you want to setup a custom name to the image files, you can use file-loader [filename templates](https://github.com/webpack/file-loader#filename-templates).
