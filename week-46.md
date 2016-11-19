This time around i want to strive to learn how to reduce memory strain on the game to run it more smoothly, which is major as a developer to create a small app which doesnt take a lot of space. By choosing the alternative path, which is instantiate and destroy game-object, which will be re-creating every-object every time a game object is destroyed or i can move the object who lags behind to forefront. 


* Monday &Tuesday

Created a platformDestroyer, to find the location of platformdestructionpoint which is linked to the platform. Removes it after the platform is away from the camera. The tutorial recommend to use the object pooling to place the old platform to the new arrival position. 

Problem i have in Unity Script, is to know when and how to function the embedded position script on how to fully manually create my own solution. So i will work it more thoughtfully and create my own solution instead of copy out of someone else.

* Wednesday
I have hard time following on about object pooling but i manage to pull it off on how the developer thought it out, by making 7 object at the beginning and set them to inactive and add them into an array or list,then from the platform generator call on the GetPooledfunction, to return the closes poolObject 

* Thurseday 
this time around i speed up my work with having two computer online, so i can work simultaneous on both my work and the tutorial guide. So far i have learn on how everythings work out and start to implement my own self idea into the script. Obviously i still need to follow the guide, but i start to focusing more on how to debugging and understanding the code. 


"UPDATED" have watch all the tutorials from Death collision, restart the game and collecting coins. I have done this from my past project, which i have overall experience on how to create, Right now i need to teach myself on how to make 
Parallax background, Swipe function and Rope, then my game will almost be completed with more polishing.  


"Updated" Paralax wasnt hard as i thought it would be, took a bit of code of a teacher, and made it to adapt to an endlessrunner, so now it doesnt really move parallax but all the 3 backgrounds following the player.

* Saturday

Created a score manager to handle the score and the highscore, by implementing score increase with time delta and round it out in whole number. When Score reach the milestone the highscore change to the score etc. nothing much difficulty than maybe redone my ui to look more appealing, since this is still a prototype