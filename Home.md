Welcome to the bomberman_omega wiki!
# T4G2 Bomberman_Omega Wiki

## Team and Title Details

![Bomberman](wiki/bomberman.jpg)

1. Sharon Chai Xin Yi 100077554
2. Gabriel Richard Chia Wei Charn 100077334
3. Keith Bryan Ling Song Sheng 100073756
4. Chong Juang Yi 4333853
5. Damon Koo Ka Poh 100076771

**Title of the game:** Bomberman_Omega


## Overview of the gameplay

Bomberman Omega is a web game made based on JavaScript language. It is a 2D single player survival game where the player is placed in a space with multiple enemies spawned. The player will have to survive by avoiding collision with enemies and eliminate them through detonating bombs. The targeted platform for this game is PC. The audio style for this game is similar to the video games dated back in 1980s and 1990s.

## Game screens and flow
![](wiki/screenshots/Game_Screen_And_Flow.png)
This is how the flow of the game works. The player is first greeted by the game with the splash screen. Players start the game by pressing any of the control keys that are shown in the instructions at the bottom of the screen. Then, when players lose their lives, the Game Over screen will show. To restart the game, players are prompt to press Enter key to restart.

## User Interface
### Splash Screen
![](wiki/screenshots/splashscreen.png)
This is the starting screen the player will see. A set of instructions is shown at the bottom to guide the player on how to play the game. On the top left corner of the screen will show the amount of enemies and life remaining.

### Enemies with simple AI
![](wiki/screenshots/chasing.png)
When the player starts moving and gets within the the range of the enemies, they will chase him.

### Plant the bomb
![](wiki/screenshots/bomb.png)
By pressing the SPACEBAR or 'J', the player will plant the bomb at its current position awaiting for close enemies.

### Detonate the bomb
![](wiki/screenshots/detonate.png)
By pressing on 'C' or 'K', the player will be able to detonate the bomb - killing the enemies within the radius of the bomb.

### Player life
![](wiki/screenshots/bigger.png)
If the player gets hit by the enemies, the life count will decrease and the player size will increase.

### Game Over
![](wiki/screenshots/gameover.png)
Once the player lost all 3 lives, the highest level reached will be displayed.

## Gameplay
The rules of the game is player can use WASD or arrow keys to move their avatar around the map. Then, player can press SPACEBAR or J keys to plant the bomb, to detonate the bomb player can press C or K keys. Next, in order to move to the next level, player need to destroy or eliminate all the enemies. Besides, if player run over enemies, they will get suffer losing one life, or they will also lost their life, if they touched the bomb that they detonates. Secondly, what would be needed for the game is obstacle, power up items and different type of enemies, other than that, we will also need to improve design of games by changing the UI of games with adding proper image of enemies and avatar. Finally, we also want to implements more music for player to choose or they could mute the game. In addition, we also want to add in the effect or different background when player life is less than three, just to remind player that, they are running out of life.

## Assets
* bomb.js //Creates the bomb and how the bomb will function
* bomber.js //Create the player and what the player can do
* cloud.js //Creates cloud effect in the background of the game
* enemy.js //Creates enemies and the mechanics of the enemy
* engine.js //Puts together all the mechanics of the game to co-function together (back-end)
* explosion.js //Creates the explosion radius and effect from the bomb
* index.html //The main file the browser will open which links to all the other files needed for the game to work
* libraries
   * p5.dom.js //Contains a list of built-in functions to be used in the creation of the game
   * p5.js //Contains a list of built-in functions to be used in the creation of the game
   * p5.sound.js //Contains a list of built-in sound functions to be used in the creation of the game

* res //External resources to contribute to the design of the game
   * fonts
      * ArchivoBlack.otf
   * images
      * explosion.png
   * music
      * bomberman.mp3
      * explode.mp3
* styles
   * style.css //A list of CSS codes to design the interface design (front-end) of the game

## List of Functional Issues

1. Enemy spawn on player - when it finish a level and proceed to the next level, it will have some chance that enemy spawn on the centre which is the spawn position of bomber. This cause the bomber to lose a life when the next level start.

2. The level number is not at the right position - At the Game over screen, it the word GAME OVER, Your reach level 1, the number of level is not at the right position.

![](wiki/screenshots/gameoverlevelproblem.png)

3.Resolution - The size of the game screen have some problem on different resolution of monitor screen.

![](wiki/screenshots/resolutionproblem.png)
![](wiki/screenshots/resolutionproblem2.png)

