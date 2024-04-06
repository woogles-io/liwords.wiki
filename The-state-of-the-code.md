Last updated: 4/5/24

As of the last updated date above, many parts of this code base are in flux. The most important things to fix are:

### Get rid of the game / tournament / user caches

These caches make it so we can only deploy one instance of liwords at a time, and limits us to around ~400 simultaneous games. We can increase this number with bigger instances, but it is much better for scalability to scale horizontally

User and tournament caches may be tedious but should be "relatively" easy to migrate. Game cache has its own section below.


### Fix presence system

See: https://github.com/woogles-io/liwords/issues/1136

Some other priorities:

- Add Otel for greater observability
- Rewrite tournament module to use the db schema much better. We use large JSONB blobs everywhere.
- Rewrite front end to get rid of the massive context-based store and use more of the Redux Toolkit pattern.

### About the Game caches

We have two game models: GameHistory in macondo and GameDocument in the pkg/cwgame directory. GameHistory is used for legacy games (pvp, and player v computer). GameDocument is at the moment only used for annotated games (the Woogles editor; woogles.io/editor).

It was originally my intent to use GameDocument for all games, so the cwgame pkg was written to deal with both cases, although only the editor case is fully built out (and has some bugs which we need to fix; see https://github.com/woogles-io/liwords/issues?q=is%3Aissue+is%3Aopen+label%3A%22board+editor%22). GameDocument is a protobuf model.

After some recent thought, I believe the GameDocument model is not good enough. Protobuf isn't that cheap. Marshalling and unmarshalling don't always take trivial amounts of time, and they are also intensive on the allocator. I think the idea to have a simple type that one can use in memory to play the game is good, but we should have used something like Cap'n Proto or Flatbuffers. These protocols are much better on the allocator/garbage collector.

I propose we do the following rewrites:

- Rewrite cwgame to handle Cap'n proto schema instead of GameDocument
- Migrate all GameDocuments to this new Cap'n proto schema
- Migrate all pvp game code to use the same Cap'n proto schema, removing Macondo dependency from gameplay
- Move gcg parsing code into Woogles and deal with new Cap'n proto schema
- For extra points, break this out into a game microservice.

We need to figure out a way to save the game in a bit less opaque of a way. Perhaps all that people care about are the words played in a game and the game results; these can be saved as plain text / primitives and the rest of the game saved as Cap'n proto. 