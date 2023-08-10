(Updated August 10, 2023)

The communication flow between the Macondo bot and liwords is a little tricky. I'm documenting it here for future reference.

1) When a player makes a move (or when the game starts), `liwords` calls `potentiallySendBotMoveRequest` at the end of the move. This sends a request on the NATS channel `bot.commands` with the GameHistory and the bot type. It only sends the request if `userOnTurn.IsBot`.

2) Macondo bot is listening on the `bot.commands` channel. Multiple bots can listen on this channel. Since it is a queuesubscribe, only one bot will receive it at a time. (See macondo `bot/bot.go`)

3) Macondo bot creates a move event, and sends it back on NATS on the `bot.publish_event.{gameID}` channel. This is sent as a REQUEST - so liwords has to respond to it. There is backoff delay and multiple tries.

4) liwords listens on `bot.publish_event.{gameID}` channel. It calls `goHandleBotMove` which spawns a goroutine that handles the incoming bot move. It plays the move in the game like normal (using gameplay.PlayMove) function. Then it acknowledges the NATS message by sending an empty reply.

5) If after multiple tries liwords has not responded, bot will log bot-move-failed and it will not try again. The default max tries is 10 and there is an exponential delay, so this should only go wrong if `liwords` goes down for several minutes.