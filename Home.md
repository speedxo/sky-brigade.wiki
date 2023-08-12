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

Comparing an ECS to a MVC system is a little unfair, but I tried to factor in an MVC system after reading how MVCs are finding use as good architectures for realtime medical equipment, which should become apparent once we break down what makes an MVC so special.

### Model-View-Controller
The MVC system is split into 3 distinct components, each of which does one part required for functionality:
1. Model: Represents the data and logic of the game. It manages data, rules, and interaction with the game’s core systems.

2. View: Represents the visual representation of the game’s user interface. It “renders” data from the Model and receives user input

3. Controller: Handles user input, translates it into actions, and updates the Model accordingly. It acts as an intermediary between the Model and View.
>For traditional interfacing applications this system works perfectly as the controller allows for granular control of data, perfect for validation or simplification through forced aggregation, however, the added complexity from a 3rd component makes impractical to be writing games with.

Hence, i introduce the de facto winning paradigm for game engines, the
### Entity Component system
This inherently segregated system has several characteristics brought on by it’s abstract separation of functionality into components, which can access, manipulate, create and share information as well as functionality, this is then encapsulated by the broader entity which contains any number of components, as well as other entities- and herein lies the power of this system, it is a parent child hierarchical order independent tree system, let’s go over the benefits that crown this system king.