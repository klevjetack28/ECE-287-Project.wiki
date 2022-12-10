# FPGA Left Right 2D Shooter
By Lukas Tackett

## Low-Level Description
The main goal in my project was to make a simple 2-dimensional game in Verilog on an FPGA (Field Programmable Gate Array) board. The game I have made includes multiple objects the user will need to dodge, and a gun capable of colliding with the objects allowing the user to stay safe. The controls for my game are on the board itself but only requires three out of the four buttons and one switch. In the future I am thinking about adding a way to make it keyboard compatible.

My design is written all in Verilog HDL code and is primarily composed of a Final State Machine (FSM). A FSM is used to code sequentially in a combinational language such as Verilog HDL. I was able to use one really big FSM that tracks all object movement, collisions, borders, and things like a timer and score counter. In the future I plan on optimizing my code and making it smaller and more readable.

