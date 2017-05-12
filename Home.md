Welcome to the pixi-sound wiki!

### PixiAnimate Integration

PixiAnimate is a [runtime](https://github.com/jiborobot/pixi-animate) and [extension](https://github.com/jiborobot/pixi-animate-extension) for Adobe Animate 2015+ which exports Pixi.js content. PixiAnimate supports dispatching audio play events, but doesn't actually play the audio file. To hook-up **pixi-sound** to play audio files, simply add this code to your project:

```js
PIXI.animate.sound.on('play', (alias, loop) => { 
    PIXI.sound.play(alias, {loop});
});
```

_Note: Make sure **pixi-sound** is imported after **pixi-animate**, see [issue](https://github.com/pixijs/pixi-sound/issues/18#issuecomment-300804536)._