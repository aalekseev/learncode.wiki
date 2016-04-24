## Resources

- [Webpack the confusing parts](https://medium.com/@rajaraodv/webpack-the-confusing-parts-58712f8fcad9#.9ui0avh17)
- [Decoding Webpack config](http://eatcodeplay.com/decoding-webpack-config/)


## Misc

### package.json

    “scripts”: {
    //npm run build to build production bundles
    “build”: “webpack --config webpack.config.prod.js”,

    //npm run dev to generate development bundles and run dev. server
    “dev”: “webpack-dev-server”
    }


    //Install it locally & add it to package.json
    $ npm install webpack --save

    //Add it to package.json's script
    “scripts”: {
        “build”: “webpack --config webpack.config.prod.js -p”,
        ...
    }

    //Use it by running the following:
    $ npm run build

### Entry point

Can be string, array or object

    {
      entry: './public/src/index.js',
      entry: ['./public/src/index.js'],
      entry: { index: './public/src/index.js' }
    }

Create bundle of index.js and then append googleAnal to the end

    {
      entry: ['./public/src/index.js', './public/src/googleAnalytics.js'],
      output: {
        path: '/dist',
        filename: 'bundle.js'
      }
    }

Create bundle for index.html and profile.html as index.js and profile.js

    {
      entry: {
        'indexEntry': './public/src/index.js',
        'profileEntry': './public/src/profile.js'
      },
      output: {
        path: '/dist',
        filename: '[name].js'
      }
    }

Usage

`<script src="dist/profileEntry.js"></script>`

Combining entry points. Generate vendor.js, index.js and profile.js

    {
      entry: {
        'vendor': ['jquery', 'analytics.js', 'optimizely.js'],
        'index': './public/src/index.js',
        'profile': './public/src/profile.js'
      },
      output: {
        path: '/dist',
        filename: '[name].js'
      }
    }

### Path Vs. PublicPath

Public path is conf for production builds that generate absolute paths for images, stylesheets etc

    {
      entry: __dirname + '/app/main.js',
      output: {
        path: __dirname + '/public',
        // For example
        // .image {
        //   nackground-image: url('./test.png');
        // }
        // Will become
        // .image {
        //   background-image: url('http://mycdn.com/test.png');
        // }
        publicPath: 'http://pycdn.com/',
        filename: 'bundle.js'
      }
    }

### Loaders and Chainig Loaders

Babel-loader

    module: {
        loaders: [{
            test: /\.js$/,  // Test for ".js" file, if it passes, use the loader
            exclude: /node_modules/,  // Exclude node_modules folder
            loader: ‘babel’  // use babel (short for ‘babel-loader’)
        }]

Chining loaders with '!'. Works from **right to left**

    module: {
        loaders: [{
            test: /\.css$/,
            loader: ‘style!css’ <--(short for style-loader!css-loader)
        }]

1. Webpack seraches in modules dependensies such as **require('./mycss.css')** and this file goes to **css-loader**
2. **css-loader** loads css and it's dependencies like **@import othercss** and the passes it to **style-loader**
3. **style-loader** takes this and push all styles in `<style>` tag and inserts it to `index.html`

### Loaders can be configured

Configure **url-loader** to use *DataURL*'s for images less than 1024 bytes and use URL for images larger than 1024bytes

    // Option 1 - use "?" just like in URLs
    {
      test: /\.png$/,
      loader: "url-loader?limit=1024"
    },
    // Option 2 - use 'query' property
    {
      test: /\.png$/,
      loader: 'url-loader',
      query: {limit: 1024}
    }

### Passing .babelrc options as query parametr

    module: {
        loaders: [
            {
                test: /\.jsx?$/,
                exclude: /(node_modules|bower_components)/,
                loader: 'babel',
                query: {
                    presets: ['react', 'es2015']
                }
            }
        ]
    }

But better do like this

    //webpack.config.js
    module: {
        loaders: [
            {
                test: /\.jsx?$/,
                exclude: /(node_modules|bower_components)/,
                loader: 'babel'
            }
        ]
    }

    //.bablerc
    {
        “presets”: [“react”, “es2015”]
    }

### Plugins

- uglyfyJsPlugin (uglifyes js)
- extract-text-webpack-plugin (bundles all css in one file)

    //webpack.config.js
    //Take all the .css files, combine their contents and it extract them to a single "styles.css"
    var ETP = require("extract-text-webpack-plugin");

    module: {
        loaders: [
            {
                test: /\.css$/, loader:ETP.extract("style-loader","css-loader")
            }
        ]
    },
    plugins:
        [
            new ExtractTextPlugin("styles.css") //Extract to styles.css file
        ]
    }

### Loaders Vs. Plugins

- Loaders work on individual file **during or before** the bundle is generated
- plugins work at the **very end** of generating bundle

### Reslving file extensions

Many Webpack config files have a resolve extensions property that has an empty string like shown below. The empty string is there to help resolve imports without extensions like: require(“./myJSFile”) or import myJSFile from ‘./myJSFile’ without file extensions.

    {
        resolve:
            {
                extensions: [‘’, ‘.js’, ‘.jsx’]
            }
    }

