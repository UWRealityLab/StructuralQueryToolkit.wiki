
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



Under the "USER INTERFACE," simply click on the hide toggle.

![](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/Hiding_UI.gif)

### Setting the aspect ratio for your editor play mode

This project's user interface was only designed to accustom 16:9 and 16:10 screen aspect ratios. Other aspect ratio may lead to a poor user experience. 



**Note:** this does not affect the final build of the project, where its default resolution is defined elsewhere. This simply gives you a better preview of the in-game look in the Unity editor. In particular, the in-game UI will match what the final build will look like.

![Change aspect ratio](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/ChangeAspectRatio.gif)



### Entering play mode

To enter play mode, press the play button.

 ![Play_Icons](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/Play_Icons.png)

**Always exit play mode before making adjustments!** All changes you make to scene will revert back when you exit play mode.



### Importing your model's mesh and texture

Open the **_Model** folder and drag and drop your model's mesh and texture into it

![](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/ImportMeshAndTexture.gif)







### Adjusting your texture's import settings

Afterwards, click on your texture file and adjust its import settings. For reference, here is our import setting for our project's texture. The most important setting is **Max Size**, where you should set it to be equal or greater than your image's resolution. Values lower will reduce the fidelity of your texture, and any values higher will have no impact. We recommend simply selecting the largest value.

1. Click on your texture file
2. In the inspector (right side), be sure to set its max size field

![Texture_Import_Settings](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/Texture_Import_Settings.png)





### IMPORTANT: importing models with multiple textures

If your model has multiple textures associated with it, then it's likely that it is an **obj** file. There should also be an **mtl** file associated with it as well. Drag everything into the Unity editor.

<img src="https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/Adding_Obj_Mtl_Etc.gif" alt="Adding_Obj_Mtl_Etc"  />

In addition, you will have to follow these steps to have the model rendered correctly

1. In Unity, click on the model. If you don't which one to click on, then make sure its inspector settings match up with the image below
2. In the inspector window, go to the **materials** **tab** and select **"Extract Materials..."** In the popup, just select the current folder
   ![Extract_Materials](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/Extract_Materials.png)
3. Lots of **material** files will be added to the folder. Select them all before continuing to the next step
   ![Selecting_Materials](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/Selecting_Materials.gif)

4. In the inspector window, convert them from lit materials to unlit. This prevents the in-world lighting from having any effect on how the model looks.
   ![Switching_Materials_To_Unlit](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/Switching_Materials_To_Unlit.gif)



Afterwards, you can skip both the ["Creating your model's material"](https://github.com/UWRealityLab/StructuralQueryToolkit#adding-your-model-to-your-scene) and the  ["Apply your material to your model"](https://github.com/UWRealityLab/StructuralQueryToolkit#apply-your-material-to-your-model) steps (Note: these steps are not in sequential order).



### Creating your model's material

A **material** renders your model with its respective texture, but you will need to specify its shader and texture. We have already made a **material** file and specified its shader, so your only task is to apply your texture to it.

1. Click on **Model Material**
2. With the Model Material file selected, drag and drop your texture file into its base mask input

![ApplyTexture](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/ApplyTexture.gif)



### Adding your model to your scene

In your "project" window, simply drag your model's mesh into the **hierarchy window**, where all the scene objects are located. We recommend placing your object into the **Environment** object, but that is optional.

![AddingModelToScene](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/AddingModelToScene.gif)

You will now see your model in your scene. However, it is very likely that your model is incorrectly rotated and has an elevation offset in the y-axis. 

![Unrotated_Model](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/Unrotated_Model.png)

### Rotating your model 

**NOTE:** the back side of your model will not be rendered. 

For the majority of cases, you will need to rotate its X-axis by either 90 or -90 degrees. However, experiment with rotating it until it is upright and facing the correct direction. Remember that the blue axis is north.



![Rotated_Model](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/Rotated_Model.png)

![Rotated_Model_Scene_Unshaded](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/Rotated_Model_Scene_Unshaded.png)

Note that currently, you have not applied your material to scene yet. 



### Apply your material to your model

1. Fully expand the model you added to your scene hierarchy. You should see an object called **default**. This is the object that contains the actual model data.
2. Drag and drop your material to it

![ApplyMaterial](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/ApplyMaterial.gif)

![Rotated_Model_Scene](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/Rotated_Model_Scene.png)

### Change the tag of your model to "Terrain"

To make your model interactable with our tools, you need to mark objects with the "Terrain" tag. Objects will also need a collider component. 

1. Select the **default** object that you imported into your scene. 
2. Select the Tag dropdown and select "Terrain"

![ChangeTag](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/ChangeTag.gif)

### Add the "Mesh Collider" component to your model

Adding a collider component to your model is needed to make it interactable as well, in addition to allow for collisions to work with the player. 

1. Click on the "Add Component" button for the "default" object
2. Type in "mesh" or "mesh collider" and select the option called "Mesh Collider"

![Adding_Mesh_Collider_1](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/Adding_Mesh_Collider_1.png)



![Adding_Mesh_Collider_2](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/Adding_Mesh_Collider_2.png)

Your object should look like this in the inspector.



### Moving the player object to the game's starting position

Once the model's position is finished, move the player object to where you would like your users to start at.

We recommend that you go into play mode to check that your new player location is suitable and doesn't have any issues, particularly that they do not clip through the ground and fall.

Here is a fast way of moving your player to your model:

1. Select the **"Player"** object in your scene hierarchy view
2. **IMPORTANT:** click on the scene tab to focus Unity editor on the scene view. You should notice that the scene tab now has a blue line on it, which indicates that it is focused
3. Hold "v" on your keyboard and drag the player object to vertex snap anywhere on your model

![Moving_Player](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/Moving_Player.gif)



**IMPORTANT:** Test your game by going into **play mode**. You may see yourself falling through your model. To mitigate this, recommend giving your player object an added offset of around 2 meters

1. Select the "Player" object
2. Increase its Y position by 2 meters

![Adding_Offset_To_Player](https://github.com/UWRealityLab/StructuralQueryToolkit/blob/master/Documentation/Adding_Offset_To_Player.gif)



Congratulations!

At this point, you should be able to walk around and take measurements on your model.