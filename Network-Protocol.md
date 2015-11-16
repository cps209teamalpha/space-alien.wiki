This is the format of messages sent through the network protocol:

The following messages can be sent both ways across the network:

* Player movement:

    * Player accelerate:

        * A string containing the string "ACC" followed by a colon (":") and the name of the player

        * Ex: "ACC:networkPlayer" // accelerates the network player

    * Player decelerate:

        * A string containing the string "DEC" followed by a colon (":") and the name of the player

        * Ex: "DEC:networkPlayer" // decelerates the network player

    * Player rotate:

        * A string containing the string "RTL" (rotate left) or "RTR" (rotate right) followed by a colon (":") and the name of the player

        * Ex: "RTR:networkPlayer" // rotates the network player clockwise

        * Ex: "RTL:networkPlayer" // rotates the network player counter-clockwise

    * Player shoot:

        * A string containing the string "SHT" followed by a colon (":") and the name of the player

        * Ex: "SHT:networkPlayer" // fires a shot from networkPlayer's ship

* Forced synch:

    * When a client first connects, the server repopulates its playing field with the server's version. The messages are sent in the exact format they are saved to the save file.

        * "SYNCH\n" // Signals the client to begin synching

        * "SYNCHEND\n" // Signals the client to finish the synch

    * Any commands in between SYNCH and SYNCHEND will be interpreted as game data and must follow this format:

        * One letter - 'P' for player, 'A' for alien, 'S' for shot, 'E' for enemy (asteroid)

        * Pertinent information in a comma-separated list

            * Ex: "P380,190,90,0,0,serverPlayer,:/images/spaceship.png\n" // Sends information for a player object at (380,190), facing 90 degrees, travelling 0 upt (units per tick) at an angle of 0, named "serverPlayer" (the name of the player on the server program) with the image "spaceship.png" (the basic red ship).

            * Ex: "A200,0,1,0,10\n" // Sends information for an alien object at (200,0) with an id of 1 rotated 0 degrees with a shot timer of 10.

***

[Home](https://github.com/cps209teamalpha/space-alien/wiki)