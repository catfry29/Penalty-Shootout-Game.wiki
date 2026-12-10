# Challenges and Improvements

## Challenges We Faced

One of the main challenges we have faced throughout the project was combining the parts of the game. For example, we had separate Verilog modules for shooting controls, ball movement, goalkeeper, scoring system, and VGA display, and they all had to be correctly connected.

We also kept finding bugs after implementing a feature in one of the modules, which required additional changes in other parts of the code.

## Quartus Compilation Time

Another problem we encountered was the compilation time of the Quartus software. Any time we implemented new changes, we had to recompile the project and upload the changes to the FPGA board to test them.

Sometimes we found ourselves wasting time by compiling the project and testing the result that did not work correctly, and we had to implement changes once again.

It was rather frustrating to realize that sometimes small changes might take too long to compile and test, which showed that FPGA development requires a lot of patience, and debugging is more than just writing code.

## Ball Movement and Shooting Direction

Also, there were some issues with ball movement and shooting direction. For example, at a certain moment, the ball was not moving in the required direction. It forced us to analyze the shooting process and ball movement controls in order to find out why it happens.

We did all the necessary modifications and checked whether the ball moves towards the goal. This part of the program needed multiple testing.

## VGA Graphics and Animation

Making the graphics look properly on the VGA monitor was quite challenging. We needed the penalty area, goalkeeper, player, ball, goalposts, and scoreboard to be shown in the game.

Some objects were located inaccurately at first, so we had to correct their coordinates and check the display of the graphic elements.

The improvement of the ball movement and goalkeeper animation during the shooting process was done as well.

## Collaboration and Testing

The project development was done in our school laboratory due to the need to work on the DE1-SoC FPGA board.

We had our folder to share so we could access and make the changes to our files to continue working even if we did not go to the lab at the same time.

Also, at this stage, it was important for us to use the latest version of the code to ensure the changes will be seen, and we won't be working on different versions of the code.

## Future Improvements

With more time, we could work on making the ball movement and goalkeeper animations look nicer and smoother.

Also, we would have liked to make the switch changes of ball shot heights affect the ball movement path as right now, even though the code includes them, they do not have any effect.

We would have worked on improving the consistency of the game on the FPGA, as some players have complained about timing issues.

Another thing that we would like to implement is adding clearer instructions on how to play the game on the screen so that a person who is playing for the first time knows what buttons to press and which switches to turn on.

In a few of the files of code, you may also see that there was code to determine and account for if the player shot the ball and missed. However, if you take a look at the video demonstration, you'll see that it is impossible to miss. You pick the direction and shoot the ball, and you either score a point or the goalkeeper saves it. We didn't quite have time to change or remove this code as we started working somewhat later in the semester. It may have been interesting to change the game's aiming mechanics in a way that you had to be sure you were actually aiming in the direction of the net. This would definitely add a bit more of a challenge to the game, however we still think our game has a challenge to it with the increasing difficulties and still having to time your shot based on the goalkeeper's movement.

## What We Learned

Through this project, we have been able to learn about the collaboration between Verilog modules, state machine, counter, and graphic design in order to develop a game.

We also came to know that successful compilation does not always imply that everything will be fine on the FPGA. The testing of our game on the FPGA proved to be necessary as it allowed us to find out errors that were not noticeable through our code alone.

Despite all the time we spent on compiling, debugging and making changes wherever necessary, this project turned out to be an educational one for us as seeing our game appearing on the VGA screen made it worthwhile.

Overall, we have learnt a lot from this project.