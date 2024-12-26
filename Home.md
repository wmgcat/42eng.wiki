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