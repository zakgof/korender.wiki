## Renderables basics

To render any objects, add their functional declarations into `Frame` context

Function `Renderable` has the following parameters:
- `materialModifiers` - define the surface material properties of a renderable
- `mesh` - defines the geometry of the object, basically mesh is an indexed list of vertices forming triangles
- `transform` - model space transformation of the object, such as scaling, rotation or positioning
- `transparent` - flag specifying if the object has any transparency

## Materials and material modifiers

Internally, material definition in Korender consists of:
- `shader` - small program running in GPU to render objects, which is defined by 
  - `vertex shader` - GPU code in GLSL language to process mesh vertices
  - `fragment shader` - GPU code in GLSL language to process rendered pixels (fragments)
  - `defs` - a set of flags what control shader options
  - `plugins` - customized chucks of code to be added to shaders
- `uniforms` - key-value pairs representing shaders' parameters

Each of the above material components can be modified by a `MaterialModifier`.

It's not necessary to write any GLSL shader code to use Korender, it's possible to use predefined shaders. For advanced use, developers can alter default shaders behaviors using shader plugins, or white their own shaders.

### Standart shader

By default Korender uses a predefined "standart" shader that supports a decent set of lighting and texturing options. Use the following convenience `MaterialModifier`s to set up a material using standart shader:

````kotlin
// Enable specific standart shader option:
options(StandardMaterialOption.NormalMap)

// Set standart shader uniforms:
standardUniforms {
    diffuse = 0.5f
    colorTexture = texture("/texture.png")
}
````

### Standart shader options and uniforms

| Uniform name   | Type               | Default value            | Description                                                                                                                           |
|----------------|--------------------|--------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| colorTexture   | TextureDeclaration | -                        | Color texture                                                                                                                         |
| color          | Color              | Color(1f,0.5f,0.5f,0.5f) | Fixed surface color. To enable fixed color, apply the `StandardMaterialOption.Color` option, otherwise `colorTexture` will be applied |
| ambient        | Float              | 0.3f                     | Ambient scattering weight                                                                                                              |
| diffuse        | Float              | 0.7f                     | Diffuse scattering weight                                                                                                             |
| specular       | Float              | 0.3f                     | Specular scattering weight                                                                                                             |
| specularPower  | Float              | 20.0f                    | Specular scattering power ratio                                                                                                       |
| normalTexture  | TextureDeclaration | -                        | Normal texture. To enable normal mapping, apply the `StandardMaterialOption.NormalMapping` option                                     |
| detailTexture  | TextureDeclaration | -                        | Detail texture. To enable detail mapping, apply the `StandardMaterialOption.Detail`                                                                                                            |
| detailScale    | Float              | 16.0f                    | Detail texture mapping scale                                                                                                          |
| detailRatio    | Float              | 0.3f                     | Detail texture weight                                                                                                                 |
| triplanarScale | Float              | 1.0f                     | Triplanar coordinate mapping scale                                                                                                    |

## Meshes

There are predefined helper functions for commons shapes:

- Cube: `cube(0.5f)`
- Sphere: `sphere(1.0f)`

- Screen quad - used for filters: `ScreenQuad`
- Height field: `heightField("id", 32, 32, 1.0f, heightFunc)`

- Load mesh from obj file (from classpath): `obj("/model.obj")`
    
It's also possible to generate custom meshes.