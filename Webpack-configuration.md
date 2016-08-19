# Webpack configuration

## Introduction

Originally, `kitten` was created as a ruby gem and intended to be used in a Rails application. All assets were managed by [Sprockets](https://….com/rails/sprockets). The more we worked on it, the more we realized we needed an separate stack to manage all our front assets. 

So, we created a `kitten` npm module (cf. [Release v0.3.0](https://github.com/KissKissBankBank/kitten/blob/master/CHANGELOG.md#v030---2016-08-01)) to expose `kitten` scss paths. This module enable developers to use `kitten` in a NodeJS ecosystem.

We finally decided to use [webpack](https://webpack.github.io/) to manage all our front assets for the styleguide and get rid of Sprockets.

## Configuration

Install webpack:
```
$ npm install webpack --save-dev
```

### Sass

#### Setup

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

#### Separate css file

If you want to create a separate css file instead of just requiring your styles in your js files, you can use the [Extract text plugin](https://github.com/webpack/extract-text-webpack-plugin):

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