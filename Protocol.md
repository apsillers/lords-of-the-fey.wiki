# Webnoth protocol

The server and client communicate using socket.io, but these messages could be implementated in an alernate communication mechanism. Message types below are identified by name, followed by a description of when they are sent, followed by example code to demonstrate the message structure.

## Client requests

* `join game` - sent to indicate that a client is watching a particular game and should receive updates

        socket.emit("join game", 5);

* `alldata` - sent when the client wants the entire game state; gets an `initdata` message in response

        socket.emit("alldata", { gameId: 5 });

* `move` - sent to move a unit along a path; gets a `moved` message broadcast in response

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

* `create` - sent to create a unit; gets a `created` message broadcast in response

        socket.emit("create", {
            gameId: 5,
            x: 5,
            y: 7,
            type: "orcish_archer"  // unit type name
        });

* `endTurn` - ends the player's turn; answered with a `newTurn` broadcast message and a `playerUpdate` to the new active player

        socket.emit("endTurn", { gameId: 5 });

* 

## Server updates

* `moved` - sent to all players in response to a `move` request; if the request is rejected (e.g., insufficient move points, path blocked by enemy), the update is sent back with an empty object

        socket.emit("moved", {
            gameId: 5,
            path: [
                { x: 3, y: 0 },   // the first coord is the original position of the unit
                { x: 4, y: 0 }    // if an attack, the position of the enemy unit is not included
            ],
            revealedUnits: [],    // TODO: ambushing units revealed by the move
            moveCost: 4,          // move-point cost of the move
            attack: true,         // boolean indicating attack
            capture: true,        // boolean indicating village capture
            combat: {             // `combat` property present if the move is an attack
                offenseIndex: 1,  // index of the attack used by offense
                                  // (from the list of the unit's attacks)
                defenseIndex: 1,  // index of the attack used by defense
                offender: { x: 4, y: 0 },  // offender location
                defender: { x: 5, y: 1 },  // defender location
                record: [         // record of combat rounds
                    {
                      event: "miss",  // either "hit" or "miss"
                      offense: true   // true if attack committed by offender
                    },  
                    {
                      event: "hit",
                      offense: false,
                      damage: 5      // "hit" events must include damage
                    },
                    {
                      event: "hit",
                      offense: false,
                      damage: 7,
                      kill: true      // true if this blow kills the unit
                    }
                ]
            }
        });

* `created` - sent to all players in response to a `create` request; if the request is rejected (e.g., insufficient gold, tile not in a commander-occupied castle), the message is sent back with an empty object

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

* `newTurn` - sent to all players in response to an `endTurn` request

        socket.emit("newTurn", {
            activeTeam: 1,
            updates: [
                {
                  x: 2,
                  y: 7,
                  hp: 15   // properties to update on the unit at (x,y)
                }
            ] 
        });

* `playerUpdate` - used to update information about a player privately to a player (currently, just gold held by player)

        socket.emit("playerUpdate", {
            gold: 45
        });