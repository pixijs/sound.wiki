Welcome to the pixi-sound wiki!

### PixiAnimate Integration

PixiAnimate is a [runtime](https://github.com/jiborobot/pixi-animate) and [extension](https://github.com/jiborobot/pixi-animate-extension) for Adobe Animate 2015+ which exports Pixi.js content. PixiAnimate supports dispatching audio play events, but doesn't actually play the audio file. To hook-up **pixi-sound** to play audio files, simply add this code to your project:

```js
PIXI.animate.sound.on('play', (alias, loop) => { 
    PIXI.sound.play(alias, {loop});
});
```

_Note: Make sure **pixi-sound** is imported after **pixi-animate**, see [issue](https://github.com/pixijs/pixi-sound/issues/18#issuecomment-300804536)._

### AMD Integration

See [comment](https://github.com/pixijs/pixi-sound/issues/53#issuecomment-353737923) for use with RequireJS.

```js
requirejs.config({
    paths: {
        'pixi.js': '../node_modules/pixi.js/dist/pixi.min',
        'pixi-sound': '../node_modules/pixi-sound/dist/pixi-sound'
    },
    shim: {
        'pixi-sound': {
            deps: ['pixi.js']
        }
    }
})
```