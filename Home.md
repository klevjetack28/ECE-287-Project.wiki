# FPGA Left Right 2D Shooter
By Lukas Tackett

## Low-Level Description
The main goal in my project was to make a simple 2-dimensional game in Verilog on an FPGA (Field Programmable Gate Array) board. The game I have made includes multiple objects the user will need to dodge, and a gun capable of colliding with the objects allowing the user to stay safe. The controls for my game are on the board itself but only requires three out of the four buttons and one switch. In the future I am thinking about adding a way to make it keyboard compatible.

My design is written all in Verilog HDL code and is primarily composed of a Final State Machine (FSM). A FSM is used to code sequentially in a combinational language such as Verilog HDL. I was able to use one really big FSM that tracks all object movement, collisions, borders, and things like a timer and score counter. In the future I plan on optimizing my code and making it smaller and more readable.

## My Game
My game is a 2-dimensional, right to left shooter that is programmed using Verilog HDL on the DE2-115 FPGA board. In the future I plan to update the graphics and make it more presentable. This is the very basics and fundamentals of what I would like my finished product to look like. There are some features that are a great start to that which is a score counter and a timer. Both of these are great aids in helping increase replayability. Each round you play you’re looking to get a higher and higher score or survive longer and longer.

## Problems and Solutions
One of the first main problems was figuring out how the VGA (Visual Graphics Array) module works for my game. This was one of the most crucial steps for my project to work because this was the main start to progressing in my project. With enough time and help from others I was able to figure out how the VGA module worked and got it up and running.

The second major barrier that I ran into was being able to get my objects moving. I was able to get rectangles outputted on the screen but I wasn’t able to get them to move yet. This took a lot of time to figure out and a good bit of it was looking up how other people created movement in a VGA. After I looked up some stuff and watched a few videos I had a better understanding of how movement is portrayed in a VGA. I was able to set up a few variables for each of my moving objects. They would each have an initial position plus some velocity. The next crucial state for my movement is the buffer state. This prepares the next place that my object is gonna be at.

The final Issue that I was going to address is collision. Collision was the easiest of all three of the major problems to solve. The way you cold the collision is to check if certain objects are inside of other objects. In my FSM I have a state called COLLISION_COND that goes through and checks if any opposing pixels overlap with each other. It is a really big if statement that checks if the boundaries of one object are inside the boundaries of another object. In the future I plan on simplifying the code to make it more readable and also faster.

## Background
Some things to take note of before you run the program is that it is not perfected. There are a good few errors and it is not as random as it could be. The timer is not incredibly accurate and the score counter can not go past 99 before it starts showing letters. These are things I plan on fixing in the future.

## Useful Controls
SW[0] - This is the restart control. When running the program you want this to always be on high unless you want to reset the program. Then, switch in off and back on again to restart the program.

KEY[0] - This is the start control. This is what you will press to start the game. When the program is launched you will be brought with a white screen. Press start and the game will start. Every time you die you will be brought back to the same white screen, and each time you will need to press start.

KEY[2] - This is the control to move right in the game. Hold it down to move right and to stop moving right stop pressing the button.

KEY[3] - This is the control to move left in the game. Hold it down to move left and to stop moving left stop pressing the button.

## Project Files
vga_adapter - This is a file inside of my project file that contains all of the information on the VGA. This is what I instantiated into my top level module that takes in my x and y coordinates and outputs them onto the screen.

projectVGA.v - This is my top level module that has almost my entire code inside. This contains my FSM that runs my program and has everything from a background to movement and collision.

lfsr.v - This is to generate a random number for my first object.

lfsr2.v - This is to generate a random number for my second object.

lfsr3.v - This is to generate a random number for my third object.

seven_segment.v - This is the file that displays the seven segment numbers for score and time.

three_decimal_vals - This file turns the time number into a number that the seven_segment.v file is able to read and output.

three_decimal_vals_score - This file takes in the score input and turns it into something that the seven_segment.v file is able to output.

## Video and Images
Diagram of controls on FPGA board -

<img width="410" alt="Labels" src="https://user-images.githubusercontent.com/112716986/206822990-d8c25c7d-b6ca-486b-aa85-6c509adaead8.png">

Video Demonstration - https://youtube.com/shorts/lGzgTI5ny3w?feature=share

## Sources
VGA module - Chris Lallo was the one who sourced and found the VGA module for me to use.

Image Flickering - Jacob gardener gave me the code he used to stop my objects from flickering.

https://youtu.be/PDgg1SN8g6s - This video helped me understand how to code movement for my game.









