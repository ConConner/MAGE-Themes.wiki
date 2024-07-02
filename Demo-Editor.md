The demo editor lets you edit the demos that play after waiting on the title screen. Demos are comprised of two types of data: controller inputs and RAM values.

The table on the left side of the demo editor shows the buttons pressed for each frame of the demo. To modify existing inputs, you can select any number of inputs and type the appropriate characters in the text box. The characters for each input are shown in the table below. Invalid characters are ignored. You can insert or delete any number of inputs using the right-click menu, or by using the appropriate shortcut key. Similarly, you can cut, copy, and paste inputs.

The controller inputs are stored in the ROM as two separate lists: one contains all the unique controller inputs and the other contains the duration for each of those inputs. This is much more space efficient than storing the inputs directly, since most of them are held for multiple frames. Both games have a self-imposed limit of no more than 253 unique inputs, but this should be more than enough for making demos.

Input | Character
--- | ---
A | A
B | B
Select | s
Start | S
Right | >
Left | <
Up | ^
Down | v
R | R
L | L

The right side of the demo editor shows the RAM values for the demo. These values are used to initialize specific RAM values when the demo starts. The most important ones determine where Samus starts and what equipment she has. To determine the room Samus starts in, change "Current door" to one of the doors in the room you want.

