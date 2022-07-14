# Hero Selection Menu Scene
### Scene/Unity_Main_Scene

Add a basic background to the UI and set up a scene with buttons.
No functionality was added.

### Scene/Unity_Main_Scene_WithSaveOption

Add an ability to choose a hero with basic DB data. 
Add functionality to save scene preferences in "PlayerPrefs"

### Scene/MainMenu/MainMenuLoadNextScene 
Add background to the character card.
Small fix with character position. Was displayed with bad coordinates
Add sound effects when buttons are pressed.
Add new text font.

# Basic Scene (Main game scene)
### Scene/UnityBasicScene_1.1

Setup basic scene UI. Add pods, background, enemy health bar

### Scene/UnityBasicScene_1.2
Add background and pads change logic

### Scene/UnityBasicScene_1.3
Add background and pads change logic. Add an Index to allow change of a scene and pad's background image randomly.
Preparation to integrate an option, change the background every 10 enemies death (Will be deployed in the future steps).

### Scene/MainScene/MainSceneLoadGameFromDB
Add player spawn function - only player 0 has correct rigidbody and colider, scripts assigned. Need to do!!!
Add enemy spawn function with enemy 0 only for now. Same situation. Need to add all components to other prefabs
Add a small fix in player spawn coordinates.
Enemy animation is playing but get hit function is not working. Should be fixed soon.

###  Scene/MainScene/TestWithFix
Add a fix with enemy spawn(Removed duplicate spawn)
Add a fix to the player's collider and animation.
Add a fix to enemies, attached a health helper, and add an option to display HP.
Add a fix to gold text. Now it's displayed and gold prefab animation is running


