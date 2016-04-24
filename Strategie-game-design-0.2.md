# Setup
* A board of the world divided in 15 regions. With a strenght and response level of 0.
* Advent starts with 80 strenght tokens that can be divided among the regions or kept in a global pool.
* The resistance starts with 20 strenght tokens that can be divided among the regions

#Rules

## Game flow
* A month is 4 turns.
* The game starts with The Resistance taking the first turn. XCOM take any action during this turn, it's the only time they can. Advent takes the second turn.
* A GM narrates the actions and assigns modifiers to actions.
* Tactical missions involving XCOM could be played in a dev build of XCOM2 where we generate a mission according to our needs.

## General
* **Dice rolls:** Use the designed stat and roll a dice. Stat + Modifier - Dice_Result = success rate.
* **Intel:** * Earn intel from infiltrations, the Resistance and mission objectives. Use it to buy leads on targets and special power-ups
* **Strength Level:** Represent the strength of a faction in a region. If it reaches 0 this factions is destroyed in that region.
* **Response Level:** Represent how active and eager to fight Advent is.
* **Region:** Smallest division on the world map.

## Advent

**Number of actions per turn: 1 per region**

### Special Rules
* **Well established:** Will generate strenght tokens at a rate of 1 per months per region that are added to the global pool (would like to find a dynamic idea for that). 
If the strenght level of Advent reaches 0 in a region, they are evicted by force! They may attempt to regain the region by using any amount of tokens from the global pool. Make a Strenght Roll against the one of The Resistance with the Strenght Level equal to the amount of tokens used. If it succeeds, place that amount of tokens on that region. Advent may not take an action next turn in this region. If it fails the tokens are lost.

### Actions
* Taking actions against XCOM or The Resistance : First make a Response Level roll. If it succeeds, Advent may take a military action. Make a Strenght Level roll against The Resistance or XCOM and + or - certain modifiers for how hard the action is. If it succeeds, a mission will appear for XCOM to counter.

* Spending points from global pool into Avatar facilities or local regions : Send as many points as you want into the Avatar facilities or local regions pools. This does not cost an action!

* {Possibly do some researches? This wouldn't cost an action?} 

## Avatar (Controlled by Advent)

### Actions
* Spend up to 2 Strenght tokens per facilities per months to progress the project by 1. The tokens had to be there for a whole month.

## The Resistance
{Note to self : using strength token for The Resistance seems to make it too hard to succeed in anything. Maybe not with Eyes and ears}

**Number of actions per turn: Guerrilla action 1 per region and 1 Intel action**

### Special Rules
* **Eyes and ears:** All actions taken by Advent may be noticed by the resistance. For each action Advent takes, make a Strenght Level roll with modifiers (Mostly bonuses if they were actively infiltrating Advent) to determine the success rate. The success rate will be added to the Strenght Level of The Resistance against this action.
* **Insider:** Generate regional Intel [XCOM_Operative_Support + Comm_tower + Strength_Level]  {TODO: Develop}

### Actions
* Guerrilla action against Advent : First make a Strength Level roll with modifiers to dertermine the success rate. If it succeeds, the resistance get what it was looking for. If it didn't succeed, the resistance lose the used resources. This will increase the Response level of the region.

* Intel action against Advent : Declare what type of Intel action you intend on taking in some way that Advent dosen't know it. Certain actions will only trigger with **Eyes and ears** when Advent acts. Make a Strenght Level roll with modifiers to determine the success rate.

## XCOM
**Number of actions per turn: 2**
### Special rules
* Can only take actions in a region where the resistance has been contacted.

### Actions
* Send support to The Resistance : Send an operative to support The Resistance. This operative will increase the Strength Level of this by [Operative Level * 0.5] per turn.
* Guerrilla action : [Asset first needs to be located? How? Buy with Intel?] Advent Strength for the mission is equal to (Advent Strength * mission_importance_modifier[0 to 1] + Response Level and can't exceeds the Strength Level. The outcome will be decided by a Tactical mission.
* Infiltrating an operative : An infiltrated Operative will generate Intel at a rate of: [Operative Level] per turn and will always notify you of any Advent activities or researches in the region {Find some kind of fomulea to determine if it is detected with Agent Level and Time_Spent_Infiltrated}.
* Spend intel to get special bonuses {TODO To be defined like know all pods on the map, delay reinforcements for 3 days by 3 turn, ...}
* Spend Intel to buy missions info (spawning missions on the map), takes 1 to 3 days for the mission to spawn
* Spend Supplies to build comm tower {Mostly there because vanilla has that, could do away in favor of the Strength Level}
* Making contact with The Resistance : Pay 70 Intel and substract 20 Intel to the cost for each contacted adjacent region. 