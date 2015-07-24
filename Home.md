 

## Game Design
### Objective
 Puzzle game.
 2D top down train driving game
 tile-based game
 puzzle game
 color matching
 

 There are starting and ending subway stations. Every  metro train has an assigned colour and an assigned destination. 
 There are intermediate subway stations and some of them links different subway lines.
The player's goal is to send all metro trains from one metro station to another and decide how to create the most efficient subway system 

colour matching game

create drawingnto see if it's to difficult with the intermediate station
 paper design

example



### Gameplay Mechanics

 The player taps on the trains and swipes on the screen to describe the train direction toward the arrival station.  
 The player taps on the subway stations that link different metro lines and decide the order in which metro trains move on so that all the metro trains reach their destination as fast as possible.

 -  static background
 -  train = dynamic body
 - train moves to A to B
 - movement logic
 - respond to user's touch
 - drawing the railway lines
 - collision handling

 
### Level Design
 
 There is a single puzzle that becomes more difficult as levels increase 



## Technical
### Scenes
* Main Menu 
* Level Select
* Gameplay

### Controls/Input
  
  * Swipe left/right to move left/right
  * Taps on train / speed level 
  * When player wins : Tap to decide on which quiz to move on 
  * When player loses : Tap to decide to choose another puzzle or retry
  
  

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
* Game design document

### Week 2 (7/13 - 7/19/2015) - _finishing a playable build_
* GDC
* Paper prototyping
* Choose core Mechanics

*snapshot of the basic design
 

### Week 3 (7/20 - 7/26/2015)

* Basic code of first level
* Level design -- playtest often!!
* Save user data 

### Week 4 (7/27 - 8/2/2015) - _finishing core gameplay_
* Create basic level
* Start Menu
* Game over
* Finish Menu
* Polish Animation - Sound effects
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