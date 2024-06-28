### Light
Korender currently supports single directional white light only.
Call `Light` in `Frame` context to set light direction. Always normalize the light direction vector:

````kotlin
Frame {
    Light(Vec3(1f, -1f, 1f).normalize())
    ...
````

### Projection
Korender supports orthographic and perspective projections.
Call `Projection` in `Frame` context to set the projection. The below example takes into account viewport sides ratio:

````kotlin
Frame {
    Projection(FrustumProjection(width = 3f * width / height, height = 3f, near = 10f, far = 10000f))
    ...
````
Default projection is `FrustumProjection(width = 5f * width / height, height = 5f, near = 10f, far = 1000f)`

### Camera
Korender supports orthographic and perspective projections.
Call `Camera` in `Frame` context to set the camera. The below example takes into account viewport sides ratio:

````kotlin
Frame {
    Camera(DefaultCamera(Vec3(-2.0f, 3f, 20f), -1.z, 1.y))
    ...
````
Default camera is `DefaultCamera(20.z, -1.z, 1.y)`