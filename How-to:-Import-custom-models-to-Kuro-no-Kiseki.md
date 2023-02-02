# WORK IN PROGRESS


The present guide will use the [Kuro Tools MDL Importer](https://github.com/nnguyen259/KuroTools). It will describe the essential steps and provide details on certain parts in order for you to inject a model into Kuro no Kiseki (CLE version) while being able to more or less understand what you are doing.

Make sure you have [Blender](https://www.blender.org/download/) - preferably the latest version because some problems were found using versions < 3.4 - installed on your computer as it is the only modeling software that was validated for this injection process. This guide also assumes you have a FBX file in your possession, preferably with custom animations. For this guide, we will use a blend file containing F!Alear's model from Fire Emblem Engage, and her corresponding animations that we provide [here](https://github.com/Trails-Research-Group/Doc/releases/download/v0.0/Guide.Kuro.Model.Injection.zip).

##### Steps
* [Setting up the model](#)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Setting the right size](#)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Textures](#)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Animations](#)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Merge by distance](#)   
* [Export to FBX](#)    
* [Materials json files](#)  
* [Import](#)  

# Setting up the model
The first thing you need is a model of the character open in Blender, at the very least in bind pose (Usually the T-pose), with or without animations. The demo files we provide for this guide contain a .blend with the mesh, rigged and in bind pose, and some animations (wait, attack, run) already embedded in the file. 
Preparing the model is out of the scope of this guide except for a few fixes that need to be mentioned, considering they could lead to a crash/no model visible in game.
## Setting the right size
So the first thing to do is setting up the right size for the model. In order to do this, we also provide a .fbx of a character taken from Kuro 1 that you will need to import in your .blend to check that both sizes match. Note that if the character is too big, the camera could clip into it, making it look like the model is not there, where it actually would be.
First, import the dummy fbx to the scene like this:  
![image](https://user-images.githubusercontent.com/69110695/216250978-3640f720-8830-4bbb-951b-00d46c4876b8.png)  
If you can't see the imported mesh, it likely means your model was scaled to (1.0,1.0,1.0), while base Kuro models are scaled to (0.01, 0.01, 0.01) when imported in Blender. This will result in something like this:  
![image](https://user-images.githubusercontent.com/69110695/216252140-d32deeab-9a2d-4e85-a83e-79fcdfd085e6.png)
![image](https://user-images.githubusercontent.com/69110695/216252194-358fcaa6-dd59-40c8-b0aa-83b9934e1029.png)  
To fix this, you will need to apply the (0.01, 0.01, 0.01) scale to Alear's top rig node (which corresponds to "uAcc_spine2_Hair051 (merge)" in our case). It is basically the node just above the "Pose" and "Mesh" in the scene.  
![image](https://user-images.githubusercontent.com/69110695/216252926-5229ddcb-6928-49f1-a222-48682a5886c8.png)  
When this is done, both size should match:  
![image](https://user-images.githubusercontent.com/69110695/216253053-f7c2f09f-5696-4f18-8a67-1a9f585a8e5e.png)  
Now you can get rid of the dummy van's model and focus on Alear entirely.  
## Textures  
## Animations  
Animations are a bit tricky because even if it plays right in Blender, the mesh could very well be distorted in game. One of the main concerns is the "bind pose", which corresponds to the "origin" pose from which all the keyframes of the animation (rotation, translation, scale) are offsets. It directly depends on the transform (the set of position, rotation, scale) of the nodes composing the model, which are not set in stone.  
![image](https://user-images.githubusercontent.com/69110695/216254445-da8fb816-b1f7-4e55-b745-77d6f30f54da.png)  
_A transform._  

Blender stores the animation data as "Actions", that you can edit using the "Action Editor" in the "Animations" panel.  
![image](https://user-images.githubusercontent.com/69110695/216254732-e4a8fc65-ff4b-403b-9cb4-f428685a3716.png)  
_Actions._

At the FBX export step, the exported transforms are taken from the initial pose in which your character is at the first frame of the first blender action (which I believe is defined by alphabetical order based on the action's names).  
This is not a problem if you add all your animations in the same fbx file, and works with a single fbx, since all the keyframes (Pos, Rot, Scl) will be computed with the same origin pose (the first frame of the first blender action).  

**That means if you only work in the same .blend or .fbx, and don't use the base game animations, you can skip this part.**  

However if you decide to import other animations in separate fbx files (because putting all your animations in the .blend file could bloat it), to convert them in .mdl later, the bind pose (or key frames' origin) will be different for each animation file. This is because the run.fbx animation file will have a bind pose based on the first frame of the run animation, while the wait animation file will have the first frame of the wait animation as its bind pose. Both origins are different so the coordinates in the keyframes will not be compatible.  

This is especially important if you plan to give your model the original animations from Kuro 1.  
The existing ones (ex: chr0000_mot_wait.mdl) in the model folder were compiled by falcom based on a bind pose in "T-pose". In that case, you will have to make sure each separate animation fbx file contains a dummy T pose animation as well to set the first frame and thus bind pose correctly.  




## Merge by distance  




