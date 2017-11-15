11/15/2017

Sophia and I revisited the high-five code I had written early on to review it and see if we could look over it and make it testable. I translated what I had written into a function called highFive. 
The function highFive relies on two while loops for the two stages of the high five - before the person's hand touches that of the robot, and after the hand touches it, with the state of a boolean called highFiveComplete differentiating between the two stages. 

In each looped stage, the arm of the servo moves towards a specified position until the conditions of the while loop change. The human hand touching the robot's causes the first change and exit of while loop, and the arm reaching the final position ends the second loop.

There is currently a limitation to the final position - it must be above the position the high five occurred at as this final position currently provides the position to where the hand will go back up as a sort of recoil from high-fiveing the human hand. There possibly needs to be a third loop and another variable if the hand needs to end in a different position rather than up high at the end of the function. 

-Sabrina 