Some notes on architectural design.

Services / repos:

- `gcwgame` (does not exist yet)

This should implement a generic crossword game. It should be stateless / side-effect free, but the Game object should be exportable. This library is meant to be imported by other libraries. It should consist of the game components of Macondo, such as: board, racks, dealing tiles, alphabet, bag, moves, game loading/saving (gcgio), history. Basically, implement the rules of a crossword game.

- `macondo`

Right now macondo encapsulates both the rules of the game + the AI. It should just be the AI. So extract out AI, movegen, endgame, gaddag + gaddagmaker, montecarlo, strategy, shell (as an interface). It should import `gcwgame`. Should very likely add a Twirp/pb interface.

- `gcwgame-iface` (does not exist yet)

This should be a thin wrapper around the `gcwgame` that adds a stateful interface to it. It should import the Game and provide a Twirp interface to it that saves games in memory in an LRU cache. 

It should also handle a timer. The `gcwgame` doesn't have a timer itself as it just implements movement rules, tiles, the bag, etc. `gcwgame-iface` should implement a timer.

i.e.
```
    game := new(gcwgame.Game)
    lrucache.set(game.ID(), game)

    ...
    // then later
    game := lrucache.get(game.ID())
    // and if not found replay it from the history, etc.
```

- `liwords` (this repo!)

    - UI for crossword game, and UI for macondo as well
    - macondo may also be inserted as an Emscripten module
    - webapp backend. Maybe this should be in Python as Go's web frameworks don't seem very full featured.

- `liwords-ws` (websocket)

A websocket server that just handles websocket communications. It should be as dumb as possible (i.e. only pass messages back and forth, handle presence, chat, but nothing about the actual game rules). Use Redis for scalability in the future. (So we can have more than one websocket server).
The socket server will need to talk to the `gcwgame-iface` as well. We may just be able to include the interface since it will also be in Go!

--------

How does the web app work?

The web app (this repo) should interact with all the other modules. Here are some use cases:

### Seek a game
- Send a seek via a regular XHR
- The webapp should publish the seek to Redis 
- Socket server(s) should be subscribed to Redis. They would then broadcast the seek to their clients.
- The front-ends would see the seek and display it in the lobby
- Clicking on the seek again should cancel it (which would also publish to Redis, etc)

### Match
- Match someone via XHR
- Publish to Redis
- Socket server(s) all receive match; the correct one will forward the match to the correct client
- Front-end displays a match request to the relevant user

### Accept a match or a seek
- User clicks on the accept match, or accept seek button (XHR)
- Webapp creates a new game. It will use an RPC or similar call to `gcwgame-iface` to tell it to start a new game. The game will be loaded into the `gcwgame-iface` cache. A game ID will be returned back to the webapp. The game will have chosen a player to go first, as well as random racks for each player already.
- Webapp publishes this game ID to Redis, and then tells the front end to rewrite the URL to the URL of a new game for the requesting player
- Socket will tell the other player (the seeker) to rewrite the URL to the same game (or the socket could just tell both players, idk, might be easier).
- Socket adds each player to the realm named after the game ID
- Game will start right away (or after a short delay)

### Game starts
- See the above flow (Accept a match or a seek)
- Socket immediately informs both players who starts
- Front end should send a "start" signal via websocket (or maybe XHR) from the starting player
- Websocket informs `gcwgame-iface` to start the game timer. It also publishes to Redis that the game with the given ID started, giving it the racks of the players. The socket will publish the racks of both players to the players along with the remaining time (the socket should take care to publish only one of the two racks to the appropriate players).

### A move is made
- Player makes move via websocket. Websocket informs `gcwgame-iface` of the move, and also publishes it to Redis. The subscribers to Redis (basically all the socket servers) pick it up and publish the move back to both players. It also publishes the new rack to everyone but the opponent.

### Game ends
- It is complex to have a timer running on the backend for this. We will use backend logic to keep track of how much time is left on each player's clock at any given time, but when time expires, a backend signal will not be sent. Instead, the front end should tell the backend that time ran out (via websocket). The backend should confirm this with `gcwgame-iface` and send a time ran out response. 
- Another way the game can run out is someone runs out of tiles (or 6 zeroes happen). `gcwgame-iface` would detect this, and inform the socket code on its response. The socket code would then send a game over response to the realm via Redis, etc.
- Game is now over. Websocket should tell database to save the game. The best way to do this is to send a POST back to the webapp on an internal interface:
    - The web app saves the game history protobuf under a new Game ID, and adjusts the user W-L records and ratings

## MVP

We may not need more than one socket server or more than one app server if our concurrent user count is in the high hundreds / low thousands at most. At the very least, there's no need to prematurely optimize, but instead come up with a good enough architecture that we're not hamstrung when we do need to think about scalability.

With only one socket server, there's no need for Redis, and socket message delivery logic can all be contained within the single socket server.

If the web app is written in a different language (such as Python) then we do need a protobuf API (to talk to gcwgame) and very likely will be difficult to get away from a broker like Redis. So maybe we have to make the web app in Go.

If we keep the web app in Go, we may be able to just import the gcwgame directly, so no need for server. The LRU caching logic can be done in the web app interface.

Code should be as modular as possible - keep all the socket code in its own module so it can be broken out later if needed. Make the socket as dumb as possible.

May want to break out the Aerolith authentication module into its own service so it can feed both these services. 


