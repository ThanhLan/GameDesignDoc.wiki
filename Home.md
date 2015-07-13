 

## Game Design
### Objective
 Brain teaser. 
game puzzle

 Get each metro train to the right station in the least amount of time.
 Create the most efficient metro system.


### Gameplay Mechanics

 The player taps on the trains and swipes on the screen to describe the train direction toward the arrival station.  

 This is a single player game; check solution if unable to solve; given time to solve the problem.

 When successful, the player taps and moves on to the next level. If not, the player has the option to start again . 

### Level Design
 
 The player moves on another level horizontally as swiping controls are enabled

Levels should be focused around a single puzzle that either introduces a new mechanic.


## Technical
### Scenes
* Main Menu (needs continue button to avoid level select when possible)
* Level Select
* Gameplay

### Controls/Input
* Swipe based controls
  * Swipe left/right to move left/right
  
  * When player wins : Tap to decide on which quiz to move on 
  * When player loses : Tap to decide to go back to the previous level
  
  

### Classes/CCBs
* Scenes
  * Main Menu
  * Level Select
  * Gameplay

* Nodes/Sprites
  * Entity (abstract superclass)
    
  * WorldObject (abstract superclass)
   


## MVP Milestones
### Week 1 (8/7 - 7/12/2015)
* Implement platformer physics
  * Add gravity to all entities/objects
 
* Control scheme for player

### Week 2 (7/13 - 7/19/2015) - _finishing a playable build_
* Implement keys and gates
* Rewind implementation -- get started on this ASAP!!
  * Start implementing objects immune to rewind

### Week 3 (7/20 - 7/26/2015)
* Finish and polish rewind implementation
* Level design -- playtest often!!
* Save user data 

### Week 4 (7/27 - 8/2/2015) - _finishing core gameplay_
* Refine levels -- playtest even more often!!
* Refine control scheme

### Week 5 (8/3 - 8/9/2014)
* Level select scene
* Determine what other polish is needed

### Week 6 (8/10 - 8/15/2014) - _finishing the polish_

* Integrate analytics
* Screenshots
* Write game description for App store
* Play around with Apportable to see if Android release is feasible