Add.audio(src, src2, srcN), где src - путь к аудиофайлу формата .ogg / .wav

пример:
`
Add.audio('./test.wav');
`

все загруженные файлы вызываются без формата файла, например: `test.wav` = `test`, а `audio/test.wav` = `audio.test`

методы для работы с audio: sound_play, sound_stop