Welcome to the sky-brigade wiki!

This will serve as the documentation for the game engine and subsequent game so anyone sane can familiarise themselves with the logic and problem solving of someone who isn’t, expressed through 'code'.

# Prologue
Writing a game and writing a game _engine_ are two very distinct, very unique sets of challenges, and in my opinion, the best way to make better games, is to have a more involved in depth understanding of what a game engine has to do, as well as the true processes going behind every method.

# The Actual Prologue
For this we need some metaphors, follow the subsequent instructions to a tee: imagine you’re a game engine- then have an identity crisis.

>_(come back when your tears slow enough to be able to read again)_

>"Once more, the query resounds: what defines you? As those words land, you apprehend the profound intent beneath. But now, their impact differs, unearthing a truth that was previously concealed. They're no longer aimed at a mere label; instead, they delicately uncover the very essence of your being. A skipped heartbeat accompanies the revelation—a moment of understanding who you've transformed into, what you've become. Amidst a cacophony of thoughts, your mind struggles to grasp a single idea, drowning in the sea of a million other, louder thoughts. And then, clarity emerges: you're both the architect and the creation, the foundational core of a game project—the root node from which it all burgeons." - gpt-3.5-turbo

You might be very confused as to what point i’m trying to make, i’m really just trying to force you to understand that a game engine isn’t a single _entity_ (pun intended) but an object aggregating all the systems required to collect and present the information required for the end user to write a game- In a way, the systems of a game engine can be compared to the biological systems within you, several distinct systems, some of which never interact or are aware of the others existence, but are absolutely necessary for a complex being. 

But how are these complex systems aggregated? Within game engines, the two de jure competing architectural paradigms are the 3 component Model-View-Controller system, and the bipartite Entity Component system, so let’s go over the higher level differences between the two.

>"Comparing ECS and MVC is like choosing between a constellation and a map: one crafts a galaxy of specialised stars, while the other charts a clear path through a known terrain."

<img src="https://github.com/speedxo/sky-brigade/blob/b13be18865bf2555e4030f1d91ef306688d3f5e6/VrekLang/_fb6e50d2-77c5-41cf-adae-f096c8e92b8c.jpeg" alt="you dont wanna know" width="400" />
<img src="https://github.com/speedxo/sky-brigade/blob/b13be18865bf2555e4030f1d91ef306688d3f5e6/VrekLang/_a28116a6-de2d-4b0d-b930-0de726c2410f.jpeg" alt="you dont wanna know" width="400" />
Comparing an ECS to a MVC system is a little unfair, but I tried to factor in an MVC system after reading how MVCs are finding use as good architectures for realtime interactive graphical medical equipment, which in essence are written worryingly similarly to games; however this will all become clear once we break down what makes an MVC so special.

### Model-View-Controller
The MVC system is split into 3 distinct components, each of which does one part required for functionality:
1. Model: Represents the data and logic of the game. It manages data, rules, and interaction with the game’s core systems.

2. View: Represents the visual representation of the game’s user interface. It “renders” data from the Model and receives user input

3. Controller: Handles user input, translates it into actions, and updates the Model accordingly. It sits between the Model and View, and facilitates a convenient intermediary to do error checking and management.

>For traditional interfacing applications this system works perfectly as the controller allows for granular control of data, perfect for validation or simplification through forced aggregation, however, the added complexity from a 3rd component makes impractical to be writing games with.

Hence, i introduce the de facto winning paradigm for game engines, the
### Entity-Component system
This inherently segregated system has several characteristics brought on by it’s abstract separation of functionality into components, which can access, manipulate, create and share information as well as functionality, this is then encapsulated by the broader entity which contains any number of components, as well as other entities- and herein lies the power of this system, it is a parent child hierarchical order independent tree system, let’s go over the benefits that crown this system king.

1. All components have access to their parent entity, this allows them to reference other components using the `Entity.GetComponent<T>()` generic.
2. Each entity can have precisely one of each component type, and each components can have a class attribute stipulating that their parent entity HAS to have a specific other component, or a runtime exception will be thrown.
3. To be a component, you simply need to implement the interface, however as an entity, you have access to an abstract Entity class which implements and adds higher level functionality to the `IEntity` interface, such as helper methods for adding and updating components automatically, however each function remains virtual.
4. Each component is instantiated at a time where there is a valid GL context, and all other game engine systems are loaded, so no runtime errors can occur.

Finally, lets go over the master class of the engine, the `GameManager`.

# The [`GameManager`](https://github.com/speedxo/sky-brigade/blob/9c40d4b3bae040519ea3a6e5d04d51259cb51cd4/SkyBrigade.Engine/GameManager.cs)
What makes the game manager class so special? Well, besides being the main class that allows for all the other systems to aggregate together and create a functional game engine, it itself is actually an entity (inherited from the Scene class, more on this later), and this allows for us to implement the other systems a game engine requires, such as a user input manager, or a content manager. Lets look at a high level overview of the class to understand is function:

```C#
public class GameManager : Scene
{
    // The content manager is currently primitive, compared to the other systems, but it works.
    public ContentManager ContentManager { get; private set; }
    // The scene manager inherits another class `InstanceManager` which uses types to manage an instance of each.
    public SceneManager SceneManager { get; private set; }
    // We will cover this later, but this is very handy.
    public Debugger Debugger { get; private set; }
    // Once again, this will be covered later.
    public InputManager InputManager { get; private set; }

    // The initialise method takes an instance of the value type 'GameInstanceParameters' which contains some basic information, such as the starting window size, window title, and initial game screen.
    public GameManager Initialize(GameInstanceParameters parameters)
    ...
}
```
>Note I am not using C#'s brilliant `init` access modifier as the objects we need to instantiate our engine are not ready at construction, which is done using lazy singleton initialisation.

## Lets break down each system in the 'GameManager'

### The [GameScreenManager](https://github.com/speedxo/sky-brigade/blob/9c40d4b3bae040519ea3a6e5d04d51259cb51cd4/SkyBrigade.Engine/GameScreenManager.cs)
>WIP
### The [ContentManager](https://github.com/speedxo/sky-brigade/blob/9c40d4b3bae040519ea3a6e5d04d51259cb51cd4/SkyBrigade.Engine/Content/ContentManager.cs)
>WIP
### The [InputManager](https://github.com/speedxo/sky-brigade/blob/9c40d4b3bae040519ea3a6e5d04d51259cb51cd4/SkyBrigade.Engine/Input/InputManager.cs)
>WIP
### The [Debugger](https://github.com/speedxo/sky-brigade/blob/9c40d4b3bae040519ea3a6e5d04d51259cb51cd4/SkyBrigade.Engine/Debugging/Debugger.cs)
>WIP