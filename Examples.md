<h2 align="center"><b>Examples</b></h3>

**※The functions in these examples don't have the `KAL_` namespace.**

### Play sound

A simple program that plays/pauses/resumes/stops a mp3 file.

<details><summary>main.c</summary>

```c
#include <stdlib.h>
#include <stdio.h>
#include "../../kaliumn.h"
int main(void)
{
    Startup(40, 20, "soundDemo");
    //load music file
    int music;
    music = LoadAudio("music.mp3");
    //play music
    printf("playing music\n");
    PlayAudio(music, 0);
    Sleep(5000);
    //pause music
    printf("pausing music\n");
    PauseAudio(music);
    Sleep(5000);
    //resume music
    printf("resuming music\n");
    ResumeAudio(music);
    Sleep(5000);
    //stop music
    printf("stopping music\n\n");
    StopAudio(music);
    printf("press ENTER to finish\n");
    getchar();
}
```
</details>

### Bouncing Ball

A program that renders and animates a texture.   
**Very high fps**

![](https://github.com/k390983/kaliumn/blob/master/assets/bouncingBall.gif)

<details><summary>main.c</summary>

```c
#include <stdlib.h>
#include <stdio.h>
#include "../../kaliumn.h"
#define SPEED 0.1
int main(void)
{
	int x, y;
	int WIDTH = 50;
	int HEIGHT = 30;
	int xDirection = 0;
	int yDirection = 0;
	char fpsChar[100];
	int *player = LoadTexture("texture");
	float lastFrame = 0;
	//Initialize Canvas
	Startup((WIDTH) * 2, HEIGHT, "test");
	InitCanvas(WIDTH, HEIGHT, 71);
	x = 0;
	y = 0;
	while(1)
	{
		if(GetTime() - lastFrame > SPEED)
		{
			lastFrame = GetTime();
			//Collision + Movement
			if(x == 0)
			{
				xDirection = 0;
			}
			if(x + player[0] == WIDTH)
			{
				xDirection = 1;
			}
			if(y == 0)
			{
				yDirection = 0;
			}
			if(y + player[1] == HEIGHT)
			{
				yDirection = 1;
			}
			if(xDirection == 0)
			{
				x++;
			}
			else
			{
				x--;
			}

			if(yDirection == 0)
			{
				y++;
			}
			else
			{
				y--;
			}
		}
		//Clean canvas
		CleanCanvas(71);
		//Draw ball and fps
		DrawTexture(player, x, y);
		sprintf(fpsChar, "fps: %f", GetFPS());
		DrawChar(fpsChar, 40, 0, 0);
		//Display canvas to screen
		Display();
	}
}
```
</details>

<details><summary>texture</summary>

```
8, 8
99 99 41 41 41 41 99 99
99 41 41 41 41 41 41 99
41 41 41 41 41 41 41 41
41 41 41 41 41 41 41 40
41 41 41 41 41 41 40 40
40 40 41 41 40 40 40 40
99 40 40 40 40 40 40 99
99 99 40 40 40 40 99 99
```
</details>

### Mouse Position

This program prints the mouse position to the screen.

![](https://github.com/k390983/kaliumn/blob/master/assets/mousePos.gif)

<details><summary>main.c</summary>

```c
#include <stdlib.h>
#include <stdio.h>
#include "../../kaliumn.h"
int main(void)
{
    //initialize screen
    Startup(60, 30, "mousePositionDemo");
    int x, y;
    while (1)
    {
        //get mouse position
        x = GetMousePositionX();
        y = GetMousePositionY();
        system("cls");
        printf("%d, %d", x, y);
    }
}
```
</details>

### Calculator

A simple calculator that uses mouse input.

![](https://github.com/k390983/kaliumn/blob/master/assets/calculator.gif)

<details><summary>main.c</summary>

```c
#include <stdlib.h>
#include <stdio.h>
#include "../../kaliumn.h"
//textures
int *zero, *one, *two, *three, *four, *five, *six, *seven, *eight, *nine;
int *dec, *add, *sub, *multi, *divi, *enter, *clear;
int beep;
int decState = 0;
int lButtonState = 0;
int mouseX, mouseY;
int mode = 0;
double currentValue = 0;
double previousValue = 0;
//input numbers
void Input(int input)
{
    if(decState == 0) //above decimal point
    {
        currentValue = currentValue * 10 + input;
    }
    else //below decimal point
    {
        float num = input;
        int i;
        for(i = 0; i < decState; i++)
        {
            num = num / 10;
        }
        currentValue = currentValue + num;
        decState++;
    }
}
//calculate awnser
void Calculate()
{
    switch(mode)
    {
        case 1:
            currentValue = currentValue + previousValue;
            break;
        case 2:
            currentValue = currentValue - previousValue;
            break;
        case 3:
            currentValue = currentValue * previousValue;
            break;
        case 4:
            currentValue = currentValue / previousValue;
            break;
        default:
            break;
        mode = 0;
    }
}
//c button
void Reset()
{
    decState = 0;
    mode = 0;
    currentValue = 0;
    previousValue = 0;
}
// mouse position and clicks
void Control()
{
    if((GetKeyState(VK_LBUTTON) & 0x8000))
	{
        if(lButtonState == 0)
        {
            lButtonState = 1;
            mouseX = GetMousePositionX() / 2;
            mouseY = GetMousePositionY();
            PlayAudio(beep, 0);
            //numbers
            if(mouseX > 6 - 1 && mouseX < 6 + 3 && mouseY > 23 - 1 && mouseY < 23 + 5)
            {
                Input(0);
            }
            else if(mouseX > 1 - 1 && mouseX < 1 + 3 && mouseY > 17 - 1 && mouseY < 17 + 5)
            {
                Input(1);
            }
            else if(mouseX > 6 - 1 && mouseX < 6 + 3 && mouseY > 17 - 1 && mouseY < 17 + 5)
            {
                Input(2);
            }
            else if(mouseX > 11 - 1 && mouseX < 11 + 3 && mouseY > 17 - 1 && mouseY < 17 + 5)
            {
                Input(3);
            }
            else if(mouseX > 1 - 1 && mouseX < 1 + 3 && mouseY > 11 - 1 && mouseY < 11 + 5)
            {
                Input(4);
            }
            else if(mouseX > 6 - 1 && mouseX < 6 + 3 && mouseY > 11 - 1 && mouseY < 11 + 5)
            {
                Input(5);
            }
            else if(mouseX > 11 - 1 && mouseX < 11 + 3 && mouseY > 11 - 1 && mouseY < 11 + 5)
            {
                Input(6);
            }
            else if(mouseX > 1 - 1 && mouseX < 1 + 3 && mouseY > 5 - 1 && mouseY < 5 + 5)
            {
                Input(7);
            }
            else if(mouseX > 6 - 1 && mouseX < 6 + 3 && mouseY > 5 - 1 && mouseY < 5 + 5)
            {
                Input(8);
            }
            else if(mouseX > 11 - 1 && mouseX < 11 + 3 && mouseY > 5 - 1 && mouseY < 5 + 5)
            {
                Input(9);
            }
            //decimal point
            else if(mouseX > 11 - 1 && mouseX < 11 + 3 && mouseY > 23 - 1 && mouseY < 23 + 5)
            {
                if(decState == 0)
                {
                    decState = 1;
                }
            }
            // add
            else if(mouseX > 15 - 1 && mouseX < 15 + 3 && mouseY > 23 - 1 && mouseY < 23 + 5)
            {
                mode = 1;
                previousValue = currentValue;
                currentValue = 0;
            }
            //substract
            else if(mouseX > 15 - 1 && mouseX < 15 + 3 && mouseY > 17 - 1 && mouseY < 5 + 17)
            {
                mode = 2;
                previousValue = currentValue;
                currentValue = 0;
            }
            //multiply
            else if(mouseX > 15 - 1 && mouseX < 15 + 3 && mouseY > 11 - 1 && mouseY < 11 + 5)
            {
                mode = 3;
                previousValue = currentValue;
                currentValue = 0;
            }
            //divide
            else if(mouseX > 15 - 1 && mouseX < 15 + 3 && mouseY > 5 - 1 && mouseY < 5 + 5)
            {
                mode = 4;
                previousValue = currentValue;
                currentValue = 0;
            }
            else if(mouseX > 21 - 1 && mouseX < 21 + 3 && mouseY > 17 - 1 && mouseY < 23 + 5)
            {
                Calculate();
            }
            else if(mouseX > 1 - 1 && mouseX < 1 + 3 && mouseY > 23 - 1 && mouseY < 23 + 5)
            {
                Reset();
            }
        }
	}
    else
    {
        lButtonState = 0;
    }
}
void Draw()
{
    int i, j;
    char value[100];
    sprintf(value, "%lf", currentValue);
    i = 0;
    while(value[i] != 0)
    {
        i++;
    }
    int digits = i;
    CleanCanvas(01);
    //draw display background
    for(i = 0; i < 23; ++i)
    {
        DrawPixel(00, i + 1, 1);
        DrawPixel(00, i + 1, 2);
        DrawPixel(00, i + 1, 3);
    }
    //draw numbers to display
    DrawChar(value, 99, 24 - digits, 2);
    //draw textures to canvas
    DrawTexture(zero, 6, 23);
    DrawTexture(one, 1, 17);
    DrawTexture(two, 6, 17);
    DrawTexture(three, 11, 17);
    DrawTexture(four, 1, 11);
    DrawTexture(five, 6, 11);
    DrawTexture(six, 11, 11);
    DrawTexture(seven, 1, 5);
    DrawTexture(eight, 6, 5);
    DrawTexture(nine, 11, 5);
    DrawTexture(dec, 11, 23);
    DrawTexture(add, 15, 23);
    DrawTexture(sub, 15, 17);
    DrawTexture(multi, 15, 11);
    DrawTexture(divi, 15, 5);
    DrawTexture(enter, 21, 17);
    DrawTexture(clear, 1, 23);
    SetCursorPosition(0, 0);
    Display();
}
int main()
{
    //initialize canvas and screen
    Startup(25 * 2, 29, "Calculator");
    InitCanvas(25, 29, 01);
    //load textures
    zero = LoadTexture("assets/zero");
    one = LoadTexture("assets/one");
    two = LoadTexture("assets/two");
    three = LoadTexture("assets/three");
    four = LoadTexture("assets/four");
    five = LoadTexture("assets/five");
    six = LoadTexture("assets/six");
    seven = LoadTexture("assets/seven");
    eight = LoadTexture("assets/eight");
    nine = LoadTexture("assets/nine");
    dec = LoadTexture("assets/dec");
    add = LoadTexture("assets/add");
    sub = LoadTexture("assets/sub");
    multi = LoadTexture("assets/multi");
    divi = LoadTexture("assets/div");
    enter = LoadTexture("assets/enter");
    clear = LoadTexture("assets/clear");
    beep = LoadAudio("assets/beep.mp3");
    currentValue = 0;
    //main loop
    while(1)
    {
        Control();
        Draw();
    }
}
```
</details>
