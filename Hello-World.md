# Create Game Class
To make a game in Ineffable Engine you first need to create a java class that implements the GameMode class. First, create your java class in com.hakavo with whatever name you want. Lets say you named it HelloWorld.

Next you'll want to make it extend GameMode. To do this you can add `implements GameMode` after your class's name. Now it should look something like this:

`public void HelloWorld implements GameMode {`

`}`


***

# Adding Your GameMode to the Engine

Great! Now you have to change something in the Game class. Open it and where it is written `engine.gameMode = new TestGameMode();` replace `TestGameMode()` with `HelloWorld()`.

Now if we run the project we get a black window. That is good because we didn't put anything in our class so everything works just fine.


***

# The program

Now that we initialized our GameMode we can finally make the HelloWorld program.

To do that we will make a TextRenderer object.

THIS TUTORIAL STOPS HERE FOR NOW XD