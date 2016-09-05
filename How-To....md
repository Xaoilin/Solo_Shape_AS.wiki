# How To Create A New Shape

Updated 02/09/2016

1. Download transparent image and save in android/assets/data/shapes/other/example.png
2. Add the shape as a Texture in AssetLoader.java and dispose of it at the bottom of the class
3. Create a new java class for your shape in com.xaoilin.GameObjects and edit the vertices appropriately
4. Go to LevelFiles.java and add a comment for your new shape under //TYPE
5. Go to Shapes.java and add an ArrayList for your new shape + initialise
6. In Shapes.java for the readLevel() method add your shape to the Shortcut() method
7. Edit the Shortcut() method to include an argument for your shape and a case too
8. Add your shape to the reset method in Shape.java
9. Go to Helper.java and create a method for drawing your shape there including drawing the Texture
10. Go to Continue Class and add the shapes method to flashRed() and resetShape();

# How To Create A New Level

Updated 05/09/2016

1. Tier X LevelFiles class - add a case in file() and create a method
2. LevelFiles class - update maxLevel variable
3. Memory class - starsAchieved() update tier max level
4. Assets/data/text_files/LevelTarget.txt update (on desktop it's in Desktop Assets folder)
5. Tier X CheckWin class - add a case in checklevel() and create a method