Welcome to the pixi-sound wiki!

### PixiAnimate Integrating

PixiAnimate is a [runtime](https://github.com/jiborobot/pixi-animate) and [extension](https://github.com/jiborobot/pixi-animate-extension) for Adobe Animate 2015+ which exports Pixi.js content. PixiAnimate support dispatching audio play events, but doesn't actually play the audio file. Too hook-up **pixi-sound** to play audio files, simply add this:

```js
PIXI.animate.sound.on('play', (alias, loop) => { 
    PIXI.sound.play(alias, {loop});
});
```

_Note: There's one gotchya, which is to make sure **pixi-sound** is imported after **pixi-animate**, see [issue](https://github.com/pixijs/pixi-sound/issues/18#issuecomment-300804536)._