We want to make sure our games are auditable and fair if significant prize money ever exchanges hands. A simple sketch of a protocol (thanks to Nigel Richards for some of these ideas!!)

- Upon game start, a random seed is generated for each player, and kept secret from anyone but that player. Perhaps the backend can send it to the frontend for each player.

Example (real seeds would be much larger)

P1: random seed is abcdef
P2: random seed is 987654

- Backend combines seeds - abcdef987654 and seeds the bag with this new seed. The bag is then randomized with this seed and all future bag draws use this PRNG.

- At the end of the game, both players and all observers are sent both seeds. Anyone can now take the seed values, combine them, and verify that the tile drawing was as expected for this game. Implementation wise we'd need some simple thing that prints out the bag order. When exchanges are involved we need to think a little more about how that would look display-wise.

- The individual seeds could even be provided by the players themselves - moving the mouse or generating some other form of randomness. Or they could provide some of the bytes manually. Or even the whole thing (but that can get a bit sketchy and we'd have to make sure players didn't pre-agree on a combined seed).

- If the game is ever loaded from the database mid-game; i.e. the server crashed or new code was deployed etc, we'd need to make sure the algorithm can redo all of the tile draws so that the PRNG is in the same state.