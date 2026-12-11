
# System Design

## System Overview

The proposed system is a soccer penalty shootout game implemented using Verilog language and DE1-SoC FPGA board. The game consists of two players who use switches to control the direction of the soccer ball and pushbuttons to start the game and shoot. In addition, the game is shown on a VGA monitor where one can see the soccer field, ball, goalkeeper and the scoreboard.
The project was divided into several Verilog modules each responsible for performing certain tasks in the game. All these modules were interconnected via the main file called `penalty_top.v`.

## Hardware Architecture

DE1-SoC FPGA board and VGA monitor were used for our project implementation. In addition, the FPGA runs Verilog code based on 50 MHz clock of the board.
There are three main controls in the game:
- **KEY[0]:** resets the game;
- **KEY[3]:** starts the game;
- **KEY[1]:** when pressed builds up the shot power, while releasing shoots;
- **SW[1:0]:** determines the direction of the shot.
The VGA monitor displays the game including the ball, goalkeeper, soccer field and scores for two teams.

## Finite State Machine (FSM)

The game progresses through a FSM, which is what the code in the game_fsm.v file is. There were six states, READY, AIMING, SHOOTING, RESULT, NEXT_ROUND, and GAME_OVER. It remains in the READY state until KEY[3] is pressed, triggering the game to start and moving onto the next state, AIMING. The AIMING state is when the player can flip the switches to change the direction of the ball, and then once you shoot the ball (by pressing KEY[1] it moves onto the SHOOTING state. This state waits for the results as you shoot the ball, then moves onto the RESULT state to determine those results. Then, it goes to NEXT_ROUND. This state moves onto the next team's turn or it ends the game, the GAME_OVER state, if every round has been played. There is also code here that changes the difficulty based on which round you're in for each team, the first two being easy, the next two are medium, and the final round is hard.

### Communication between Modules

All the major modules are linked together using `penalty_top.v`.

`shoot_control.v` reads the button and switch inputs from the player. Information about the shot direction, shot power, and the signal that indicates shooting time is sent to all other modules.

Module `ball_movement.v` uses this information for the motion of the soccer ball. The goalkeeper movement and dives are controlled by modules Goalkeeper.

Module `Collision_detection.v` determines the result of the shot and informs other modules whether there was a goal, save or miss.

Module `Scorer_counter.v` uses the result to update the scores and number of attempts made by each team.

Lastly, the VGA modules receive information about the position of the ball, goalkeeper, and scores to display the game on the monitor.

### Block Diagram of the System

The following diagram represents our game structure.

PLAYER INPUTS (KEY AND SW)
↓
`penalty_top.v`
↓
`shoot_control.v` and `Game_fsm.v`
↓
`ball_movement.v` and Goalkeeper Modules
↓
`Collision_detection.v`
↓
`Scorer_counter.v`
↓
VGA DISPLAY MODULES
↓
VGA MONITOR

The main file links together all the components allowing communication between them during the gameplay.