# Auto-pairing System
Auto-pairing system is made for a limited set of time settings.
For example, there are three time settings:
* Blitz: 1 minute + 3 periods per 10 seconds
* Fast: 10 minutes + 3 periods per 20 seconds
* Normal: 20 minutes + 3 periods per 30 seconds
The default rules are Chinese and they cannot be changed.
The handicap is computed of players rating difference.
Also user defines the ranks allowed to join.

## Flow
### 1. Enable auto-pairing.
User chooses time settings and enables auto-pairing.
The challenge is added to auto-pairing lobby.
### 2. Starting the game.
Once two players fall into each others rank range allowance and time settings, the game is started.
Another option: other players can see auto-matching players and join them.

## Development
LOBBY = dictionary ws -> AutoPairingRequest


handle_auto_pair(ws, data) -> function to add request to LOBBY.

There should be separate routine with the function that monitors LOBBY for matching pairs and starts the game.
Closed connection should remove the player from LOBBY.