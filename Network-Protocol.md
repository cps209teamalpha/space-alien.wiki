This is the format of messages sent through the network protocol:

(I have no idea yet how the network protocol works, so this may be woefully inefficient/inadequate)

The following messages can be sent both ways across the network:

* Player accelerate:

    * A string containing the string "acc" followed by two numbers separated by a colon. The first number is the id of the accelerating player and the second is the amount by which it accelerates.

    * Ex: "acc1:3" // accelerates player 1 by 3

* Player rotate:

    * A string containing the string "rot" followed by two numbers separated by a colon. The first number is the id of the rotating player and the second is the angle it points to after the rotation.

    * Ex: "rot3:270" // rotates player 3 to point at 270 degrees