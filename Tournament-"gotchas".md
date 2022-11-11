Our tournament system can have a number of failure modes. It should always be recoverable, but some failure modes are easier to trigger than others.

The most common failure modes come around when trying to open a new round. If you cannot open the next round, it should be always because of one of two reasons:

1. The round you are currently on does not have full results for all players
2. The next round is not paired

### Full results

Every player in a round must have a result in order for the round to be considered complete. The most common scenario is that they played a game and then the game ended. Then, both their opponent and themselves have a result.

However, if a player is a no-show, we strongly recommend that you figure this out before you open a round. Of course this isn't always possible, and if someone doesn't show after a few minutes, you may want to assign them a forfeit loss, and their paired opponent a Bye. You can do both of these with the "Set Single Pairing" button, for each player.

If someone doesn't show up at all though, chances are they just left the tournament and are not coming back. You can remove the player. If your current round is complete, then removing a player will give them the "suspended game result" for your tournament (this should be set to a Forfeit Loss when you set up your tournament).

If your current round is _still ongoing_, and you remove the player, this will NOT give them any sort of result. You must manually assign a forfeit loss to them (or a bye or whatever you want to give them), using the Set Single Pairing button again. There are various reasons why we implemented it this way, but the important thing is that the next round will not open if this removed player does not have a result.

### How do I tell if a player has a result or does not?

- The player must not be listed under "unpaired players". An unpaired player certainly does not have a result
- There must either be a score next to the player, or a badge that says "Bye", "Forfeit Loss", or even "Not playing". A "Removed" badge is not enough -- it must have one of those three results!

![image](https://user-images.githubusercontent.com/585318/201256401-822d3617-ce37-4d56-bb83-e9dc0dcc727c.png)

In the above image, `mina` has been removed from the tournament. She has a result though, so the next round will open just fine.

![image](https://user-images.githubusercontent.com/585318/201256495-5086611f-b524-4fa5-be12-7e84eb5b7ba5.png)

In the above image, `mina` has been removed from the tournament, and has a Forfeit result. The next round will open fine, after `cesar` and `cesitar` finish their game. `corny` also has a Bye result.
![image](https://user-images.githubusercontent.com/585318/201257144-dc2c39c6-10d7-4b5d-a860-f6c61ae18138.png)

![image](https://user-images.githubusercontent.com/585318/201256872-c96d9eb5-8d26-4e19-92cb-e006c0aa6a53.png)

In the above image, `corny` does not have a result! She is unpaired, and the next round **will not start**.

![image](https://user-images.githubusercontent.com/585318/201256980-06a68a19-01a0-49dd-b147-64688b693fb8.png)

In the above image, we assigned a result of "No record change" to `corny` using the Set Single Pairing button. Corny has a badge that says "Not playing" next to her name. This is an uncommon type of result, you may want to use it for clubs instead of tournaments, so that people don't get losses for games where they didn't show up.  It still counts as a result, though, and the next round **will** start.

![image](https://user-images.githubusercontent.com/585318/201257968-e49bca5c-7927-435f-863e-bfe5a6579915.png)

Can you figure out why the next round won't open, given the above image? 

Who's missing a result? `Indrxn24` has been removed from the tournament mid-round but does not have a result! You should not let it get into this situation though, by only removing players once the round is complete and the next round's pairings are up.


### The next round is not paired?

In very rare situations, the round you are trying to open will not have pairings. You can fix this by clicking the Pair Round button and setting the round number. Then, you should be able to open the next round.

This only happens if you were really going ham with removing players and setting strange results for them, and it should not happen during regular tourney use. But let us know if you can trigger this.

