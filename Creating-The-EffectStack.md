I want a semi automated system that can manage a ordered list of shaders, but managing a shader and subsequent multiple frame buffers with multiple textures per buffer would be really tedious, so my idea it to have an effect class to encapsulate a single fragment shader method with an optional uniform buffer, this will serve the function of a unified data block for every stage in the effect stack.

***
> I want to emphasis the code here is what is needed for a minimal functionality test of the system to get a feel for how everything works and can be improved, everything here is subject to change, presumably over the next week as this is high priority.
***

### What is an [`Effect`](https://github.com/speedxo/sky-brigade/blob/9c40d4b3bae040519ea3a6e5d04d51259cb51cd4/SkyBrigade.Engine/Rendering/Effects/Effect.cs)
Each effect should hold a reference to a [`UniformBufferObject`](https://github.com/speedxo/sky-brigade/blob/9c40d4b3bae040519ea3a6e5d04d51259cb51cd4/SkyBrigade.Engine/OpenGL/UniformBufferObject.cs), as well as the source code of the single fragment method; The method should be of type vec4 and have a parameter taking in a reference type (struct) called ShaderData what will provide the according samplers for each layer of the engines underlying deferred renderer, as well as the summed fragment output of each previous stage. 
> We should remember that since we are targeting OpenGL4.1 we cannot use bindings to access uniform buffers in our shaders.

## The `EffectStack`
This will contain a linked list, as well as serve the function compiling the final shader that will be executed, as well as error handling and automatic code generation, this will simply be done with basic string interpolation as I do not want to overcomplicate the system. 

**Let us begin.**

The [`Effect`](https://github.com/speedxo/sky-brigade/blob/9c40d4b3bae040519ea3a6e5d04d51259cb51cd4/SkyBrigade.Engine/Rendering/Effects/Effect.cs) class needs to be able to store the shader source, as well as being able to return the shader's uniform block name, and nothing more. This class is for data structure, and not much more.
```C#
public class Effect
{
    protected string Source { get; init; }
    public string UniformBlockName { get; protected init; }

    public Effect(string source);

    public virtual string GetReadyShaderCode(int index);

    protected virtual string GetUniformBlockName();
}
```
Another import problem is how to transfer data between shaders; for this I have a ShaderData structure that is globally defined in the shader, and each shader stage returns a new instance of the ShaderData, here is its implementation:
```GLSL
struct ShaderData {
    vec4 FragColor;
};

in vec2 texCoords;
uniform sampler2D uAlbedo;
```

Now lets get to the real tea, the `EffectStack` class
----------------------------

> This is my first draft of this system, and I just wanted to get thing working, so the implantation lacks any real advanced error checking, handling or uniform buffer support, however it generates a working shader, lets take a look.

```C#
public class EffectStack : Entity
{
    public LinkedList<Effect> Effects { get; private init; }

    public UniformBufferManager BufferManager { get; private init; }
    public ShaderComponent Shader { get; private init; }

    [Pure]
    private static string finalFragmentMethod(int finalIndex);
    private static readonly shaderStageData;
    
    public EffectStack(params Effect[] effects);

    [Pure]
    protected virtual string GetVertexSource();


    protected virtual string GenerateShader();
}
```

The class is really nothing impressive, however I would like to bring attention to the `GenerateShader` method
```C#
protected virtual string GenerateShader();
{
    StringBuilder sb = new StringBuilder();

    sb.AppendLine("#version 410 core"); // Shader version
    sb.AppendLine(shaderStageData);

    for (int i = 0; i < Effects.Count; i++)
        sb.AppendLine(Effects.ElementAt(i).GetReadyShaderCode(i));

    sb.AppendLine(finalFragmentMethod(Effects.Count - 1));
    return sb.ToString();
}
```
This method aggregates all the effects as well as the supporting GLSL code required to have a functioning shader; the shader entry point is defined in the `finalFragmentMethod` method, which generates a main method as well as making the call to all the shader stages in the correct order, here is one example of a simple two-stage effect stack's corresponding entry point:
```GLSL
out vec4 FinalFragColor;

void main()
{
    FinalFragColor = ShaderStage_1(ShaderStage_0(ShaderData(texture(uAlbedo, texCoords)))).FragColor;
}
```
> Once again, next time I take my Ritalin I will put some effort into refactoring all this code, this is the first time I have implemented something of the likes and even in this primitive error prone form I am happy with the results, because it works, not too bad for a free hour over the weekend.

### Notes
We use a static vertex shader for the program, which for now is alright but eventually I want to expand and add support as it is very primitive and fixed.
```GLSL
#version 410 core

layout (location = 0) in vec3 vPos;
layout (location = 1) in vec3 vNorm;
layout (location = 2) in vec2 vTexCoords;

uniform mat4 uView;
uniform mat4 uProjection;
uniform mat4 uModel;

out vec2 texCoords;

void main()
{
    texCoords = vTexCoords;

    //Multiplying our uniform with the vertex position, the multiplication order here does matter.
    gl_Position = uProjection * uView * uModel * vec4(vPos, 1.0);
}
```