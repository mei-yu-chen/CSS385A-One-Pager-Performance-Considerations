# CSS385A-One-Pager-Performance-Considerations
 3 sources of performance concerns
1. Too many gane object in the scene(FPS)
Concern: The game can slow down when there are too many platforms, collectible objects, or enemies on the screen.
Strategy: Don't creating new objects, reuse the existing ones.
My Game: I can reuse collected objects instead of generating new ones each time, making the game run smoother.

2. Too Many Collision Checks(CPU)
Concern: If checking collisions for every object, it will slows down the game. 
Strategy: Only check ground platforms and ignore other unimportant objects to reduce the game load.
My Game: Currently only checks all platforms, but in the future, will only check ground platforms and ignore other unimportant objects.

3. Too many Photo (GPU, memory)
Concern: if there are many images on the screen, the game may lag.
Strategy: Try to use the same image. For example, only use one object on the platform. Or merge multiple small images into one/ use smaller images and put it together.

Summary: My 2D platforming game uses methods like "reusing objects," "checking only important collisions," and "merging images" to keep the game smooth. This way, even with many platforms or collectible items in the scene, the game won't slow down/lag, making it more comfortable for players.
