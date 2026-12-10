# Verilog Modules

## How We Organized Our Code

Our code is divided into separate Verilog modules instead of using a single file. That allowed us to better control and edit particular parts of our project and resolve issues that might appear.

## Main Game Modules

### 1. [penalty_top.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/penalty_top.v)
This is the main module that links FPGA buttons/switches and the game logic/movement/scoring/VGA display.

### 2. [Game_fsm.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/Game_fsm.v)
This is the module that controls game states (start of the game, shooting and result).

### 3. [shoot_control.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/shoot_control.v)
This is the module that controls the shooting itself. The player chooses the direction and presses the button long enough to accumulate power and then releases it to make a shot.

### 4. [ball_movement.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/ball_movement.v)
This is the module that moves the ball towards the goal depending on the chosen direction and power.

### 5. [goalkeeper_movement.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/goalkeeper_movement.v)
This is the module that connects different modules of the goalkeeper's movement.

### 6. [goalkeeper_auto_x.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/goalkeeper_auto_x.v)
This is the module that allows the goalkeeper to move automatically from left to right.

### 8. [Collision_detection.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/Collision_detection.v)
This determines whether the shot is a goal, save or miss based on positions of the ball and the goalkeeper.

### 9. [Scorer_counter.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/Scorer_counter.v)
This keeps track of the scores and penalty attempts for Blue and Red teams.

## VGA Display Modules

### 10. [vga_frame_driver.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/vga_frame_driver.v)
This is responsible for generating game graphics such as the penalty area, goal, player, goalkeeper, ball, and scoreboard.

### 11. [vga_driver_to_frame_buf.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/vga_driver_to_frame_buf.v)
This connects the graphics and framebuffer to VGA output.

### 12. [vga_driver.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/vga_driver.v)
This generates timing signals for VGA monitor.

### 13. [vga_frame.v](https://github.com/catfry29/Penalty-Shootout-Game/blob/main/vga_frame.v)
This is responsible for managing the frame buffer memory for the VGA display.

## Putting It All Together

Upon selecting a shot by the player, the shooting module gets the input, followed by the game state machine controlling what follows. The ball and goalkeeper modules control the movements, while the collision detection determines the outcome. The scoring module scores the points, and the VGA modules take care of the screen on the monitor.

We needed to make sure that we always checked the connection between modules since fixing something would have repercussions on something else.

## VGA Starter Code

We used the `VGA_ON_DE1_SOC_2024` demo from the ECE 287 class as our starting point for the VGA display module.