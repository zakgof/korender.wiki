Korender supports multipass rendering, where all the passes except the last one are rendered to screen-side textures, and the last pass is rendered to screen. Shaders can access the color and depth buffer from the previous pass from the uniforms:
````glsl
uniform sampler2D filterColorTexture;
uniform sampler2D filterDepthTexture;
````

Use `Pass` declaration in `Frame` context to define rendering passes:
````kotlin
Frame {
    Pass {
        Renderable(...)
        Renderable(...)
    }
    Pass {
        Screen(...)
        Renderable(...)
        Renderable(...)
    }
}
````
`Screen` renderable with a custom shader can be used in subsequent passes to implement a screen space filter, see [Filter Example](https://github.com/zakgof/korender/blob/main/korender-framework/examples/src/commonMain/kotlin/FilterExample.kt)


