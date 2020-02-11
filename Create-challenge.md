# Create challenge
```
challenge new <game_name><game_info><flags><time_settings>

    <game_name> -> GN[<name>]
    <game_info> -> GI[<game_type>R<rules>W<width>H<height>MIN<rank_lower>MAX<rank_upper>]
        <flags> -> FL[<is_open><undo>pause>]
<time_settings> -> TS[<time_system>M<main_time>O<overtime>P<periods>S<stones>B<bonus>D<delay>]
```

### General
* board_size - size of the board
* name - challenge name

### Game info
* game_type - type of the game (Ranked, Free, Teaching etc.) - refer to [Constant values](Constant-values)
* rules - rules to use (Chinese, Japanese etc.) - refer to [Constant values](Constant-values)
* width, height - board size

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
Let's say I want to create ranked game with Japanese rules and Canadian Time Control of 1 hour + 5 minutes per 20 stones. Also I want it to be open, no undo and pause allowed.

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
challenge new GN[My First Challenge]GI[0RL1W19H19]FL[001]TS[3M3600O300S20]
```