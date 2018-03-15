Welcome to the bomberman_omega wiki!
# T4G2 Bomberman_Omega Wiki
## Team and Title Details
1. Sharon Chai Xin Yi 100077554
2. Gabriel Richard Chia Wei Charn 100077334
3. Keith Bryan Ling Song Sheng 100073756
4. Chong Juang Yi 4333853
5. Damon Koo Ka Poh 100076771

**Title of the game:** Bomberman_Omega

Bomberman Omega is a web game made based on JavaScript language. It is a 2D single player survival game where the player is placed in a space with multiple enemies spawned. The player will have to survive by avoiding collision with enemies and eliminate them through detonating bombs. The targeted platform for this game is PC. The audio style for this game is similar to the video games dated back in 1980s and 1990s.
## Overview of the gameplay

## Game screens and flow
![Game Screen and Flow flowchart](wiki/screenshots/Game_Screen_And_Flow.png)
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

## Assets
* bomb.js
* bomber.js
* cloud.js
* enemy.js
* engine.js
* explosion.js
* index.html
* libraries
   * p5.dom.js
   * p5.js
   * p5.sound.js
* res
   * fonts
      * ArchivoBlack.otf
   * images
      * explosion.png
   * music
      * bomberman.mp3
      * explode.mp3
* styles
   * style.css
