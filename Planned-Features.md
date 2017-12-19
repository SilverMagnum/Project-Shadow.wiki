# Planned Features

## 1. Reimplement the menu system
### The main subfeature will be a level editor.
    This feature will allow the creation of various test rooms.
    Ideally, this will allow some dynamic level design.
    (By which I mean, it'll be easy for either of us to make levels and test them.)
    If there is ever random level generation, this will be the way it will interface with the game.

## 2. Create a simple feature test room

### Player spawn
_This will be an invisible point where the player first appears._
### Guards
**Guard functionality will be its own major feature.**
### Walls
_Standard block that prevents the player from leaving the arena._
_It might be important to merge these blocks later.
### Pillars
_A singular wall which will be important for lighting._
_These will be the initial/main way to hide._
### Torches
_This will be the initial/main light source of the game._

## 3. Giraffics
    Player Models, Guard Models, Animations, Textures, and anything else we'll need.

## 4. Guards and Relevant Mechanics

### Player Detection
_Guards can detect players depending on the direction they're facing._
_They'll also be able to detect players within a small space all around them (no bumping them)._
### Standing Patrol
_Guards will stand in place and never move._
### Turning patrol
_Guards will rotate in position (to check down two different hallways for example)._
### Walking patrol
_Guards will follow a path that can be set._
_When they reach the end of their path, they'll either turn 180 degrees clockwise or counter-closewise._
_If the path turns, guards will only turn towards the next part of the path._
_If the path loops, guards will never walk backwards along a path._
### Dynamic patrol (FUTURE)
_Guards will stop at various set points and do a turning patrol before returning to a walking patrol._
_Guards could also do a standing patrol before going into a "rest mode" where they leave their post._
### Chase the player
_Guards that detect the player will chase after them._
_Their line of sight may be extended to a much greater length._
### Breaking line of sight
_If there's a shadow in the line of sight of the player and the guard, line of sight is broken._
_(Players can hide in pockets with shadows.)_
_(Players can also run through shadows to confuse guards in pursuit.)_
_If line of sight is broken, guards will pursue to where they last saw the player before returning to a patrol._

## 5. Combat

### Engaging in combat
_Players can choose to fight pursuing guards or attack them from the front._
_Single guards will be like minibosses and be hard to take down 1 on 1._
_It will get significantly harder to fight multiple guards._
_If the player doesn't dodge well, they can go down in a few hits._
_Guards will take many hits to take down._
### Stealth kills
_Players can attack guards from behind to critically strike them._
_This can one shot enemies, but some may only take extra damage before switching to attack mode._
### Combat Rolls
_To make combat hard but fair, players will be able to dodge attacks, forcing them to move, but giving them invincibility frames._