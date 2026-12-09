# Verilog Modules

## How We Organized Our Code

Instead of having all the code in one file, we broke down our soccer penalty shootout game code into several Verilog modules. We thought that doing so would make the project more understandable and help us with troubleshooting.

Modules are responsible for various aspects of the game, such as shooting controls, ball movement, goalkeeper, scoring, and graphics. All these modules were connected together to build executable code for our project, which runs on the DE1-SoC FPGA board.

## Main Game Modules

### 1. penalty_top.v — Top-Level Module

Main module, which connects the inputs coming from the buttons and switches on the FPGA to the rest of the code: game logic, movement, scoring and graphics.

### 2. Game_fsm.v — Game State Machine

We used this module to control the flow of the game. This module monitors whether the game is idle, the shooter can set the aim, the ball is being moved and when the result should be saved.

Also, this module manages the transitions between rounds and ends the game when both sides have finished their five attempts.

### 3. shoot_control.v — Shooting Controls

This module controls the player's shooting input.

The switch allows the player to set a direction, and pressing the shooting button raises the power.

The release of the shooting button triggers the shooting procedure.

### 4. ball_movement.v — Ball Movement

This module controls the ball's movement when it goes toward the goal.

Depending on the direction, the ball moves to the left, center or right.

The speed of movement depends on the power level.

We implemented the height input as well, though this parameter doesn't affect the ball trajectory in the current version.

### 5. goalkeeper_movement.v — Goalkeeper Movement

This module implements the integration of the goalkeeper's movement and diving procedures.

We used this module to implement the goalkeeper's controls.

### 6. [goalkeeper_auto_x.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/goalkeeper_auto_x.v) — Automatic Goalkeeper Movement

This module controls the goalkeeper's automatic left-and-right movement.

It helps the goalkeeper to move instead of remaining immovable throughout the gameplay.

### 7. [keeper_dive_v10b.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/keeper_dive_v10b.v) — Goalkeeper Diving

This module controlled the goalkeeper's dive during a shot.

It works in tandem with the other goalkeeper movement logic.

### 8. Collision_detection.v – Shot Result

This module defines what happens if the ball enters the goal area.

This depends on the positions of the ball and the goalkeeper.

### 9. Scorer_counter.v – Scoring System

We used this module to keep the scores of penalty attempts and goals of the Blue and Red teams.

Each team is given five attempts.

## VGA Display Modules

In addition to these main Verilog modules, we had to use four more files to display the soccer game via VGA display. It is essential since we wanted to display the soccer game on the monitor, not just on LEDs of the FPGA board.

### 10. [vga_frame_driver.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/vga_frame_driver.v) – Game Graphics

This module defines the graphics of the game. The graphic includes the penalty area, goal posts, net, goalkeeper, player, ball, scoreboard, and background.

We worked a lot on optimizing the graphics and positioning since we wanted all to be positioned right on the monitor.

### 11. [vga_driver_to_frame_buf.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/vga_driver_to_frame_buf.v) – VGA and Framebuffer Connecter

This module connects the graphics system with the VGA output of the FPGA.

### 12. [vga_driver.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/vga_driver.v) — VGA Timing

This module implements the timing for displaying the image on the VGA.

VGA example code was utilized as a basis for this module.

### 13. [vga_frame.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/vga_frame.v) — Framebuffer Memory

This module implements the memory needed for the framebuffer.

This memory is used in conjunction with the other VGA modules to store and display pixel data.

## Module Interactions

All the above modules need to interact in order for the game to be played.

Once the user chooses their shot, the shooting control module deals with the input. The game state machine manages the next game flow, and the ball and goalkeeper modules deal with movement.

Once the shot is taken, the collision detection module detects the outcome, and the scoring module increases the points of the winning team.

Finally, VGA modules display the field, players, ball, and the scoreboard.

One of the lessons that we learned during the development of the game was that sometimes even the module which seems to be correct on its own turns out to be problematic once connected with others. One had to check all the signals between the files and do some additional testing to understand where the issue is.

## VGA Starter Code

Also, we made use of the `VGA_ON_DE1_SOC_2024` example design in our ECE 287 class for a VGA screen.

The example enabled us to get an understanding of how VGA timings and the framebuffer work, and we modified the design and implemented our own graphics and gameplay in it.

The original VGA example design is also cited in our References section.

## Project Source Code

The project source code can be found in our GitHub repository:

[Soccer Penalty Shootout Game — GitHub](https://github.com/catfry29/Penalty-Shootout-Game)
