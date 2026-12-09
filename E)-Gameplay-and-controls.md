
# Gameplay and Controls

## How Our Game Works

In our game, there is a soccer penalty shootout of the Blue and Red teams, each of which has five penalties. The goal is to get more penalties than your opponent.

At the beginning of the game, the user works with the buttons and switches of the DE1-SoC FPGA board. Then the player chooses a direction and holds the shooting button to accumulate power.

Then, when releasing the button, the ball rolls towards the goal. The goalkeeper moves in the game, and depending on his position, the result will be either a goal, save, or miss.

Then the game proceeds to the next attempt and switch of the teams. The game ends after ten attempts.

### FPGA Controls

Buttons and switches on the DE1-SoC board were used as controls for our game. We aimed at having the controls simple enough to enable playing without learning too many commands.

| FPGA Control | Function |
|---|---|
| KEY[0] | Resets the game |
| KEY[3] | Starts the game |
| KEY[1] | Holds to charge the power, releases to perform the shot |
| SW[1:0] = 00 | Left selection |
| SW[1:0] = 01 | Center selection
| SW[1:0] = 10 | Right selection |
| SW[1:0] = 11 | Defaults to center |
| SW[3:2] | Height selection input, not implemeneted yet to change the ball trajectory|
| VGA Monitor | Display the game |
| LEDR | Display game/debugging information |

### Penalty Kick

For shooting, the player should select the desired direction by means of switches. Next, the player should hold down the key[1] button to charge the power.

The time the button is held determines the level of charging, which cannot exceed the limit specified in the code.

Once the player releases the button, the ball starts moving towards the goal. The level of charging determines the speed, and the selection of direction affects the trajectory (left, center or right).

## Goalkeeper and Shot Result

A goalkeeper was included to make the shootout more interesting. The goalkeeper slides from one side to another with a diving animation when the player shoots.

The collision detection process uses the position of the ball and the goalkeeper to know the outcome of the shooting.

Depending on the position, there will be a goal, a save, or a miss.

## Score System and Rules

We have introduced a scoreboard showing two teams – Blue and Red teams with five penalty boxes for each team.

The two teams take turns for shooting. The scoring system keeps score based on the outcomes so that the scoreboard can indicate the outcome of the shots attempted.

Once both teams shoot five times, the game gets to the game-over stage.

## Game Display

Our game only shows the penalty area of a soccer field but not the whole field.

We have introduced various shades of green for the grass, goalposts with net, a player, a goalkeeper, and a stadium background.

This is because we want our screen to show the penalty shootout and not only a ball running across the screen with no background.

## Gameplay Demonstration

This gameplay demo includes how you start the game, select your shot angle, increase the energy, and view the output on the VGA display screen.

The gameplay demonstration video will be attached to the Pictures and Video page.