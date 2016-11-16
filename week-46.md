This time around i want to strive to learn how to reduce memory strain on the game to run it more smoothly, which is major as a developer to create a small app which doesnt take a lot of space. By choosing the alternative path, which is instantiate and destroy game-object, which will be re-creating every-object every time a game object is destroyed or i can move the object who lags behind to forefront. 


* Monday &Tuesday

Created a platformDestroyer, to find the location of platformdestructionpoint which is linked to the platform. Removes it after the platform is away from the camera. The tutorial recommend to use the object pooling to place the old platform to the new arrival position. 

Problem i have in Unity Script, is to know when and how to function the embedded position script on how to fully manually create my own solution. So i will work it more thoughtfully and create my own solution instead of copy out of someone else.


* Wednesday
I have hard time following on about object pooling but i manage to pull it off on how the developer thought it out, by making 7 object at the beginning and set them to inactive and add them into an array or list,then from the platform generator call on the GetPooledfunction, to return the closes poolObject 