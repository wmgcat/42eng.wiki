# adv
| methods | description |
| --- | --- |
| adv.init(mode) | activate adv module, mode using for change adv methods (mode: yandex, vk) |
| adv.reward() | return Promise with data, if data is true then reward is show |
| adv.fullscreen() | return Promise with data, if data is true then banner is show |
| adv.profile() | return object with methods for player profile |
| adv.leaderboards.add(leaderboard, score) | set score for leaderboard |
| adv.leaderboards.get(leaderboard) | get score for leaderboard or false |

example:
```js
// init:
adv.init('yandex').then(mode => {
  adv.fullscreen().then(e => {
    Add.debug('adv is init and show fullscreeen ads');
    adv.leaderboards.get('test').then(data => {
      Add.debug('my score is ', data);
    });
  });
});
```