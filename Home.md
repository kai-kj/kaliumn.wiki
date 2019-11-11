# Getting Started

## Compiling

Include cmd.h with your project and link *winmm* when compiling.

At the top of your c file:

```c
#include "cmd.h"
```

When compiling (MinGW):

```
gcc [file-name].c -o [file-name] -lwinmm
```

## Basics

### Change the color of the text being printed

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

### Changing the screen size and title

You can change the screen size using [SetScreenSize()](https://github.com/k390983/cmd.h/wiki/Functions#setscreensizeint-width-int-height) and the title using [SetScreenTitle()](https://github.com/k390983/cmd.h/wiki/Functions#setscreensizeint-width-int-height).

```c
SetScreenSize(30, 20);
SetScreenTitle("Hello World!");
```

This sets the screen size to 30 * 20 and the title to *Hello World!*