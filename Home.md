# 42eng
42eng is a game engine written in pure JavaScript using WebGL for high-performance graphics. This project is designed for developing games with fast rendering and flexible configuration.

## package.json
```json
{
  "name": "Project Name",
  "version": "1.0.0",
  "description": "Project description",
  "scripts": {
    "dev": "rspack serve",
    "build": "rspack -w"
  },
  "keywords": [],
  "author": "You Name",
  "license": "ISC",
  "dependencies": {
    "@babel/core": "^7.26.0",
    "@babel/preset-env": "^7.26.0",
    "@rspack/cli": "^1.1.8",
    "@rspack/core": "^1.1.8",
    "@rspack/plugin-html": "^0.5.8",
    "babel-loader": "^9.2.1",
    "csv-loader": "^3.0.5"
  }
}
```

## rspack.config.js
```js
const HtmlRspackPlugin = require('@rspack/plugin-html').default,
      path = require('path');

module.exports = {
  entry: './index.js',
  output: {
    path: path.resolve(__dirname, 'dist'),
    filename: 'index.bundle.js',
    publicPath: ''
  },
  devServer: {
    static: { directory: path.join(__dirname, 'dist') },
    compress: false,
    open: true,
    hot: false,
    liveReload: true,
    port: 8080,
    client: {
      overlay: false,
      reconnect: 3,
      progress: true
    }
  },
  module: {
    rules: [
      {
        test: /\.js$/i,
        use: 'babel-loader'
      },
      {
        test: /\.(png|jpg|svg|mp3|gif)$/i,
        type: 'asset',
        parser: {
          dataUrlCondition: {
            maxSize: 8192
          }
        }
      },
      {
        test: /\.csv$/,
        use: {
          loader: 'csv-loader',
          options: {
            dynamicTyping: true,
            header: false,
            skipEmptyLines: true
          }
        }
      }
    ]
  },
  plugins: [
    new HtmlRspackPlugin({
      inject: false,
      filename: 'index.html',
      templateContent: ({ compilation }) => {
        const js = compilation.assets['main.bundle.js'].source(),
              title = 'Project Name';
        return `
          <!doctype html>
          <html>
            <head>
              <title>${title}</title>
              <meta charset = 'utf-8'>
              <meta name = 'viewport' content = 'width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, shrink-to-fit=no'>
            </head>
            <body>
              <canvas id = 'game'></canvas>
              <script type = 'text/javascript'>${js}</script>
            </body>
          </html>
        `;
      }
    })
  ],
  performance: {
    maxEntrypointSize: 512000,
    maxAssetSize: 512000
  },
  optimization: {
    minimize: true
  }
};
```

## index.js
```js
import { Game } from './42eng/eng.js';

export const _Game = new Game('game', { // cfg:
  smooth: false,
  percent: 1,
  hideCursor: false,
  pixel: true,
  hdrmax: false,
  multitab: true
});

_Game.loaded = true;
_Game.update((dt, cvs, ratio) => {
  cvs.rect(0, 0, cvs.w, cvs.h, '#acc656');
});
```

## cfg
| parameter | description |
| --- | --- |
| title | Default is '42eng.js', change it to the project name |
| debug | Enables debug mode and adds debug logs to the console, default is false |

### build
| parameter | description |
| --- | --- |
| v | Engine version |
| href | Link to this repository or game |

### window
| parameter | description |
| --- | --- |
| width | Set canvas width, default is 800 |
| height | Set canvas height, default is 600 |
| fullscreen | Set canvas to fullscreen (100% width/height) |
| id | Element id for canvas, if id not found that create new canvas auto, default is **game** |