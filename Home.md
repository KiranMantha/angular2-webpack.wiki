Welcome to the angular2-webpack wiki!

Adding sass support to webpack

1.install    extract-text-webpack-plugin

    npm install --save-dev extract-text-webpack-plugin

2.add ExtractTextPlugin variable to your webpack config

    let ExtractTextPlugin = require('extract-text-webpack-plugin');

3.adding entry point for scss files

in your webpack config file add the entry point for scss file

    entry: {
        ....,
        style: [path.resolve(rootDir, your-stylesheet-location, your-main-scss-file)]
    }


4.adding loader for scss

add the below loader in your webpack config file

    module: {
        loaders: [
                     ....,
                     { test: /\.scss$/, loader: ExtractTextPlugin.extract(
                       'style', // backup loader when not building .css file
                       'css!sass' // loaders to preprocess CSS
                       ) 
                     }
        ]
    }


5.add the plugin for scss

add the below plugin in your webpack plugins section

    plugins: [
         ....,
         new ExtractTextPlugin('[name].css')
    ]