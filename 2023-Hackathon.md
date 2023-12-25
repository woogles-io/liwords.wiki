Hi Wooglers!

We will be doing a hackathon on December 27, 2023. If you know even a little about code you can participate. You can even participate if you're not a coder! Build something cool!

If you're interested, we can coordinate on the Discord #tech-general channel.

## Schedule

We will start at 9 AM EST on December 27, 2023 and hopefully finish by 5 PM EST. 

### "Early bird" hackathon

We will have another 8-hour session on December 26, 2023 at the same times.  You can do either one, or both if you want to!

### Prizes

If you build something we love, we can get it into the app. If so, you will get a badge and some swag next time we order some! We can also throw in some Woogles stickers. What's a badge? Why, that also needs building! See below.

## Ideas

What to hack on? You can hack on anything you want. But we have some cool ideas if you don't yet. Some of these might be very ambitious, but even starting on something would be great. A minimum viable product is better than no product!


### Badges

We were supposed to have badges a while ago as part of our Kickstarter! Want to build them? These can at a simple level just be circular pictures that get displayed on your profile. We have a few already designed badges, but no way to view them or associate them with a player. You can create a database model that stores them, and any needed API additions to fetch and display them when a player's profile is visited. We would also need an API to assign them. Any progress on this would be great :)

### Titles

Wouldn't it be cool if players had titles? i.e. GM Nigel Richards (if he ever used our site). A little title next to a player's name on their scorecard would be great. We already have a space for it in the database. This is more of a logistical task:

- We need to create a form that allows players to submit a title request (i.e. I am this person, and my organization has given me a title). Note that not all organizations give titles. We can have a potential Woogles-only title for untitled players who clearly deserve titles (for example those who have finished top X at a World Championship). The player should link to an identifying document or a picture of their face holding up their Woogles username or something of the sort. We would delete these pictures after verification.
- Perhaps a Discord hook or similar to allow admins/mods to verify title requests. 
- Then display the title next to the usernames.
- Maybe can see what lichess does for inspiration?

### Scrabblecam integration?

https://scrabblecam.com can turn a photograph of a real board into all of the constituent tiles. The developer has kindly given us access to his API as we are a non-profit. Want to do something cool with it?

- Maybe tie it into the editor? (https://woogles.io/editor)
   - Imagine taking a picture of a board with your phone and being able to then click beginning/end of words and annotate a game all on your phone.
- Build a Twitch bot for livestreamed games and allow people to figure out what the best play is in a situation? (Can tie it into Macondo or another AI)
- Something else?

### Twitch integration

A Twitch integration can be complex. At the very simplest level, we can have a player being able to associate a Twitch username with their Woogles username (login with Twitch). Then, whenever a player starts streaming on Twitch, and they have "woogles" somewhere in the description, the player would have a Twitch icon show up in their scorecard. As a bonus, they can even show up in the front page or lobby as "currently streaming".

#### Streamer mode?

This is likely too ambitious for the hackathon, but a way to fix/resize/grow/customize/etc widgets on a game board and optimize for streaming? If you are a designer and have some ideas let us know!

### Articles?

Write an article for our blog! https://blog.woogles.io - we will take articles about anything related to word games!

### Open issues

We also have some open issues on our Github. https://github.com/domino14/liwords/issues  -- many of these require context, but if any interest you, reach out to us and we can try explaining further.

## Streaming

I will stream throughout the day on both days of the hackathon on https://twitch.tv/woogles_io. I may have to leave here and there, but I will be working on some tournament-related hacks for the live tourney I'm running on Thursday, as well as getting new lexicons and leaves into Woogles.