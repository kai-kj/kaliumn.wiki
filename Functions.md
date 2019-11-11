### SetColor (int foreground, int background, int foreground_intensity, int background_intensity)

Sets console text color using [SetConsoleTextAttribute()](https://docs.microsoft.com/en-us/windows/console/setconsoletextattribute) from [windows.h](https://docs.microsoft.com/en-gb/windows/console/)

![cmd_colors](cmd_colors.png)

| *int* foreground (default: White) |
| --------------------------------- |
| 0: Black                          |
| 1: Blue                           |
| 2: Green                          |
| 3: Cyan                           |
| 4: Red                            |
| 5: Magenta                        |
| 6: Yellow                         |
| 7: White                          |

| *int* background (default: White) |
| --------------------------------- |
| 0: Black                          |
| 1: Blue                           |
| 2: Green                          |
| 3: Cyan                           |
| 4: Red                            |
| 5: Magenta                        |
| 6: Yellow                         |
| 7: White                          |

| *int* foreground_intensity (default: False) |
| ------------------------------------------- |
| 0: False                                    |
| 1: True                                     |

| *int* background_intensity (default: False) |
| ------------------------------------------- |
| 0: False                                    |
| 1: True                                     |

----



### SetCursorVisibility (int visibility)

Changes console cursor visibility using [SetConsoleCursorInfo()](https://docs.microsoft.com/en-us/windows/console/setconsolecursorinfo) from [windows.h](https://docs.microsoft.com/en-gb/windows/console/)

| *int* visibility (default: Visible) |
| ----------------------------------- |
| 0: invisible                        |
| 1: visible                          |

----



### SetCursorPosition (int x, int y)

Changes cursor position using [SetConsoleCursorPosition()](https://docs.microsoft.com/en-us/windows/console/setconsolecursorposition) [windows.h](https://docs.microsoft.com/en-gb/windows/console/)

| *int* x (default: 0) |
| -------------------- |
| x coord (>= 0)       |

| *int* y (default: 0) |
| -------------------- |
| y coord (>= 0)       |

----



### Startup (int width, int height, char title[100])

Changes the screen size, hides the cursor, sets the console encoding to utf-8 and sets the console title

| *int* height (default: 0) |
| ------------------------- |
| window height (>= 0)      |

| *int* width (default: 0) |
| ------------------------ |
| window width (>= 0)      |

| *char* title  |
| ------------- |
| console title |

----



### SetScreenSize(int width, int height)
Changes the screen size

| int width (default: 0)     |
| ---- |
| window width (characters)     |

| int height (default: 0)     |
| ---- |
| window height (characters)     |

----

### SetScreenTitle(char title[100])
Changes the screen title

| char title     |
| ---- |
| console title     |

----



### PlayAudio (char path[100], int repeat)

Uses [mciSendString()](https://docs.microsoft.com/en-us/previousversions/dd757161(v%3Dvs.85)) to play sounds.

| *char* path              |
| ------------------------ |
| path to audio file (mp3) |

| *int* repeat (default: 0) |
| ------------------------- |
| 0: false                  |
| 1: true                   |

----



### PauseAudio (char path[100])

Uses [mciSendString()](https://docs.microsoft.com/en-us/previousversions/dd757161(v%3Dvs.85)) to pause sounds.

| *char* path              |
| ------------------------ |
| path to audio file (mp3) |

----



### ResumeAudio (char path[100])

Uses [mciSendString()](https://docs.microsoft.com/en-us/previousversions/dd757161(v%3Dvs.85)) to resume paused sounds.

| *char* path              |
| ------------------------ |
| path to audio file (mp3) |

----



### StopAudio (char path[100])

Uses [mciSendString()](https://docs.microsoft.com/en-us/previousversions/dd757161(v%3Dvs.85)) to stop paused sounds.

| *char* path              |
| ------------------------ |
| path to audio file (mp3) |

----



### *LoadTexture(char path[100])

Loads texture to *int to be drawn by Draw()
Textures can be drawn using the TextureEditor Tool

> **Texture format** (* = space)
>
> ```
> height,*width
>   [pixel 0, 0]*[pixel 1, 0]*[pixel 2, 0]* 
>   [pixel 0, 1]*[pixel 1, 1]*[pixel 2, 1]*  . . .
>   [pixel 0, 2]*[pixel 1, 2]*[pixel 2, 2]* 
>                    .
>                    .
>                    .
> ```
>
> | height            |
> | ----------------- |
> | height of texture |
>
> | width            |
> | ----------------- |
> | width of texture |
> 
> | [pixel x, y]  (99: transparent)                              |
> | ------------------------------------------------------------ |
> | color code for pixel `first digit: color` `second digit: intensity` |
>

| *char* path             |
| ----------------------- |
| path to file |

----



### InitCanvas(int width, int height, int color)

Initializes canvas to be displayed to the console

|int width      |
| ---- |
|width of canvas      |

|int height      |
| ---- |
|height of canvas      |

|int color      |
| ---- |
|background color for canvas      |

----



### CleanCanvas(int color)

Cleans canvas

| int color |
| --------------------------- |
| background color for canvas |

----



### DrawTexture(int *texture, int xPos, int yPos)

Draws texture to canvas

| int *texture     |
| ---- |
| texture to be drawn to canvas     |

|int xPos      |
| ---- |
| x position   |

| int yPos     |
| ---- |
|x position       |

----



### DrawPixel(int color, int xPos, int yPos)
Draws individual pixels to canvas

| int color     |
| ---- |
| color of pixel     |

|int xPos      |
| ---- |
| x position   |

| int yPos     |
| ---- |
|x position       |

----



### DrawPixel(int input[], int color, int xPos, int yPos)
Draws text to canvas

| int input[]     |
| ---- |
| text to be drawn to canvas   |

| int color     |
| ---- |
| color of text   |

|int xPos      |
| ---- |
| x position  |

| int yPos     |
| ---- |
|x position      |

### Display()

Displays canvas to console

----



### GetFPS()

Returns current fps.
