Welcome to the GameDesignDoc wiki!

## Game Design
### Objective
 Brain teaser. 
match words with images
 brain sharpening game
memory game
 puzzle game
puzzle game that makes the player think out of the box

### Gameplay Mechanics

 The player _touches an image, he has a timeframe within which he has to find the corresponding word, and  types the solution in the given time_.

 This is a single player game, (ask for social  help?); check solution if unable to solve; given time to solve the problem.

 When successful, the player swipes and moves on to the next level. If not, the player has the option to ask for more time or move to another image puzzle of the previous level and get a penalty on his earned points. If he/she loses she goes back to the previous level. The player moves back and forth among levels by swiping.

### Level Design
 
 There's one platform where the image-to-words puzzle takes place. 

 the player moves on another level horizontally as swiping controls are enabled

Levels should be focused around a single puzzle that either introduces a new mechanic, tests the players recall of an old mechanic, or combines mechanics to create a more challenging experience.


## Technical
### Scenes
* Main Menu (needs continue button to avoid level select when possible)
* Level Select
* Gameplay

### Controls/Input
* Swipe based controls
  * Swipe left/right to move left/right
  
  * When player wins : Tap to decide on which quiz to move on 
  * When player loses : Tap to decide to ask for more time or go back to the previous level
  
  

### Classes/CCBs
* Scenes
  * Main Menu
  * Level Select
  * Gameplay

* Nodes/Sprites
  * Entity (abstract superclass)
    * Player
    * Enemy
  * WorldObject (abstract superclass)
    * Bacon
    * Keys
    * Gates


## MVP Milestones
### Week 1 (8/7 - 7/12/2015)
* Implement platformer physics
  * Add gravity to all entities/objects
  * Entity movement
    
    
    
* Control scheme for player

### Week 2 (7/13 - 7/19/2015) - _finishing a playable build_
* Implement keys and gates
* Rewind implementation -- get started on this ASAP!!
  * Start implementing objects immune to rewind

### Week 3 (7/20 - 7/26/2015)
* Finish and polish rewind implementation
* Level design -- playtest often!!
* Save user data -- how many bacon collected in each level

### Week 4 (7/27 - 8/2/2015) - _finishing core gameplay_
* Refine levels -- playtest even more often!!
* Refine control scheme

### Week 5 (8/3 - 8/9/2014)
* Level select scene
* Determine what other polish is needed

### Week 6 (8/10 - 8/15/2014) - _finishing the polish_
* Work on rewinding particle effects
* Integrate analytics
* Screenshots
* Write game description for App store
* Play around with Apportable to see if Android release is feasible