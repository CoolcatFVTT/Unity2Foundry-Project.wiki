# Exporter script
## Basic Usage
1. Add the _Exporter_ script to a camera in your scene.
2. Enter some desired image resolution.
3. Hit the "Export" button. This opens a file dialog asking your where to save the WebP image and its corresponding JSON data.

![image](https://user-images.githubusercontent.com/102434248/160590363-362afb28-4462-4037-bc7d-e1c539546abe.png)

## Patching an existing scene
1. Make sure **Grid settings** for your scene are set in FoundryVTT to those you want to use later. Check _"Grid Size"_, _"Image Dimensions"_ and _"Padding Percentage"_. _"Offset Background"_ needs to be zero. _"Grid Type"_ is recommended to be "Gridless".
2. Right click your scene in FoundryVTT and choose "Export Data". Save the JSON file just right next to your map image, using the same filename with _.json_ extension instead of _.webp_.
3. When you override map image with the _Exporter_ script, it will detect the existing scene. A backup of the original JSON (but not the image) will be created, just in case. Then the entire wall-data inside the JSON is replaced, while keeping everything else as it was.
4. Right click your scene in FoundryVTT again and choose "Import Data" and have it load the updated JSON.

## Stacking multiple building floors
The _Exporter_ script will only export wall-data from the Unity scene it is located in. Other open scenes will be rendered, but ignored for wall-data. Therefore, if you have multiple floors, it can make sense to split them into multiple Unity scenes while using Unity's _"Open Scene Additive"_ mechanism. 

Otherwise, if you _want_ to include wall-data from other floors, just have everything in the same scene. Possibly with some Root-GameObjects to organize and turn on/off quickly.

# Wall script
The _Wall_ script is used to define meta-data for the _Exporter_ script to find. Essentially your 3D wall line will be projected into 2D space and converted into its FoundryVTT equivalent.
There 3 different types of basic walls:
* **Wall**: Just a basic wall, nothing special. You will use this for most cases.
* **LightEffectBlocker**: Special wall that blocks only light sources, but nothing else. This is useful if you like to contain a particular FoundryVTT light effect into a room. Note that FoundryVTT doesn't seem to support walls of different types being placed exactly on top of each other. Therefore, if you use this for an open door, you may want to place this with a slight offset.
* **MovementBlocker**: What you would expect, blocks movement, but nothing else.

And then there are several wall types that use _"projection"_, which is a little extra data stored in the wall's JSON. When used with the [Unity2Foundry-Module](https://github.com/CoolcatFVTT/Unity2Foundry-Module) this will add dynamic walls at runtime, just in the right position to produce the correct vision cone. Still 2D and not perfect, but a lot better than static walls. Essentially there are two helper points at center height of the door opening (see screenshot) that are projected from the player's token position onto the regular wall at the top. You will want to use this whenever there is a narrow passage like a door, etc.
* **Door**: Well, a door :)
* **DoorSecret**: Same as door, except its tagged as secret in Foundry.
* **Window**: Like an always open door you can't walk through.
* **NarrowPassage**: Like an always open door.
You can also easily add your own types with little coding, check _Scripts\Unity2Foundry\Runtime\WallType.cs_.

![image](https://user-images.githubusercontent.com/102434248/160595529-2595bafc-c141-44b9-9745-13771a69a25c.png)

# Door script
Simple helper script that looks for a _"DoorLeft"_ and _"DoorRight"_ GameObject among its children. By using the "Door Open" checkbox, both sides are moved by the "Movement Range" offset on their X-axis. Also a helper to quickly edit the labels on the door. It goes blindly by name of the GameObjects, so make sure they match.

Note that this currently does not connect to above wall-data generation at all. Yeah, yeah, in an ideal world we would want render a small tile image of the opened door and have some Foundry module display it pixel-perfect when the door is open and hide the tile when the door is closed in the game. But, lack of time ;)
![image](https://user-images.githubusercontent.com/102434248/160600286-1653f975-5281-4a7d-ac7b-e863cdab75b8.png)