## Table of Contents
  * [Game Design](#game-design)
    * [Objective](#objective)
    * [Gameplay Mechanics](#gameplay-mechanics)
    * [Level Design](#level-design)
  * [Technical](#technical)
    * [Scenes](#scenes)
    * [Controls/Input](#controlsinput)
    * [Classes](#classessks)
  * [MVP Milestones](#mvp-milestones)
    * [Day 1](#day-1)
    * [Day 2](#day-2)
    * [Day 3](#day-3)
    * [Day 4](#day-4)

---

### Game Design

#### Objective
The objective of Whack-a-dot is to tap on the correct corresponding colored shape to a colored shape that is given, when it spawns randomly on the screen.  When the player correctly matches the colored shape they earn points. When they incorrectly match the colored shapes they immediately lose the game and their score is tabulated. 

#### Gameplay Mechanics
Players are given a randomly generated colored shape that will spawn randomly on the screen according to spawn timer (determined by difficulty).  They must only tap shapes that exist on the screen with the corresponding color given.  If no colored shapes exist on the screen for the given color, the player must wait until the given color changes. Given colors change according to an independent timer that displayed to the player with a countdown.

#### Level Design
Levels correspond to increased difficulty of the spawn timers of the colored shapes.

[Back to top ^](#)

---

### Technical

#### Scenes
* Menu Screen (Start Button | Level/Difficulty Settings | High Scores) 
* Level/Difficulty Selection Screen
* Game Play Scene
* Game Over Screen (Score Summary | Restart Button)
* High Scores Screen (?Facebook integration)

#### Controls/Input
Tapping on shapes

#### Classes/SKS
* Classes
  * Grid
  * Dots
* SKS
  * Different Color Dots

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first playable build, core gameplay, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Day 1
_planing your game_
* Creating GDD & Goals/Milestones

#### Day 2
_creating prototype for core gameplay_
* develop the grid
* test the grid with all sprites
* create objects/spritenodes

#### Day 3
_finish prototype & core gameplay_
* Add Game Management States
* Restart Button
* Scoring Component/Hi-score
* Timer
* Difficulty Levels

#### Day 4
_creating prototype for core gameplay_
* polish gameplay
** Add Social Features


[Back to top ^](#)