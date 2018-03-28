# **Set-up**

In order to contribute to this project you need to download Unity version 2017.3.0 and set it up through GitHub desktop to push and pull from the repository.

[Unity Archive](https://unity3d.com/get-unity/download/archive) (to download correct version)

[GitHub Desktop](https://desktop.github.com/)

## **In Unity**

Once you have the repository set for use in Unity, you can find all scripts within the _Scripts_ folder, this is a sub-folder of the _Assets_ folder. To find this you must have the _Project_ window open, this window should automatically open with the project, and should default to the bottom of the screen.

Within the _Assets_ folder there are several sub-folders that the scripts are in. All scripts in this project are written in C#.

### **Interaction Scripts**

All scripts that deal with how the player interacts with game objects (excluding enemy sprites) are in the _Interaction_ sub-folder. Within this folder there is another folder named _LVL2_ that contains Scripts that are specific to the games second level. Each unique object interaction requires its own script.

Many of these scripts contain public variables which allows you to set the values for each instance of the script (every object the script is attached to has its own instance of the script). You can set these values within Unity itself by clicking on the object that has the script's component attached to it, and simply typing in the value in inspector window that pops up to the right (by default).

**Scripts Within Interaction Folder:**

There are numerous interaction scripts in the _Interaction_ folder.

**Player_Interact.cs** - This is the principal interaction script. It checks when the player enters into range of a collider that is set as a trigger. If the object that contains the collider is tagged as an interactable object that requires a button press then the script checks for if the 'e' key is pressed while within the collider. If it is, it calls a function within the interaction script for the object called _RunInteraction_, by sending a message to that object. Some objects have specific tags that run an interaction on entering their collider, which is provided for within this function. Attached to the player sprite.

**Chest_Interact.cs, Door_Interact.cs** - These scripts handle interaction with chests and doors respectively. They have a single function, _RunInteraction_, that activates when the player presses 'e' within their trigger collider. This opens the chest or door. Chests open and put a message on the screen telling the player they receive money, Doors open and reveal the room that is beyond them. Attached to chests and doors respectively.

**Interact_Text.cs** - This script places text in the upper left corner of the screen when an the player enters the trigger collider of an interactable object this script is attached to. The text is a public variable and may be changed in Unity for each object. Attached to interactable objects.

**Treasure_pickup.cs** - This script removes treasure from the screen when the player walks over it, and pushes a message to the screen telling the player how much gold they gained. This message can be set within Unity for individual items. Attached to treasure that can be picked up by walking over.

**Platino_Candles.cs** - Each level has 3 white candles around the map, the player may interact with all of them using 'e' and receives a different message for each subsequent one interacted with. After all have been interacted with, a secret passage opens somewhere on the level that allows the player to see Platino (a special non-enemy sprite). Attached to the player sprite.

**lvl1_Puzzle_Interactions.cs** - Handles the puzzle on level one. If the player presses 'e' (the interaction button), while in range of the puzzle it performs an action based on the state of the puzzle. The puzzle either progresses toward being solved or resets. Once the puzzle is solved, the puzzle objects are destroyed so that the player cannot interact with them anymore and a treasure room is revealed by deleting the walls and overlays blocking it. Attached to the player sprite.

**lvl1_puzzle_tip.cs** - Allows the player to press 'e' on a nearby book, bringing up a text box on screen that gives the player a tip for solving the puzzle, pressing 'enter' (the return key) removes the text box. Attached to the tip_book game object in the puzzle room.

**Pickup_key.cs** - the player may pick up the key that is dropped when the level 1 boss dies, thus allowing them to open the door to level 2. Sets _has_lvl1_key_ variable to true within the _Player_Interact.cs_ script that is attached to the player. Attached to the key game object.

**Unlock_Door_lvl1.cs** - changes the door to level one from a locked door game object to a regular door, will only unlock if _has_lvl1_key variable_ in _Player_Interact.cs_ script is true. Attached to the locked door to lvl 2.

**Transition.cs** - handles transition between levels when the door to level 2 is unlocked and then interacted with. Attached to the door to level 2.

**Scripts Within LVL2 Sub-Folder:**

**Double_Door_Interact.cs** - links two door objects together, so that when one is opened they both open. Done via variables that are set within Unity for each pair of doors. Attached to the doors that are interactable.

**Platino_Speech.cs** - when player enters trigger collider on platino sprite, enables text box for his monologue. Contains _Disapper()_ function that is called in _TextBoxManager.cs_ that sets the platino sprite to inactive. Attached to platino sprites.

**Puzzle_Lvl2.cs** - Functions as the _lvl1_Puzzle_Interactions.cs_ script, except does not require the player to press the interaction button. Instead activates when the player enters the trigger collider of the puzzle objects, by stepping on them. Attached to the player sprite on level 2.

**Secret_Passage_Lvl2.cs** - Allows the player to press the interaction button on a specific book shelf on lvl 2 to open a secret passage that bypass much of the level.

**TextBoxManager.cs** - Handles the text boxes for platino monologues. When player triggers _Platino_Speech.cs_, _EnableText()_ is called in _TextBoxManager_, that forces the player to stop moving until the text box disappears. 

### **Enemy Scripts**
These are all the enemy scripts currently available. The Script gives the enemy unique properties and interacts with the game world such as player and world items.

**Emeny_movement.cs**- General Movement for enemies.

**takeDamage(int amount)**-Function changes the health of the enemy by the amount sent in.
 death()-Called when you want to destroy the game object.

**OnCollisionEnter2D(Collision2D coll)**- when entering a collision with another game object, the unity engine will send over the collider of the object you hit. Using this line of code if(coll.gameObject.tag == "Player") we are checking to see if we hit the player. We can write functions that handles what to do when we first hit a game object.
 
**OnCollisionStay2D(Collision2D coll)**- Similar to OnCollisionEnter2D this function deals with what to do when we are continuously touching the game object.

**OnCollisionExit2D(Collision2D coll)**- handle what to do as soon as we stop touching the game object send in.

**MoveEnemy()**-This function moves the enemy towards if he's 2 units away and stops chasing the player if he reaches 4.5 units away.

**onAggro**-This function only turns on the aggro of the enemy.
 
**attack()**-Starts the attack sequence. After 2 secs of changing to a darker shade of red, the enemy sends damage to the player. At 3 secs changes back to default color.

**colorChange()**-changes to color to a shade of red

**colorChange()**- changes color back to original 

**LVL1Boss.cs** The script is the similar to "Emeny_movement.cs". what was changed was the instead of moving towards the player, the boss will charge up his attack and dash at the player's last recorded location. After he's done dashing there's a cooldown of 4 secs before he can dash again. 