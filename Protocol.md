# Webnoth protocol

The server and client communicate using socket.io, but these messages could be implementated in an alernate communication mechanism.

## Client requests

* `join game` - sent to indicate that a client is watching a particular game and should receive updates

        socket.emit("join game", 5);

* `alldata` - sent when the client wants the entire game state; gets an `initdata` message in response

        socket.emit("alldata", { gameId: 5 });

* `move` - sent to move a unit along a path; gets a `moved` message in response

        socket.emit("move", {
            gameId: 5,
            path: [
                { x: 3, y: 0 },  // the first coord is the position of the unit
                { x: 4, y: 0 },
                { x: 5, y: 1 }   // the final coord is an empty space or an enemy to be attacked
            ],
            attackIndex: 1 ,     // if the move is an attack, zero-indexed reference of which
                                 // attack should be used by the mover/attacker
        });

* `create` - sent to create a unit; gets a `created` message in response

        socket.emit("create", {
            gameId: 5,
            x: 5,
            y: 7,
            type: "orcish_archer"  // unit type name
        });

* ``



        socket.emit("move", {
            gameId: 5,
            path: [
                { x: 3, y: 0 },  // the first coord is the original position of the unit
                { x: 4, y: 0 }   // if an attack, the position of the enemy unit is not included
            ],
            revealedUnits: [],    // TODO: ambush units revealed by the move
            moveCost: 4,          // move-point cost of the move
            attack: true,         // boolean indicating attack
            combat: {
                offenseIndex: 1,  // index of the attack used by offense (from the list of the unit's attacks)
                defenseIndex: 1,  // index of the attack used by defense
                offender: { x: 4, y: 0 },
                defender: { x: 5, y: 1 },
                record: [         // record of combat rounds
                    { event: "miss",
                      offense: true },  // attack committed by offense unit?

                    { event: "hit",
                      offense: false,
                      damage: 5 },
                ]
            }
        });


        socket.emit("created", {
            gameId: 5,
            x: 5,
            y: 7,
            type: "orcish_archer", // unit type name
            hp: 14,                // unit properties...
            xp: 0,
            moveLeft: 5,
            ...
        });