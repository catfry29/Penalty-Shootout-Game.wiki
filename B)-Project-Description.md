# Project Description

## Background

For our final project, we decided to develop a soccer penalty shootout game because it seemed like an interesting and cool idea. We came up with several project ideas, but after discussion, we decided to stick to soccer. Unlike previous tasks, we wanted to apply all the knowledge acquired during the course not only to work with an FPGA board and its lights, but also to create an interactive game.

The idea behind our project is quite simple: the user chooses the shooting direction, presses a button, and watches the ball move toward the goal. To make our game look more realistic, we included a goalkeeper, a player, part of the soccer field, and the scoreboard.
## Project Objectives

First, we aimed to implement the basic gameplay, where the user can select the shot direction and force. Second, our goal is for the game to detect whether the shot is successful, saved, or misses the target. Additionally, we needed to keep track of goals and update the scoreboard accordingly.

Another important goal of our project is to keep the Verilog code organized. To make debugging and modification easier, we decided not to put all our code into one file; instead, we divided it into several modules.

## Game Features

During development, we created a game whose field includes a penalty area with different green tones, a goal with all its details, a goalkeeper, and the player. We also added a stadium background to avoid an entirely plain screen.

We made the game include two teams (Blue and Red) playing in turns, with each team having five penalties and keeping their scores on the scoreboard.
## Why This Project Was Challenging

We observed that even though the program compiled well, it did not mean the game worked properly.

We invested a lot of time examining the modules, debugging the signals, correcting the graphics, and testing the ball's movement. Sometimes we would fix one issue and find that another aspect didn't work as expected, requiring more adjustments.

It sometimes became quite frustrating to compile and test the same thing several times over. However, seeing our game on the VGA screen made all the effort worthwhile.
