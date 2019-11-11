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
