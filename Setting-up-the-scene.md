
![ProjectAssets](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/ProjectAssets.png)

For this guide, you will only use these four folders:

- **_Model** is where you will place your model's mesh and texture. This folder also contains an unfinished **material** called "Model Material" that you will later use.
- **_Toolkit Models** contains objects that you may add freely to your project. They are mostly for decoration.
- **_Toolkit Prefabs** contains optional objects you can place into your scene. For example, the **Altitude Marker** is used to describe the elevation of your model.
- **_Scenes** contains **scenes**, which are essentially different game levels, or rooms. There is the **Field Scene** where users can interact with your model(s), and there is a **Main Menu** scene, which acts as an player introduction to your project. The main menu is covered later.

### Open the field scene

After importing the package, open the scene called "Field Scene" inside "Assets/Scenes"

![Open Field Scene](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/OpenFieldScene.gif)

This scene is where you will insert your own model(s) to be used in-game.

By default, we've included a sample scene that you play around with! Feel free to either keep or swap out parts of this sample with your own objects.

This guide will demonstrate replacing this scene with a model of our own. 

![](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/ToolkitScene.png)

Note: this view is not exactly what you will see when initially opening the Toolkit scene. 

### Hiding the user interface for convenience

When you open Toolkit scene, you will notice a rectangle is obstructing the part of the view. This is actually the user interface. We recommend hiding these obstructions in your editor, though this is merely for convenience and has no impact on the final build. 

![](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/Toolkit_Scene_With_Canvases.png)
