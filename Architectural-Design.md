Some notes on architectural design.

Services / repos:

- `macondo`

Right now macondo encapsulates both the rules of the game + the AI. We can try splitting it up into just game rules and AI, but it seems to be more trouble than it's worth. Keep this repo as it is.

- `liwords` (this repo!)

    - UI for crossword game, and UI for macondo as well
    - macondo may also be inserted as an Emscripten module
    - webapp backend. Maybe this should be in Python as Go's web frameworks don't seem very full featured.

- `liwords-socket` (websocket)

A websocket server that just handles websocket communications. It should be as dumb as possible (i.e. only pass messages back and forth, handle presence, chat, but nothing about the actual game rules). Use Redis for scalability in the future. (So we can have more than one websocket server).
The socket server will need to talk to the liwords repo via an RPC API.

--------

How does the web app work?

The web app (this repo) should interact with all the other modules. Here are some use cases:

### Seek a game
- Send a seek via the WebSocket
- liwords-socket receives it. Parse the seek appropriately. (Just the message type. Import the Protobuf messages from `liwords`)
- Send the seek to liwords via a Redis publish (liwords-ipc channel)
- liwords creates a SoughtGame and saves it into the SoughtGame Store.
- liwords publishes the sought game details into the `lobby` channel on Redis PubSub
- liwords-socket is subscribed to this channel. It gets the message, looks for all internal subscriptions, and sends it to all of them.
- Note that liwords-socket should be as dumb as possible. It shouldn't really try to parse the message besides maybe the most basic validation, etc. It should send the message as is to all of its subscribers.
- If you click the seek again to cancel it, this sends the CanceledEvent to `liwords` via protobuf, which then publishes the cancellation, etc.

#### Details

- `liwords` defines a `SoughtGame` or similar message in a protobuf file.
- `liwords-socket` talks to `liwords` via the Redis  `liwords-ipc` channel. Maybe it uses protobuf.


### Match
- Match someone via Websocket
- Publish to Redis (see above)
- Socket server(s) all receive match; the correct one will forward the match to the correct client via internal routing
- Front-end displays a match request to the relevant user
- 1-1 chatting with players works the same way

### Accept a match or a seek
- User clicks on the accept match, or accept seek button (Websocket)
- Socket parses it, sends IPC request to `liwords` (see above)
- Webapp creates a new game. A game ID is created. The game will have chosen a player to go first, as well as random racks for each player already.
- Webapp publishes this game ID to Redis, to channels owned by both users.
- Socket therefore tells both players to redirect to new URL.
- Game will start right away (or after a short delay)

### Game starts
- See the above flow (Accept a match or a seek)
- Socket immediately informs both players who starts
- Front end should send a "start" signal via websocket from the starting player
- IPC API -> liwords -> start the game timer. It also publishes to Redis that the game with the given ID started, giving it the racks of the players (GameHistory object). It publishes a scrubbed event (rack of each player and not the other) to the appropriate player channel, and the full event to the `gameID-channel`.

### A move is made
- Player makes move via websocket. Websocket makes a Twirp  of the move, and also publishes it to Redis. The subscribers to Redis (basically all the socket servers) pick it up and publish the move back to both players. It also publishes the new rack to everyone but the opponent.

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


