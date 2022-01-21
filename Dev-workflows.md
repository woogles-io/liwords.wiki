As a developer of liwords, here are some notes to make developing easier.

### Running the app for the first time

Follow the instructions in the liwords repo README -- see: https://github.com/domino14/liwords/#how-to-develop-locally


### Creating a bot

If you clone the repo, run it locally, and register a user, you need to also create a bot user. Simply register another user (top right, register), then set their `internal_bot` flag to `true` in the database. You can use this one-liner:


```
docker-compose exec db psql -U postgres -d liwords  -c "update users set internal_bot = 't' where username = 'mybot' "
```

assuming the registered username for the bot is `mybot`. 

### Creating a tournament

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


 
