# setup
1. download actual [build 42eng](https://github.com/wmgcat/42eng/releases)
2. index.html:
```html
<!doctype html>
<html>
  <head>
    <style>
      * {
        padding: 0;
        margin: 0;
        font-smooth: never;
        -webkit-font-smoothing : none;
      }
      body {
        height: 100vh;
        overflow-y: hidden;
      }
    </style>
    <script type = 'text/javascript' src = './42eng/eng.js'></script>
    <meta name = 'viewport' content = 'width = device-width, user-scalable = no'>
    <meta charset = 'utf-8'>
  </head>
  <body><script type = 'text/javascript' src = './game.js'></script></body>
</html>
```
3. game.js:
```js
cfg.debug = true;
let canvas = Add.canvas(async () => {
  // init
  Add.debug('hello world!');
}, t => {
  // update & draw
}, procent => {
  // loader
});
canvas.init().then(() => {
  canvas.update();
});
```

# server
1. install nodejs and npm packet:
```sh
  npm install -g http-server
```
2. create ssl sertificates in the game folder:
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
3. create sh script or run command:
```sh
  http-server --ssl -c-1 -p 4242 -a 127.0.0.1
```
4. connect to website https://127.0.0.1:4242

# cfg
| parametr | description |
| --- | --- |
| title | default is '42eng.js', change it to project name |
| debug | mode view Add.debug logs on console, default is false |
| grid | map grid, default is 32 |
| zoom | scale all game objects, default is 1 |
| modulepath | default path to folder of modules, default is './modules/' |

## build
| parametr | description |
| --- | --- |
| v | engine version |
| href | link to this repository or game |

## window
| parametr | description |
| --- | --- |
| width | set canvas width, default is 800 |
| height | set canvas height, default is 600 |
| fullscreen | set canvas to full webpage site and set width/height is 100% |
| id | element id for canvas, if id not found that create new canvas auto, default is game |

# functions
| method | description |
| --- | --- |
| Add.canvas(init, update, draw) | initialize canvas game |
| Add.object(name, x=0, y=0, id=false) | Added object from template |
| Add.script(path...) | Added scripts to project |
| Add.error(message, code=0) | Added error message with code |
| Add.rule(char, key, ...) | Added key binding to macros |
| Add.gui(function) | Added method to gui draw |
| Add.debug(text or args) | Added messages to console only if cfg.debug = true |
| Add.module(path...) | Added module to project with cfg.modulepath support |
| Eng.id() | return uniqie id, example is '#id2874a827.2874a827.2874a827.2874a827' |
| Eng.copy(object) | return copy of object |
| Eng.console() | return info about engine |

# error codes
| code | key | description |
| --- | --- | --- |
| 1 | NOFILE | File is not find |
| 2 | NOSUPPORT | Technology is not support |
| 3 | API | Error at the API <Platform> |