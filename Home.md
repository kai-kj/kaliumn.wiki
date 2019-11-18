<h2 align="center"><b>Compiling</b></h3>

Include kaliumn.h with your project and link *winmm* when compiling.

At the top of your c file:

```c
#include "kaliumn.h"
```

When compiling (MinGW):

```
gcc [file-name].c -o [file-name] -lwinmm
```

<h2 align="center"><b>Basics</b></h3>

### Change the text color

You can easily change the color of the text using [SetColor()](https://github.com/k390983/cmd.h/wiki/Functions#setcolor-int-foreground-int-background-int-foreground_intensity-int-background_intensity).

```c
SetColor(40, 30);
Printf("Red Foreground, Blue BackGround");
```
These are the color codes used by all functions in this project:

![ColorCode](SetColor.png)

### Moving the cursor

You can change the position of the cursor using [SetCursorPosition()](https://github.com/k390983/cmd.h/wiki/Functions#setcursorposition-int-x-int-y).

```c
SetCursorPosition(15, 20);
```

This moves the cursor to x = 15, y = 20.
> (0, 0) is the top-left corner.

Also you can show/hide the cursor using [SetCursorVisibility()](https://github.com/k390983/cmd.h/wiki/Functions#setcursorposition-int-x-int-y).

### Changing the window size and title

You can change the window size using [SetScreenSize()](https://github.com/k390983/cmd.h/wiki/Functions#setscreensizeint-width-int-height) and the title using [SetScreenTitle()](https://github.com/k390983/cmd.h/wiki/Functions#setscreensizeint-width-int-height).

```c
SetScreenSize(30, 20);
SetScreenTitle("Hello World!");
```

This sets the window size to 30 * 20 and the title to *Hello World!*

### Playing Audio

You can play audio using [PlayAudio()](https://github.com/k390983/cmd.h/wiki/Functions#playaudio-char-path100-int-repeat), pause it with [PauseAudio()](https://github.com/k390983/cmd.h/wiki/Functions#pauseaudio-char-path100), resume it with [ResumeAudio()](https://github.com/k390983/cmd.h/wiki/Functions#resumeaudio-char-path100), and stop it with [StopAudio()](https://github.com/k390983/cmd.h/wiki/Functions#stopaudio-char-path100).

First, load a mp3 file using [LoadAudio()]().

```c
int music = LoadAudio("music.mp3");

```

Now you can play, pause resume and stop the audio file.

```c
PlayAudio("sound.mp3", 0);
Sleep(1000);
PauseAudio("sound.mp3");
Sleep(1000);
ResumeAudio("sound.mp3");
Sleep(1000);
StopAudio("sound.mp3");
```

### Drawing to the screen

First, initialize the canvas and window.

```c
Startup(30, 20, "Drawing");
InitCanvas(30, 20, 71);
```
This will initialize the canvas with a width of 30px and a height of 20px. The background color will be white.    
Instead of [Startup()](https://github.com/k390983/cmd.h/wiki/Functions#startup-int-width-int-height-char-title100) you can also use [SetScreenSize()](https://github.com/k390983/cmd.h/wiki/Functions#setscreensizeint-width-int-height) and [SetScreenTitle()](https://github.com/k390983/cmd.h/wiki/Functions#setscreentitlechar-title100) but [Startup()](https://github.com/k390983/cmd.h/wiki/Functions#startup-int-width-int-height-char-title100) also hides the cursor, sets the console encoding to utf-8, and disables quick edit.

Next, load a texture and draw it to the canvas.

```c
int *newTexture = LoadTexture("texture");
DrawTexture(newTexture, 5, 10);
```
This will draw the texture to the canvas. The top-left corner of the texture will be positioned at (5, 10).      
The texture file can be easily made or edited by the [Texture Editor](https://github.com/k390983/cmd.h/wiki/Texture-Editor).
>**Texture Format Example**
I've used "・" as spaces to make it easier to see.
>```
>6,・4
>71・71・71・71・71・71・
>71・71・40・40・71・71・
>71・71・40・70・71・71・
>71・71・71・71・71・71・
>```
>This is a  6 * 4 texture with a red square on a white background.

Finally, display the canvas to the screen.

```c
Display();
```

You can also draw text using [DrawText()](https://github.com/k390983/cmd.h/wiki/Functions#drawtextint-input-int-color-int-xpos-int-ypos) or individual pixel using [DrawPixel()](https://github.com/k390983/cmd.h/wiki/Functions#drawpixelint-color-int-xpos-int-ypos).    
When making animations use [CleanCanvas()](https://github.com/k390983/cmd.h/wiki/Functions#cleancanvasint-color) to clean the canvas before drawing the next frame.
