# Converting fonts to MSDF

1. Install converter
    1. Install [Node](https://nodejs.org/en/download/) and the “necessary tools” coming with its installer (this might take several minutes)
    2. Install https://soimy.github.io/msdf-bmfont-xml/

```
npm install msdf-bmfont-xml -g
```

2. Open terminal and change into directory
```
mkdir fontConversion
cd fontConversion
```

3. Download character set (Using the 212 characters of the extended ascii character table might be excessive):
https://www.dropbox.com/s/paunc0qyo8alys7/eascii%20%281%29.txt?dl=1
  - Alternatively you can copy and paste the following line into a file called `eascii.txt` (Don't forget to include the leading space):
```
 !"#$%&()*,-./0123456789:;<>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^_`abcdefghijklmnopqrstuvwxyz{|}~€‚ƒ„…ˆŠ‹ŒŽ‘’“”•–—˜™š›œžŸ¡¢£¤¥¦§¨©ª«¬­®¯°±²³´µ¶·¸¹º»¼½¾¿ÀÁÂÃÄÅÆÇÈÉÊËÌÍÎÏÐÑÒÓÔÕÖ×ØÙÚÛÜÝÞßàáâãäåæçèéêëìíîïðñòóôõö÷øùúûüýþÿ
```

4. Download fonts (e.g. from fonts.google.com)
Example conversion lines:

```
msdf-bmfont --reuse -i eascii.txt -m 512,512 -s 43 -r 10 -p 1 -t msdf -o Roboto-Black.png Roboto-Black.ttf
```

- Optimize size and radius parameters to nicely fill a single atlas file
- Copy the `.fnt` and `.png` to `T3/Resources/fonts/` folder
- Select `.fnt` file for [RenderText] operator

5. Copy the `.png` and `.fnt` into your `Resources/`-folder and Load the .fnt file in Tooll.

---




⚠Not supported by T3:
Combining multiple fonts into a single atlas (e.g. for bold/light rendering within a single draw call)

```
msdf-bmfont --reuse -i eascii.txt  -m 1024,512 -s 40 -r 10 -p 1 -t msdf -o Roboto-LightBlack.png Roboto-Black.ttf
```
