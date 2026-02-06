# Lab 4 - An Adventure

## Overview

Text-based games have existed for over 50 years. Like chatbots, they rely heavily on natural language processing but also key game logic and booleans. For this lab, you will be making your own text-based game. 

Your player will have to collect 4 items by navigating to 4 different areas and using items in their inventory. They will have to collect and use these items to reach a final location. Your player will type in commands in order to play and progress through the game. The game will display text descriptions to detail what's currently going on and how the player can make further progress.

Your game can have any theme you'd like (as long as it's appropriate for a class environment.) 

## Game Development Instructions

Your game is required to have the following:

### 6 Commands
These are commands the user types in to navigate and use items in the game. They should be the following -- **EXACTLY** written:

1. `get` -- Allows the player to pick up an item in the location
2. `goto` -- Allows the player to change location
3. `use` -- Allows the player to use an item from their inventory
4. `show inventory` -- Displays the current items in the player's inventory that they can `use`
5. `show map` -- Shows a list of all locations in the game and where the player currently (using a distinct symbol such as an asterisk (*) or arrow (-->) )
6. `help` -- Shows a list of possible commands available to the player

**These 6 commands must absolutely be in the game.**

Your game can add more commands if you'd like, but they should be included in the `help` menu and *not required* to be used to successfully complete the game.

### 4 Locations
The player must travel to 4 different locations in your game. They can be immediately accessible or blocked off until the player uses an item (e.g. player has to `get` a `skeleton key` item found elsewhere in order to `use skeleton key` in order to access the location of a `dungeon`.)

**At the beginning of each text description, you must show where the player is located in square brackets as `[LOCATION: x]` (i.e. `[LOCATION: DUNGEON]`, `[LOCATION: PARK]`, `[LOCATION: CASTLE]`).**

You can have more than 4 locations in your game, but the `show map` command must all possible locations. If a player needs to access a location by going to another location first, (e.g. need to be in the `street` location in order to access the `apartment`) display the inner location as an indent in the `map`. 

For example:
```
-- MAP --
    - work 
    - street
        - apartment
    - park
    - coffee shop (*)
 
(Player is at the coffee shop)
```

### 4 Items
The player is required to `get` 4 different items in your game and have them in their inventory in order to win the game. They can be placed in any of the locations in your game. 

When the user types the `show inventory` command, it should display all of the items inside of square brackets each on new lines. If the inventory has no items yet, display as `[EMPTY]`.

Once they collect the required 4 items, the player needs to `use` a specific item in 1 of the 4 locations in order to win the game. Display a `[YOU WIN!]` message (this can be after a text description but must be at the **very end** of the program.) They must have ALL 4 ITEMS before they can use this item in the location. The other items can be `use`d elsewhere to access different parts of the game -- but this is not required.



### Help Menu

When the player types the `help` command, it should include every command possible to use at that moment in the game. This should include locations they can `goto`, items they can `use` or `get`. Print each command inside of square brackets each on a new line (e.g. [`get skeleton_key`]). 

*Note:* Not every possible command in the entire game may be available to the player at their current state (i.e. if they don't have an item in their inventory, they can't `use` it; if an item is no longer available in the area they shouldn't be able to `get` it. -- See 'Invalid Command Check' subsection) 

### Text Descriptions

Anytime the player moves location with `goto` or `use`s an item, the game must show a text description of what happened and where they are. *The description must be no more than 200 characters.* You should also use second-person pronouns when referring to the player (e.g. `You are standing in a large room`)

### Invalid Command Check

If the player types in an invalid command (one not listed in the `help` command output), then the game must return a message EXACTLY as `[INVALID COMMAND]`. 

## Code Requirements

1. Each function in your code should have description of the function as a comment directly under the function name. It should also include descriptions of what each parameter does in the code. See the below code snippet as an example
```
bool valid_cmd(string user_cmd, vector<string>& avail_cmds){
    /* Returns true if the user_cmd is a valid possible command to use in the game
        - user_cmd : command input by user
        - avail_cmds : vector of available commands
    */
    for(string cmd : avail_cmds){
        if(user_cmd == cmd){
            return true;
        }
    }
    return false;
}
```

2. At the top of the program with the `int main()` function (your main code), write in a header documentation comment your game name, your name, the class and section number, the date, and the program description.

## Makefile

You are also required to have a Makefile for your game. The Makefile must include 2 targets: 
    1. `all` - which *makes all of the targets* (except `clean`) in the game
    2. `clean` - which removes any object files (.o) and removes the executable game file

You can create additional targets as needed for the files and build targets in your game.

## README.md

Make a README.md file that includes your name, the date, and a brief program description with the theme of the game. One section of the README should contain a list all of the items in your game (and if there are more than 4 -- explicitly state which 4 are needed to win the game.) Another section should list all of the locations in the game. A final section should be a walkthrough of how to play and win the game. It should be a *numbered* list of directions on what to do written in plain English -- NO CODE OR COMMANDS ALLOWED HERE.

## Rules

- You are allowed to use any resource so long as it follows the course syllabus and any external resource is cited in both the code (as a comment) and the README.md file.
- *NO VIBE CODING!* If you use an AI resource (e.g. Github Copilot, ChatGPT) cite it and provide a chat conversation link if possible.
- Only built-in libraries are allowed. Your program should not and cannot use anything that must be installed from an external source.

- You are allowed to create as many files as you want for your game, but the final game should be played as an executable program
- The 6 required commands must be spelled **EXACTLY** as they are listed in the instructions. The items and locations can be anything you like, but must be consistent in spelling and functional when appropriate.
- You MUST have the [YOU WIN!] message display at the end of the game
- It's recommended that the solution or number of commands needed to win the game should be less than 50 steps but more than 10 steps.


## Example Game [NYC TRIP]

[nyc_trip](nyc_trip) is a short example game program for this assignment with all of the requirements. The associated [NYC_TRIP_README.md](NYC_TRIP_README.md) file has all of the README.md requirements.

## Rubric ( 100 Points total )

### Game Functionality

| Points | Criteria |
| :----: | :------- |
| **30 pts** | All 6 commands are correctly parsed by the game and the validity is checked and handled (5 points for each functional command) |
| **10 pts** | Text descriptions are given when an item is used, gotten, or when a location is changed |
| **10 pts** | Locations, items, and commands are shown in square brackets (5 points per) |
| **5 pts** | Help menu accurately shows all currently available commands at the current state in the game |
| **5 pts** | Inventory keeps track of all items retrieved in the game |
| **5 pts** | All areas of the game are accessible (either immediately or by using an item) |
| **5 pts** | At least 4 distinct items in the game |
| **5 pts** | At least 4 distinct locations in the game |

**(75 points total)**


### Code

| Points | Criteria |
| :----: | :------- |
| **5 pts** | Main file has a header comment with game name, student name, date, class and section nuber, and program description  |
| **5 pts** | Each function has a documentation comment description about the function and its parameters |
| **5 pts** | Code runs without errors or warnings |

**(15 points total)**


### Makefile

| Points | Criteria |
| :----: | :------- |
| **2 pts** | `all` target that makes targets except `clean` |
| **2 pts** | `clean` target which removes all of the object files and the program executable |
| **1 pt** | No errors in the Makefile |

**(5 points total)**

### README.md

| Points | Criteria |
| :----: | :------- |
| **1 pt** | Name, Date, Program Description |
| **1 pt** | Section with a list of locations in the game |
| **1 pt** | Section with a list of items in the game |
| **2 pts** | Walkthrough of how to beat the game from start to finish written in plain English -- no code or real commands |

**(5 points total)**
