# Create challenge
```
challenge new <game_info> <board_size> <flags> <time_settings> <name>

   <board_size> -> <width>:<height>
    <game_info> -> GT<game_type>RL<rules>PL<players_num>
        <flags> -> F<undo><pause><is_open>
<time_settings> -> T<time_system>M<main_time>O<overtime>P<periods>S<stones>B<bonus>D<delay>
```

### General
* board_size - size of the board
* name - challenge name

### Game info
* game_type - type of the game (Ranked, Free, Teaching etc.) - refer to [Constant values](Constant-values)
* rules - rules to use (Chinese, Japanese etc.) - refer to [Constant values](Constant-values)
* players_num - number of players to play in the game (used for simultaneous and specific game types)

### Flags
* undo - allow undo (1-yes, 0-no)
* pause - allow pause (1-yes, 0-no)
* is_open - allow observers (1-yes, 0-no)

### Time Settings
* time_system - time system to use (Absolute, Byoyomi, Canadian etc.) - refer to [Constant values](Constant-values)
* main_time - main time, in seconds
* overtime - time per period, in seconds
* periods - number of periods (for Japanese)
* stones - number of stones per period (for Canadian)
* bonus - time to add after each move, in seconds (for Fischer)
* delay - time to wait before making move (anti-lag feature)

# Example
Let's say I want to create ranked game with Japanese rules and time settings of 1 hour + 5 minutes per 20 stones. Also I want it to be open, no undo and pause allowed.

* game_type = 0 (Ranked Game)
* name = My First Challenge
* rules = 1 (Japanese Rules)
* players_num = 2 (one-vs-one game, mandatory for ranked games)
* board_size = 19:19
* undo = 0 (undo not allowed)
* pause = 0 (pause not allowed)
* is_open = 1 (everyone can watch)
* time_system = 3 (Canadian Time Control)
* main_time = 1 3600 (one hour)
* overtime = 1 300 (five minutes)
* periods = 1 (mandatory)
* stones = 20 (twenty stones per period)
* bonus = 0 (mandatory)
* delay = 2 ("wait" two second before start timer)

```
challenge new GT0RL1PL2 19:19 F001 T3M3600O300P1S20B0D2 My First Challenge
```