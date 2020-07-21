If we save a game Entity object to the database after every modification, and then load it on every request, this is unwieldy, complicated, and likely to be slow and/or have race conditions especially with high availability:

First of all, `entity.Game` has a lot of fields indicating game request, time game started, time remaining per player, etc.. but if that wasn't enough, it contains an entire instantiation of a macondo `game.Game` in it. This includes a large amount of state, including the state of the board, cross-sets, scores, the bag, alphabet, letter distribution, even a random source, etc.

One solution would be to save the game to the database after every modification. However, we also save to an in-memory cache, and then always load from an in-memory cache. The only way this will work properly is if requests for the same game go to the same API node.

When a request comes in from the socket, all API nodes should look in their game memory caches, and only the one that has the game should respond back. Otherwise, the caches in the different nodes would be potentially out of date, and re-syncing them would be costly.

There should be some logic in case no node can find the game. Ideally, this situation would be extremely rare; it would indicate some error happened. The default state of the game just freezing on the browser (accepting no input) might have to happen; some sort of timeout would then show an error to the user.

### Restarting

Restarting a node that has a current on-going game is unideal.

Some solutions:

- When deploying nodes, tell old nodes to accept no more games, and commit apoptosis when they are hosting zero games. The disadvantage is that this can make deploys take many minutes.
- When deploying, save all games to the server and reload them all later. ISC does something like this and it sucks / is ugly.
- Think of other solutions here