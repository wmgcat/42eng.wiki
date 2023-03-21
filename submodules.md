# adv
| methods | description |
| --- | --- |
| adv.init(mode) | activate adv module, mode using for change adv methods (mode: yandex, vk) |
| adv.reward() | return Promise with data, if data is true then reward is show |
| adv.fullscreen() | return Promise with data, if data is true then banner is show |
| adv.profile() | return object with methods for player profile |
| adv.leaderboards.add(leaderboard, score) | set score for leaderboard |
| adv.leaderboards.get(leaderboard) | get score for leaderboard or false |