To improve rendering performance Korender supports `Renderable` and `Billboard` instancing (batching) - a technique when multiple objects are rendered within one call from a single GPU buffer.

### Instanced Renderables

To rendered multiple Renderables at once, add an `InstancedRenderables` declaration into a `Frame` (or `Pass`) context. Add the required number of `Instance`s with appropriate transforms:

````kotlin
Frame {
    InstancedRenderables(
        standardUniforms {
            colorTexture = texture("/sand.jpg")
        },
        id = "cubes",
        count = 3,
        mesh = cube(),
        static = true
    ) {
         Instance(transform = Transform().translate(Vec3(-2f, 0f, 0f)))
         Instance(transform = Transform().translate(Vec3( 1f, 1f, 0f)))
         Instance(transform = Transform().translate(Vec3( 2f, 0f, 0f)))        
    }
}
````
Make sure the number of instances does not exceed the declared `count` used to initialize the buffers. If the instances never change, apply the `static` flag - this will improve the performance by reading the instances and passing them to GPU only once. 
`InstancedRenderables` also requires a unique `id` for identification.

### Instanced Billboards

In a similar manner billboards can be instanced too:

````kotlin
InstancedBillboards(
    standardUniforms {
        colorTexture = texture("/splat.png")
    },
    id = "particles",
    count = 2,
    zSort = true
) {
     Instance(pos = Vec3(1f, 0f, 0f), scale = Vec2(2.0f, 2.0f), phi = 0f)
     Instance(pos = Vec3(1f, 0f, 0f), scale = Vec2(2.0f, 2.0f), phi = PI * 0.25f)
}
````
For each `Instance`, define position, scale and rotation of the billboard. The flag `zSort` should be enabled if the billboards have transparency to sort the instances back to front.