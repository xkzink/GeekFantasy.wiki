                                               #   Wiki of Geek Fantasy 
 
### 1. Enemy.cs 

**start()**               

Set the health of all the enemies to 10 update() Measure the distance between player and enemy. If the distance is smaller than 15, the enemy will move towards the figure. Detect the direction of the movement and change the appropriate animation. 
 
### 2. Player.cs 

**start()** 

Set the life value of the figure. Find all the enemy game_objects and save them in an Array. 

**update()** 

If ”space” is pressed, then the player will call the attack(). Then the script will measure the distance between figure and every enemy. If the distance <2.2, the life will decrease by 2 and the figure will be bounced off. When the figure is being bouncing, we set the variable to false and the player cannot move the figure. Meanwhile, we will call hitself() to detect if the figure is bouncing to other collider. If so, the we will stop bouncing and enable the movement. 

**hitself()** 

Use a Ray to detect if the figure is moving to other colliders. Return a bool value. 

**attack()** 

Instantiate the bullet (which is actually a book) and shoot it. It will detroy in 1s. 
 
### 3. UIManager.cs 

**start()**  

Initiate necessary variable. 

**update()** 

Update the health for the Slider. Level up the figure when the score is enough.   Update an show the attack number of the figure. 
 
### 4. Bullet.cs 

**update()** 

Move the bullet’s instance to the direction of figure. 

**OnTriggerEnter2D()** 

Judge which enemy the bullet touches. Decrease the health for that enemy. If The figure kill the enemy and then get the bonus. 
 
### 5. NPC.cs

**start()** 

Add all the NPCs to a list.  
 
**update()** 

If it is the first time that we talk with the professor, then the professor will give us some Instructions and bonus. If it is the second time, then the professor will say something trivial. 

### 6. Gamemange.cs 

**pause() ** 

Pause the game and active the menu 

**unpause()** 

Continue the game and hide the menu 

**Continue()** 

Call the unpause() 

**Stop() ** 

Call the pause() 

**ViewControl() **

Pause the game and active the control panel 

**UnViewControl()**   

Hide the control menu and continue the game 8. IntroManager.cs Functions Intro()  Active the intro menu and pause the game 
**Unintro() **

Inactive the intro menu and continue the game 
 