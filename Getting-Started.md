### Setting up the fog

1. Create a new blueprint class inheriting from `GlobalVisionManager`

![image](https://github.com/HeyZoos/OpenRTSVision/assets/9408481/de80b971-8cc9-48da-acbb-90b98383b2da)

2. Add this blueprint to the scene. This class is responsible for drawing to the fog and mist canvas render targets which creates the fog of war visuals. The plugin comes with some default render targets (both `2048x2048`), you can use your own but be mindful of scaling (mentioned later in the guide).

![image](https://github.com/HeyZoos/OpenRTSVision/assets/9408481/53c2f91c-8aec-433e-95ee-b3ef24bc31b1)

3. Go to modeling mode (`Shift+F5`)

![image](https://github.com/HeyZoos/OpenRTSVision/assets/9408481/238f6d82-0db3-4cfd-9131-fd453c68b34d)

4. Create a `Rectangle` sized `8192x8192` and set its material to `M_Fog`

![image](https://github.com/HeyZoos/OpenRTSVision/assets/9408481/b6e880ca-2729-4cc1-9ff5-a19277b5301a)

**It's important to keep the size of the fog actor some multiple of the canvas render texture. In my case, I created a fog object with a size of `8192x8192`, which is 4x the size of the canvas render textures included with the plugin (`2048 x 2048`). This lets me use a `Scaling` value of `0.25` on the `GlobalVisionManager` and have things be drawn exactly where they are in world space.**

5. Move the rectangle to an `X, Y` location **half its size**. (For a rectangle of size `8192x8192` that means moving it to a world coordinate of `4096x4096`) This is set the lower left corner at the world origin.

![image](https://github.com/HeyZoos/OpenRTSVision/assets/9408481/9ba4ec72-9467-42a5-b4b9-75d264e51fc6)

### Setting up the actors

1. Add a `VisionManager` component to the actor blueprint you wish to provide vision with.

2. Add at least one of the `VisionBase` components, these are different line of sight implementations. For example, I've added two components:
- `VisionCone`
- `VisionCircle`

`VisionCone` is a line of sight component that is affected by sight blockers. `VisionCircle` is a a simple circle of vision around the actor that is not affected by sight blockers. The `VisionManager` is responsible for collecting the results of both of these components and providing it to the `GlobalVisionManager` to draw with. 

![image](https://github.com/HeyZoos/OpenRTSVision/assets/9408481/561d4a0e-5d9e-49c1-9b93-e5da210a8039)

You should now have some sight!
