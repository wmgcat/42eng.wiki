# math
![math](https://github.com/wmgcat/42eng/blob/master/media/banner/math.png)
| method | description |
| --- | --- |
| math.distance(x1, y1, x2, y2) | search distance A to B points |
| math.direction(x1, y1, x2, y2) | search direction A to B points |
| math.sign(x) | return x to -1, 0, 1 |
| math.clamp(x, min, max) | clamp x to min/max |
| math.torad(x) | return radians |
| math.todeg(x) | return degreeds |
| math.distanddir(x1, y1, x2, y2) | return object (dist, dir) |
| math.lerp(a, b, step) | return A to B with step (0..1) |
| math.vector(...args) | added vector (alternative new Vector(...args)) |

example:
```js
let dir = math.direction(0, 0, 10, 15), speed = 10;
Add.debug(Math.cos(dir) * speed, Math.sin(dir) * speed);
```

## vector
| method | description |
| --- | --- |
| vector.add(x, y) | added point to vector |
| vector.sum(x, y=x, or Vector) | sum all points to x, y (or only x for all params), or other Vector's points|
| vector.multi(x, y=x or Vector) | it's same thing vector.sum but multiply |
| vector.clear(start, count=1) | clear points, if no arguments that clear all points |
| vector.draw(canvas, type='stroke', color='#000', cap='butt', join='miter') | draw vector, type=stoke/fill |

example:
```js
let vector = math.vector(10, 15, 17, 20, 8, 12);
vector.draw(cvs, 'fill', '#fff');
```

## collision
![collision](https://github.com/wmgcat/42eng/blob/master/media/banner/collision.png)
| method | description |
| --- | --- |
| math.collision.rect(px, py, x, y, w, h) | return true if point in rectangle |
| math.collision.circle(px, py, x, y, range) | return true if point in circle |
| math.collision.mouse.rect(x, y, w, h) | return true if mouse in rectangle |
| math.collision.mouse.grect(x, y, w, h) | return true if GUI mouse in rectangle |
| math.collision.mouse.circle(x, y, range) | return true if mouse in circle |
| math.collision.mouse.gcircle(x, y, range) | return true if GUI mouse in circle |

example:
```js
if (math.collision.rect(10, 10, 0, 0, 32, 32)) {
  Add.debug('this point is in rect');
}
```

# timer
![timer](https://github.com/wmgcat/42eng/blob/master/media/banner/timer.png)
| method | description |
| --- | --- |
| timer.create(x, multi) | return timer object |
| timer.check(loop) | return true if timer is done. if loop = true, timer is not reset |
| timer.delta() | return delta timer (0-1) |
| timer.count() | return counter timer done |
| timer.reset(x) | reset timer to start point or to x point |

example:
```js
let _timer = timer.create(10);
if (_timer.check(true)) {
  Add.debug('_timer is finish');
  _timer.reset();
}
```

# search
![search](https://github.com/wmgcat/42eng/blob/master/media/banner/search.png)
| method | description |
| --- | --- |
| search.distance(name, x, y, distance, offset=0) | return finded objects with assign name and distance |
| search.id(id) | return object finded for id |
| search.search(name) | return objects with finded names, if name = 'all' return all exist objects |
| search.count(name) | return count of objects |
| search.key(name, key, value) | return objects with finded name and key values |

example:
```js
let objs = search.key('test', 'item', 'sword');
if (objs) {
  objs.forEach(obj => {
    Add.debug('find object id: ', obj.id);
  });
}
```

# graphics
![graphics](https://github.com/wmgcat/42eng/blob/master/media/banner/graphics.png)
## cfg
| parameter | description |
| --- | ---|
| cfg.color.link.active | color for link hover |
| cfg.color.link.default | default color for link |
| cfg.color.rainbow | array of colors for rainbow text |
| cfg.color.images | link to object with images |

## methods
| method | description |
| --- | --- |
| Add.font(name, path) | added font and return true |
| graphics.init(canvas) | return graphics object |
| graphics.save(function) | save params under run function and load them before |
| graphics.rect(x, y, w, h, colour='#000', alpha, type='fill', widthLine) | draw rectangle (type: fill or stroke) |
| graphics.round(x, y, w, h, range, colour='#000', alpha, type='fill', widthLine) | draw roundtangle |
| graphics.circle(x, y, rad, start, end, colour='#000', alpha, type='fill', widthLine)  | draw circle, start and end - radians |
| graphics.ellipse(x, y, w, h, colour='#000', alpha, type='fill', widthLine) | draw ellipse |
| graphics.len(text, size=10, font='Arial') | return width text, work with lang.use |
| graphics.text(string, x, y) | draw text |
| graphics.text(string, x, y, color, alpha, size, font, type, align, widthLine) | draw text with others parameters |
| graphics.text(string, x, y, width, ...) | draw text width lines |
| graphics.text(BB, x, y, ...) | draw text width BB codes, include width and other parameters |
| graphics.parseBB(string) | parse text to object, example: [col=#f00]hello[/col] world, you can use own tags. col - change color, shake - shake text, rainbow - ))) |

example:
```js
let gr = graphics.init(canvas.cvs);
gr.rect(10, 10, 64, 64, '#f00');
gr.circle(48, 30, 16, 0, Math.PI * 2, '#ff0', .75);
gr.text('hello world', 30, 32 + Math.sin(current_time * .005) * 8, '#0f0', .5, 16, 'Consolas', 'fill', 'center-middle');
```

## bb-tags
| tag | description |
| --- | --- |
| image | [image]image.link[/image] |
| rainbow | [rainbow]text[/rainbow] |
| col | [col=#hex]text[/col] |
| shake | [shake]text[/shake] |
| link | [link=event]text[/link] |
| underline | [underline=#hex]text[/underline] |

# image
![image](https://github.com/wmgcat/42eng/blob/master/media/banner/image.png)
| method | description |
| --- | --- |
| Add.image(paths) | added images |
| image.create(path, left, top, w, h, xoff, yoff, count, speed) | add image on spritelist |
| image.draw(canvas, x, y, w, h, alpha, xscale, yscale, rotate) | draw image in canvas |
| image.copy() | return copy of image |

example:
```js
let img = false;
Add.image('./images/test.png').then(id => { img = image.create(id, 0, 0, 16, 16, 8, 12, 5, .125); });
if (img) {
  img.draw(canvas.cvs, 50, 50, 48, 48, 1, 1, 1, 45);
}
```

# socket
![socket](https://github.com/wmgcat/42eng/blob/master/media/banner/socket.png)
| method | description |
| --- | --- |
| socket.init(ip='localhost', port=8080, update) | connect to server, update is function with params server object data |
| socket.send(type, data) | send data to server |

example:
```js
  Example is lost... :(
```

# particle
![particle](https://github.com/wmgcat/42eng/blob/master/media/banner/particle.png)
| method | description |
| --- | --- |
| particle.create(params, x, y, gui) | added particle with params |
| Add.emitter(params, x, y, count, range, gui) | added particles to range, gui - true/false |

parameters of particle:
| key | description |
| --- | --- |
| image | select image to particle |
| is_life | set animation image to particle life |
| current_frame | select start image frame |
| is_randomize | random select start image frame  |
| angle, angle_start, angle_end | direction and rotate particle |
| alpha, alpha_start, alpha_end | alpha particle |
| scale, scale_start, scale_end | scale particle |
| life | set timer to life particle |
| speed | speed particle |

example:
```js
particle.create({
  image: image.create('img.test', 0, 0, 8, 8, 4, 4, 4, .125),
  scale_start: 0, scale_end: 1,
  alpha_start: 1, alpha_end: 0,
  speed: .05, angle_start: 0, angle_end: 359,
  life: 10
}, 50, 50);
```

# byte
![byte](https://github.com/wmgcat/42eng/blob/master/media/banner/byte.png)
| method | description |
| --- | --- |
| Byte(args..) | added new byte's object |
| byte.add(keys..) | add keys to key |
| byte.check(keys..) | return true if keys in key |
| byte.clear(keys..) | clear keys in key, if no arguments — all clean keys |

**bind - is default Byte object from engine, if you include byte module to game project**
default keys:
* uclick - mouse up click;
* dclick - mouse down click;
* hover - mouse hover, change mouse view;

example:
```js
if (mouse.x >= canvas.id.width * .5) {
  bind.add('hover');
  if (bind.check('uclick')) {
    Add.debug('mouse is on the right side!');
    bind.clear('uclick');
  }
}
```

# save
![save](https://github.com/wmgcat/42eng/blob/master/media/banner/save.png)
| method | description |
| --- | --- |
| save.save(data) | saving localStorage/cloud data, if data is Object, it to convert JSON.stringify |
| save.load(key) | loading localStorage/cloud data, return data if key finded |
| save.check(key) | return true if key is exist |
| save.clear(key) | clear key in localStorage/cloud data |

example:
```js
save.save({
  uid: Eng.id()
}).then(data => {
  Add.debug('saving! data:', data);
});
```

# language
![language](https://github.com/wmgcat/42eng/blob/master/media/banner/language.png)
| method | description |
| --- | --- |
| Add.language(path, short, is_first=false) | loading language pack |
| language.use(text, arg0..N) | translate text with path (example: ach.food), if need to use arguments, using %s (example: ach.food %s) |

example:
```js
/*
  [en.json]
  Data = {
    'button': {
     'play': "Play!",
     'score': "My score: %s"
    }
  };
*/
Add.language('./en.json', 'en', true);
let score = 42;
Add.debug(language.use('button.play'));
Add.debug(language.use('button.score', 42 + ''));
```

# audio
![audio](https://github.com/wmgcat/42eng/blob/master/media/banner/audio.png)
## cfg.setting
| parameter | description |
| --- | --- |
| sounds | Volume sounds track, default is 1 |
| music | Volume music track, default is 1 |
| mute | Mute all tracks, default is false |
| focus | Check focus window, default is false |
| user | Check first player event, default is false |
| listener | Max count for track, default is 10 |

## methods
| method | description |
| --- | --- |
| audio.play(audio, loop=false) | play audio |
| audio.volume(track, value) | set volume to track, range from 1 to 0 |
| audio.stop(audio) | stop audio |
| Add.audio(track, path) | add audio and set track |
| Add.audio(object) | Added more audios, example: { sounds: './audio/click.mp3', ... } |
| Eng.focus(value) | set focus to game window, if focus is false the game mutes sounds |

example:
```js
// init:
Add.audio({
  sounds: './audio/click.mp3',
  music: './audio/music/1.mp3'
});
audio.volume('sounds', 1);
audio.volume('music', .5);

audio.play('audio.music.1', true);

// update:
if (bind.check('uclick')) {
  audio.play('audio.click');
  bind.clear('uclick');
}
```