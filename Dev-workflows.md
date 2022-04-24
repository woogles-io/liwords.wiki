As a developer of liwords, here are some notes to make developing easier.

## Running the app for the first time

Follow the instructions in the liwords repo README -- see: https://github.com/domino14/liwords/#how-to-develop-locally


## Creating a bot

If you clone the repo, run it locally, and register a user, you need to also create a bot user. Simply register another user (top right, register), then set their `internal_bot` flag to `true` in the database. You can use this one-liner:


```
docker-compose exec db psql -U postgres -d liwords  -c "update users set internal_bot = 't' where username = 'mybot' "
```

assuming the registered username for the bot is `mybot`. 

## Creating a tournament

Our tournament module is pretty complex. It may help a lot to read this user guide for how to use it (as a director):

https://docs.google.com/document/d/1dBci_p-0wwmgmLgpReq3056p_op2wYL7BCV0Nfi00xA/edit

Locally, you can create the tournament in the admin page (i.e. `http://liwords.localhost/admin`). First make sure your current user is an admin:


```
docker-compose exec db psql -U postgres -d liwords  -c "update users set is_admin = 't' where username = 'myuser' " 
```

(replacing `myuser` above with your username)

In the admin page, click New Tournament, give your tournament a name, and a slug of the form `/tournament/abc`. Add yourself as a director, and give it a type of `Standard Tournament`.

Scroll down and Submit to create the tournament.

Once you create it you can access it at your slug -- i.e. http://liwords.localhost/tournament/abc

Click on Director Tools, and you can access the tools to add players, pairing systems, divisions, etc etc. The user guide above should help. You should also register a few local players so you can add them to the tournament.

## Protobuf

We have chosen to represent the inter-process communication (between the main API server and the socket server) as Protobuf. Even as we add a few more services they will all communicate through Protobuf, with NATS as the go-between. See https://github.com/domino14/liwords/discussions/889

See the api/proto folder in the top directory to see the Protobuf files. The different "services" there are all, currently, part of the same executable. Each of those "services" has its own `rpc` entry. We use Twirp to create a protobuf XHR API between the web browser and the API server. 

The api/proto/ipc folder contains the protobuf files for real-time communication between the different executables in our app (currently, the  socket server and API server).

To recompile protobuf files run `docker-compose run --rm pb_compiler ./build-protobuf.sh` in the base directory. This will generate Go and JS/TS bindings, saved, respectively, in the `/rpc/api/proto` and `/liwords-ui/src/gen/` folders.

You can edit the build-protobuf.sh script if you need to add extra pb files in the future.
 
## Creating puzzles

Once you have a local environment set up, make your main user an admin:

`docker-compose exec db psql -U postgres liwords -c "UPDATE users SET is_admin='t' WHERE username = '$1';"`

replacing `$1` with `your-username`

Then, navigate to http://liwords.localhost/admin

- Click on Puzzle Generator
- Enter the key `perplexemes` as the Secret Key
- Select the Bot vs Bot switch (unless you have enough games locally that you think you can create puzzles from these)
- Select your dictionary and letter distribution. Note that these have to match (CSW/NWL is English, FRA20 is French, etc). This is not automatically done yet.
- Leave SQL Offset blank
- Game Consideration limit is the number of games to consider for puzzles. Make it like 100.
- Game Creation Limit is how many bot vs bot games to create. You can also make this 100.
- Click Add Bucket
- Set Size = 50, Includes = EQUITY
- Click Submit
- The submit will fail. This is because it's trying to access AWS ECS to run a puzzle creation task, and you don't have the right environment variables. However, it will also print out instructions in the `liwords_api` Docker container. These begin with `docker-compose run ...`
- Copy and paste these instructions into a terminal while you are in the `liwords` directory to generate puzzles. 100 puzzles should take under a minute on most decent computers.

The instructions above will create 50 Equity puzzles. You can add more "buckets" or more different tags, but this should be good enough for testing.

#### Example

```
docker-compose run --rm -w /opt/program/cmd/puzzlegen app go run . '{"botVsBot":true, "lexicon":"CSW21", "letterDistribution":"english", "gameConsiderationLimit":100, "gameCreationLimit":100, "request":{"buckets":[{"size":50, "includes":["EQUITY"]}]}}'
```