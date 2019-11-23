<h2 align="center"><b>Functions</b></h3>

<br>

A list of all functions in kaliumn

<br>

----

<h3 align="center"><b>KAL_SetColor()</b></h3>

#### Description
Sets console text color using [SetConsoleTextAttribute()](https://docs.microsoft.com/en-us/windows/console/setconsoletextattribute) from [windows.h](https://docs.microsoft.com/en-gb/windows/console/)

See [Color Codes](https://github.com/k390983/kaliumn/wiki#change-the-text-color) for colors

#### Parameters

```cpp
void KAL_SetColor(const int FOREGROUND, const int BACKGROUND)
```

| *int* foreground |
| ------------------------------------------- |
| foreground color |

| *int* background|
| ------------------------------------------- |
| background color |

| *int* foreground_intensity |
| ------------------------------------------- |
| 0: False |
| 1: True |

| *int* background_intensity |
| ------------------------------------------- |
| 0: False |
| 1: True |

#### Return Value

This function does not return any value.

<br><br>

----

<h3 align="center"><b>KAL_SetCursorVisibility()</b></h3>

#### Description

Changes console cursor visibility using [SetConsoleCursorInfo()](https://docs.microsoft.com/en-us/windows/console/setconsolecursorinfo) from [windows.h](https://docs.microsoft.com/en-gb/windows/console/)

#### Parameters

```cpp
void KAL_SetCursorVisibility(const int VISIBILITY)
```

| *int* visibility |
| ----------------------------------- |
| 0: invisible |
| 1: visible |

#### Return Value

This function does not return any value.

<br><br>

----

<h3 align="center"><b>KAL_SetCursorPosition()</b></h3>

#### Description

Changes cursor position using [SetConsoleCursorPosition()](https://docs.microsoft.com/en-us/windows/console/setconsolecursorposition) from [windows.h](https://docs.microsoft.com/en-gb/windows/console/)

#### Parameters

```cpp
void KAL_SetCursorPosition(int x, int y)
```

| *int* x |
| -------------------- |
| x coord |

| *int* y  |
| -------------------- |
| y coord |

#### Return Value

This function does not return any value.

<br><br>

----

<h3 align="center"><b>KAL_GetMousePositionX()</b></h3>

#### Description

This function returns the x coordinate of the cursor

#### Parameters

```cpp
int KAL_GetMousePositionX()
```

This function does not have any parameters.

#### Return Value

Returns the x coordinate of the cursor relative to the screen ( ***int*** )

<br><br>

----

<h3 align="center"><b>KAL_GetMousePositionY()</b></h3>

#### Description

This function returns the y coordinate of the cursor

#### Parameters

```cpp
int KAL_GetMousePositionY()
```

This function does not have any parameters.

#### Return Value

Returns the y coordinate of the cursor relative to the screen ( ***int*** )

<br><br>

----

<h3 align="center"><b>KAL_Startup()</b></h3>

#### Description

Changes the screen size, hides the cursor, sets the console encoding to utf-8 and sets the console title

#### Parameters

```cpp
void KAL_Startup(int width, int height, const char TITLE[])
```

| *int* height |
| ------------------------- |
| window height |

| *int* width |
| ------------------------ |
| window width |

| *char* title  |
| ------------- |
| console title |

#### Return Value

This function does not return any value.

<br><br>

----

<h3 align="center"><b>KAL_SetScreenSize()</b></h3>

#### Description

Changes the screen size

#### Parameters

```cpp
void KAL_ScreenSize(int width, int height)
```

| int width |
| ---- |
| window width |

| int height |
| ---- |
| window height |

#### Return Value

This function does not return any value.

<br><br>

----

<h3 align="center"><b>KAL_SetScreenTitle()</b></h3>

#### Description

Changes the screen title

#### Parameters

```cpp
void KAL_ScreenTitle(const char TITLE[])
```

| char title |
| ---- |
| console title |

#### Return Value

This function does not return any value.

<br><br>

----

<h3 align="center"><b>KAL_LoadAudio()</b></h3>

#### Description

Loads mp3 file to ***int*** variable and prepares the sound to be used by other functions

#### Parameters

```cpp
int KAL_LoadAudio(const char TITLE[])
```

| *char* path[100] |
| ---- |
| path to audio file(mp3) |

#### Return Value

Returns the id of the audio sent to [mciSendString()](https://docs.microsoft.com/en-us/previousversions/dd757161(v%3Dvs.85)) ( ***int*** )

<br><br>

----

<h3 align="center"><b>KAL_PlayAudio()</b></h3>

#### Description

Uses [mciSendString()](https://docs.microsoft.com/en-us/previousversions/dd757161(v%3Dvs.85)) to play sounds.

#### Parameters

```cpp
void KAL_PlayAudio(const int INPUT, const int REPEAT)
```

| *int* path |
| ------------------------ |
| sound id |

| *int* repeat (default: 0) |
| ------------------------- |
| 0: false |
| 1: true |

#### Return Value

This function does not return any value.

<br><br>

----

<h3 align="center"><b>KAL_PauseAudio()</b></h3>

#### Description

Uses [mciSendString()](https://docs.microsoft.com/en-us/previousversions/dd757161(v%3Dvs.85)) to pause sounds.

#### Parameters

```cpp
void KAL_PauseAudio(const int INPUT)
```

| *int* path |
| ------------------------ |
| sound id |

#### Return Value

This function does not return any value.

<br><br>

----

<h3 align="center"><b>KAL_ResumeAudio()</b></h3>

#### Description

Uses [mciSendString()](https://docs.microsoft.com/en-us/previousversions/dd757161(v%3Dvs.85)) to resume paused sounds.

#### Parameters

```cpp
void KAL_ResumeAudio(const int INPUT)
```

| *int* path |
| ------------------------ |
| sound id |

#### Return Value

This function does not return any value.

<br><br>

----

<h3 align="center"><b>KAL_StopAudio()</b></h3>

#### Description

Uses [mciSendString()](https://docs.microsoft.com/en-us/previousversions/dd757161(v%3Dvs.85)) to stop paused sounds.

#### Parameters

```cpp
void KAL_StopAudio(const int INPUT)
```

| *int* path |
| ------------------------ |
| sound id |

#### Return Value

This function does not return any value.

<br><br>

----

<h3 align="center"><b>KAL_LoadTexture()</b></h3>

#### Description

Loads texture to int to be drawn by Draw()

Textures can be drawn using the TextureEditor Tool

See [Color Codes]() for colors (99 = transparent)

<details><summary><b>Texture format</b></summary>

・ = space

```
height,・width
[pixel 0, 0]・[pixel 1, 0]・[pixel 2, 0]・
[pixel 0, 1]・[pixel 1, 1]・[pixel 2, 1]・  . . .
[pixel 0, 2]・[pixel 1, 2]・[pixel 2, 2]・
                   .
                   .
                   .
```

| height |
| ----------------- |
| height of texture |

| width |
| ----------------- |
| width of texture |

| [pixel x, y] |
| ------------------------------------------------------------ |
| color code for pixel `first digit: color` `second digit: intensity` |

</details>

#### Parameters

```cpp
int *KAL_LoadTexture(const char PATH[])
```

| *char* path |
| ----------------------- |
| path to file |

#### Return Value

Returns the pointer to texture array

<br><br>

----

<h3 align="center"><b>KAL_DestroyTexture()</b></h3>

#### Description

Frees memory used by texture

#### Parameters

```cpp
void KAL_DestroyTexture(int *texture)
```

| *int* *texture |
| ---- |
| texture name |

#### Return Value

Returns the pointer to texture array

<br><br>

----

<h3 align="center"><b>KAL_InitCanvas()</b></h3>

#### Description

Initializes canvas to be displayed to the console

#### Parameters

```cpp
void KAL_InitCanvas(const int WIDTH, const int HEIGHT, const int COLOR)
```

|int width |
| ---- |
|width of canvas |

|int height |
| ---- |
|height of canvas |

|int color |
| ---- |
|background color for canvas |

#### Return Value

This function does not return any value.

<br><br>

----

<h3 align="center"><b>KAL_CleanCanvas()</b></h3>

#### Description

Cleans canvas

#### Parameters

```cpp
void KAL_CleanCanvas(const int COLOR)
```

| int color |
| --------------------------- |
| background color for canvas |

#### Return Value

This function does not return any value.

<br><br>

----

<h3 align="center"><b>KAL_DrawTexture()</b></h3>

#### Description

Draws texture to canvas

#### Parameters

```cpp
void KAL_DrawTexture(const int *TEXTURE, const int XPOS, const int YPOS)
```

| int texture |
| ---- |
| texture to be drawn to canvas |

|int xPos |
| ---- |
| x position |

| int yPos |
| ---- |
|x position |

#### Return Value

This function does not return any value.

<br><br>

----

<h3 align="center"><b>KAL_DrawPixel()</b></h3>

#### Description

Draws individual pixels to canvas

#### Parameters

```cpp
void KAL_DrawPixel(const int COLOR, const int XPOS, const int YPOS)
```

| int color |
| ---- |
| color of pixel |

|int xPos |
| ---- |
| x position |

| int yPos |
| ---- |
|x position |

#### Return Value

This function does not return any value.

<br><br>

----

<h3 align="center"><b>KAL_DrawChar()</b></h3>

#### Description

Draws text to canvas

#### Parameters

```cpp
void KAL_DrawChar(const char INPUT[], const int COLOR, const int XPOS, const int YPOS)
```

| int input[] |
| ---- |
| text to be drawn to canvas |

| int color |
| ---- |
| color of text |

|int xPos |
| ---- |
| x position |

| int yPos |
| ---- |
|x position |

#### Return Value

This function does not return any value.

<br><br>

----

<h3 align="center"><b>KAL_Display()</b></h3>

#### Description

Displays canvas to console

#### Parameters

```cpp
void KAL_Display()
```

This function does not have any parameters.

#### Return Value

This function does not return any value.

<br><br>

----

<h3 align="center"><b>KAL_GetFPS()</b></h3>

#### Description

Returns current fps.

#### Parameters

```cpp
float KAL_GetFPS()
```

This function does not have any parameters.

#### Return Value

Returnes the current fps ( ***float*** )


<br><br>

----
