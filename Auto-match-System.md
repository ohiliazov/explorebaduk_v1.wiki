# Auto-match system
Auto-match system is made for a limited set of time settings.
For example, there are three time settings:
* Blitz: 1 minute + 3 periods per 10 seconds
* Fast: 10 minutes + 3 periods per 20 seconds
* Normal: 20 minutes + 3 periods per 30 seconds
The default rules are Chinese and they cannot be changed.
The handicap is computed of players rating difference.
Also user defines the ranks allowed to join.

## Flow
### 1. Enable auto-match.
User chooses time settings and enables auto-pairing.
The challenge is added to lobby.
### 2. Starting the game.
Once two players fall into each others rank range allowance and time settings, the game is started.
Another option: other players can see auto-matching players and join them.

## Development
Do not use database in this module.
Create messages exchange that can have all the data needed like:
```
automatch enable <time_system> <lower_bound> <upper_bound>
```

explorebaduk/models/auto_match.py
* AutoMatchRequest -> class that holds data about auto match pairs
  * time_setting -> enum or constant integral value (0,1,2...) that describes

explorebaduk/server.py
* LOBBY = dictionary ws -> AutoMatchRequest

explorebaduk/handlers/matchmaker.py
* handle_auto_match(ws, data): function to add request to LOBBY.
* matchmaker() -> pair of players with automatch data: matched pair of players.
* auto_match_manager() -> routine with the function that calls matchmaker() and starts the game once pair is found. Repeat once in 5 seconds (add delay to constants.py).

Closed connection should remove the player from LOBBY.

Starting the game is currently not implemented so just make some logs.