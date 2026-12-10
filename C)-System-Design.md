
# System Design

**Status: Work in Progress**

## System Overview

## Hardware Architecture

## Finite State Machine (FSM)

### game_fsm.v
The game progresses through a FSM, which is what the code in this file is. There were six states, READY, AIMING, SHOOTING, RESULT, NEXT_ROUND, and GAME_OVER. It remains in the READY state until KEY[3] is pressed, triggering the game to start and moving onto the next state, AIMING. The AIMING state is when the player can flip the switches to change the direction of the ball, and then once you shoot the ball (by pressing KEY[1] it moves onto the SHOOTING state. This state waits for the results as you shoot the ball, then moves onto the RESULT state to determine those results. Then, it goes to NEXT_ROUND. This state moves onto the next team's turn or it ends the game, the GAME_OVER state, if every round has been played. There is also code here that changes the difficulty based on which round you're in for each team, the first two being easy, the next two are medium, and the final round is hard.

## How the Modules Communicate

## System Block Diagram

## Work Still Needed

- [ ] Explain the overall system design
- [ ] Add the system block diagram
- [ ] Explain the game state machine
- [ ] Describe how the modules connect
  