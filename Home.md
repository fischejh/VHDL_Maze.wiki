Welcome to the VHDL_Maze wiki!

Welcome to our 287 VHDL Design Project. The concept for our project is to create a maze game on an FPGA using VHDL. We came up with this concept by merging several different ideas that we had until we came up with one that was in scope with our knowledge and ability with VHDL.

Our maze requires you to navigate a maze but it is not as simple as just finding the exit. The exit is blocked by a gate that is only unlocked by retrieving a key that is located at a different location in the maze. The game consists of two levels that get progressively harder to solve.

Design

The design of our project is built in three main components, we have a VGA block that initiates and runs the VGA component of the FPGA and we have a image generator block that allows us to draw to the screen through the FPGA and there is also our entity block which is where we wrote all of our code for the program. The entity block consists of all the inputs and outputs of the system necessary for our project to work. The entity block originally came with the VGA files but we had to change it to accommodate the extra inputs and outputs necessary for our code to work. This entity block is where we tie in the keyboard to the main program.

Our final block diagram looks as follows: