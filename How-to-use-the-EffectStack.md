# The EffectStack

The EffectStack system is Horizon's answer to having a simple and easy to use post processing pipeline. The effect stack follows the topology of a traditional post processing pipeline, however since each individual stage is actually part of the same shader, performance is excellent!

## What is an Effect?
The Effect class simply encapsulates a stage of the post processing pipeline, your custom effect should inherit the effect class and provide the base constructor with a shader. The Effect class provides two mandatory abstract functions, `Update(float dt)` which is called every frame and `UpdateBuffer(in UniformBuffer buffer)` which is called when you set the flag RequiresUpdate to true, this is provided for optimisation purposes. 

Furthermore, you are required to provide a struct that follows the same layout as your shaders uniform buffer object.

### Lets look at how the GLSL side works
Each shader is required to provide a method of type ShaderData named ShaderStage, with a parameter of type ShaderData, this is because each shader stage is given the data from the previous stage. This will become more robust as the system matures, it is a high priority to implement custom data transfer structs for passing more data between stages, however in the meantime you can define global variables in your first stage, which each subsequent stage will be able to access.

Here is what you have accessible by default:
```GLSL
struct ShaderData {
    vec4 FragColor;
    vec4 DepthComponent;
};

in vec2 texCoords;

uniform sampler2D uAlbedo;
uniform sampler2D uDepth;
```

You now understand the basics of Horizon's EffectStack system, here is an example of an effect to flash the red channel:

```C#
internal class FlashingEffect : Effect
{
    // A struct matching the shaders UBO.
    private struct FlashingStage
    {
        public float FlashingStage_iTime { get; set; }
    } private FlashingStage data = default;

    // Providing shader source through the constructor.
    public FlashingEffect() :
        base(File.ReadAllText("Assets/DemoEffectStack/stage0.frag"))
    {
    }

    // Here we keep track of how much time has passed.
    public override void Update(float dt)
    {
        data.FlashingStage_iTime += dt;
        RequiresUpdate = true;
    }

    // here we uplaod the data.
    public override void UpdateBuffer(in UniformBufferObject bufferObject)
    {
        bufferObject.BufferSingleData(data);
    }
}
```

And the complementary GLSL:
```GLSL
layout(std140) uniform FlashingStage
{
    float FlashingStage_iTime;
};

ShaderData ShaderStage(ShaderData data)
{
    return ShaderData(data.FragColor * vec4(abs(sin(FlashingStage_iTime * 10.0f) * 2.0f), 1.0f, 1.0f, 1.0f), data.DepthComponent);
}
```

In order to add the effect to your scene post processing stack, you override the `GeneratePostProccessingEffects()` method, and return an ordered array of your effects:
```C#
/* The reason i opted to have an overidable method is for safety, while its
 * not in the slightest ellegant, what it is is foolproof and simple.     */
protected override Effect[] GeneratePostProccessingEffects()
{
    return new[] {  new FlashingEffect() }; 
}
```