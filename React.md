## Install
Install React without CRA so I have to add dependencies manually but I can modify anything
* Install node V14
* Make node 14 as default
* Then run this command

    mkdir react
    cd react
    npm init
    npm install react react-dom
    npm install --save-dev @babel/core @babel/preset-react
    npm install --save-dev webpack webpack-cli webpack-dev-server babel-loader css-loader style-loader html-webpack-plugin postcss-loader
    npm install --save-dev tailwindcss postcss autoprefixer

* configure webpack(babel, postcss) and tailwindcss
* npm install qz-tray sha ws jsrsasign

**webpack.config.js**

    const path = require('path');
    const HtmlWebPackPlugin = require('html-webpack-plugin');

    module.exports = {
      mode: 'development',
      output: {
        path: path.resolve('build'),
        filename: 'index.js',
      },
      module: {
        rules: [
          {
            test: /\.(js|jsx)$/,
            exclude: /node_modules/,
            use: {
              loader: 'babel-loader',
              options: {
                presets: ['@babel/preset-react']
              }
            },
          },
          {
            test: /\.css$/,
            use: [
              'style-loader',
              'css-loader',
              {
                loader: 'postcss-loader',
                options: {
                  postcssOptions: {
                    plugins: ['tailwindcss', 'autoprefixer', ]
                  },
                },
              },
            ],
          },
        ],
      },
      devServer: {
        contentBase: './build',
        disableHostCheck: true,
      },
      plugins: [
        new HtmlWebPackPlugin({
          template: path.join(__dirname, 'src', 'index.html'),
        }),
      ],
    };

**tailwind.config.js**

    module.exports = {
      mode: 'jit',
      purge: ['./src/**/*.{js,jsx,html}'],
      darkMode: false, // or 'media' or 'class'
      theme: {
        extend: {},
      },
      variants: {},
      plugins: [],
    }





    mkdir react
    cd react
    npm init
    npm install react react-dom
    npm install --save-dev @babel/core @babel/preset-react
    npm install --save-dev webpack webpack-cli webpack-dev-server babel-loader css-loader style-loader html-webpack-plugin postcss-loader
    npm install --save-dev tailwindcss postcss autoprefixer

