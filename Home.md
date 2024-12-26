# 42eng
_this game engine wrote on pure javascript. it uses canvas 2d and system of modules_

## index.html
```html
<!doctype html>
<html>
  <head>
    <title>game_title</title>
    <meta name = 'viewport' content = 'width = device-width, user-scalable = no'>
    <meta charset = 'utf-8'>
    <script type = 'text/javascript' src = './42eng/eng.js'></script>
  </head>
  <body><script type = 'text/javascript' src = './index.js'></script></body>
</html>
```

## index.js
```js
import { Game } from '../42eng/eng.js';

export const _Game = new Game('game', {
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
| parametr | description |
| --- | --- |
| title | default is '42eng.js', change it to project name |
| debug | mode view Add.debug logs on console, default is false |
| grid | map grid, default is 32 |
| zoom | scale all game objects, default is 1 |
| modulepath | default path to folder of modules, default is './modules/' |

### build
| parametr | description |
| --- | --- |
| v | engine version |
| href | link to this repository or game |

### window
| parametr | description |
| --- | --- |
| width | set canvas width, default is 800 |
| height | set canvas height, default is 600 |
| fullscreen | set canvas to full webpage site and set width/height is 100% |
| id | element id for canvas, if id not found that create new canvas auto, default is game |

## server
1. install nodejs and npm packet:
```sh
  npm install -g http-server
```
and create ssl sertificates in the game folder:
```sh
  openssl genrsa 2048 > key.pem
  openssl req -x509 -days 365 -new -key key.pem -out cert.pem
  # added your info:
  # country name (2 letter code)
  # state or province Name (full name)
  # locality name (eg, city)
  # organization name (eg, company)
  # organizational unit name (eg, section)
  # common name (eg, fully qualified host name)
  # email address
```
2. create sh script or run command:
```sh
  http-server --ssl -c-1 -p 4242 -a 127.0.0.1
```
3. connect to website https://127.0.0.1:4242