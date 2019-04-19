Just a little fast tips for who like me search and want manage spriteAudio with a sofware.
If like me your audio source files are from pro like `https://www.boomlibrary.com/`
All file are mixed with multi sound.

## Steps

1. [Download](https://www.audacityteam.org/) **Audacity** it free and open-source.

2. Open you audio file in Audacity

3. Select and highlight a region you want to make a sprite
![image](https://user-images.githubusercontent.com/24865815/56443383-6342a400-62c2-11e9-801c-053b1ef30f0b.png)

4. Use key `ctrl+B` (Windows or Linux) `command+B` (macOS) to add label regions. Give it a name.
![image](https://user-images.githubusercontent.com/24865815/56443407-879e8080-62c2-11e9-9212-1e02f14f749e.png)

5. Repeat the process for other regions. You can also adjust the region with `shift+click`
![image](https://user-images.githubusercontent.com/24865815/56443467-caf8ef00-62c2-11e9-97e1-6cbbede368bf.png)

6. Export labels by going to File > Export > Export Labels...
![image](https://user-images.githubusercontent.com/24865815/56443498-f24fbc00-62c2-11e9-9932-d17b8ddc2548.png)

7. Convert the labels text file to valid JSON for pixi-sound using this NodeJS Script:

**convert.js**

```js
const data = require('fs').readFileSync(process.argv[2], 'utf8');
const result = {};
data.split('\n')
  .filter(line => !!line)
  .map(line => line.split('\t'))
  .forEach(([start, end, name]) => result[name] = { start, end });
console.log(JSON.stringify(result, null, '  '));
```
```shell
node convert.js labels-from-audacity.txt
```

Alternatively, you can use this one-liner.
```shell
node -e 'const o={};require("fs").readFileSync(process.argv[1],"utf8").split("\n").filter(l=>!!l).map(l=>l.split("\t")).forEach(([l,r,t])=>o[t]={start:l,end:r}),console.log(JSON.stringify(o,null,"  "))' labels-from-audacity.txt
```

Should return an object like this:

```json
{
  "boing_1": {
    "start": "0.225725",
    "end": "0.767466"
  },
  "boing_2": {
    "start": "2.257252",
    "end": "2.988601"
  },
  "boing_3": {
    "start": "4.577707",
    "end": "5.354201"
  },
  "boing_4": {
    "start": "6.871075",
    "end": "7.620482"
  },
  "boing_5": {
    "start": "11.322375",
    "end": "11.864116"
  }
}
```

9. Enjoy Sprites with pixi-sound.

