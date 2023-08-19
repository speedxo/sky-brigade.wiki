# Creating a 2D renderer for 2D games
I want this project to allow for both 2D and 3D games, and the easiest way to do such is to separate the rendering pipelines for 2D and 3D projects, however they can share the latter stages of the pipeline such as the post processing [EffectStack](https://github.com/speedxo/sky-brigade/wiki/How-to-use-the-EffectStack).

## What systems are required for rendering a 2D game?
While a lot of the game engine's existing systems can be reused, e.g. the input manager and content manager, a lot of systems will have to be reimagined; Thankfully when designing the rendering pipeline I decided to allow each Entity an/or Component to be able to draw itself within the engine, this functionality is not visible to the end user, as a 3D game object has a mesh renderer and a corresponding material, the actual code to render the mesh is handled within the mesh, this means that implementing a 2D sprite and subsequent tile map renderer is trivial. 

**Lets see what's actually required for some basic 2D rendering:**
1. A Sprite class which will contain a basic transformation component as well as a sprite renderer, however when designing high performance 2D applications, we find that we need a way to batch together sprite draw operation, as drawing many thousands of sprites has massive performance implications in the form of draw calls.
2. A SpriteBatch class which will have an array of Sprites it manages, its function will be to combine all the sprites into a single vertex and element buffer and draw all of its sprites in a single draw call.

>2D game engines often also provide a built in system for drawing tile maps as they are common in 2D games, so we need to support this.

3. A primitive tile class to encapsulate the function that a tile will need, such as the ability to have animations, as well as allowing advanced behaviour through inheriting the class.
4. A Tile Map Renderer to efficiently render the tiles, as well as updating them.
5. A 2D Game World class to actually encapsulate the 2D array of tiles, as well as allowing for interaction with other game systems.
6. A 2D Character Controller to allow for 2D movement within world space.

## So let's get into it!
Overall this seems like a really fun system to implement, with its own unique challenges, however just before I jump into the code, I think we should design the sprite architecture:

```C#

```