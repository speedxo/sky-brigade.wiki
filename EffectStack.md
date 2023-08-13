# The EffectStack
I want a semi automated system that can manage a ordered list of shaders, but managing a shader and subsequent multiple frame buffers with multiple textures per buffer would be really tedious, so my idea it to have an effect class to encapsulate a single fragment shader method with an optional uniform buffer, this will serve the function of a unified data block for every stage in the effect stack.

### The Effect
Each effect should hold a reference to a [`UniformBufferObject`](https://github.com/speedxo/sky-brigade/blob/9c40d4b3bae040519ea3a6e5d04d51259cb51cd4/SkyBrigade.Engine/OpenGL/UniformBufferObject.cs), as well as the source code of the single fragment method; The method should be of type vec4 and have a parameter taking in a reference type (struct) called ShaderStageData what will provide the according samplers for each layer of the engines underlying deferred renderer, as well as the summed fragment output of each previous stage. 
> We should remember that since we are targeting OpenGL4.1 we cannot use bindings to access uniform buffers in our shaders.

## The EffectStack
This will contain a linked list, as well as serve the function compiling the final shader that will be executed, as well as error handling and automatic code generation, this will simply be done with basic string interpolation as I do not want to overcomplicate the system. 

Let us begin.
------------------

