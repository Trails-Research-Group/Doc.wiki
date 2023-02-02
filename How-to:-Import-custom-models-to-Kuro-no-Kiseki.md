# WORK IN PROGRESS


The present guide will use the [Kuro Tools MDL Importer](https://github.com/nnguyen259/KuroTools). It will describe the essential steps and provide details on certain parts in order for you to inject a model into Kuro no Kiseki (CLE version) while being able to more or less understand what you are doing.

Make sure you have [Blender](https://www.blender.org/download/) - preferably the latest version because some problems were found using versions < 3.4 - installed on your computer as it is the only modeling software that was validated for this injection process. This guide also assumes you have a FBX file in your possession, preferably with custom animations. For this guide, we will use a blend file and his corresponding animations that we provide [here](https://github.com/Trails-Research-Group/Doc/releases/download/v0.0/Guide.Kuro.Model.Injection.zip).

##### Steps
* [Setting up the model](#)  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Textures](#)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Armature](#)   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Animations](#)   
* [Export to FBX](#)    
* [Materials json files](#)  
* [Import](#)  

# Setting up the model
The first thing you need is a model of the character open in Blender, at the very least in bind pose (Usually the T-pose), with or without animations. The demo files we provide for this guide contain a .blend with the mesh, rigged and in bind pose, and some animations (wait, attack, run) already embedded in the file. 
Preparing the model is out of the scope of this guide except for a few fixes that need to be mentioned, considering they could lead to a crash/no model visible in game.
## Setting the right size
So the first thing to do is setting up the right size for the model. in order to do this, we also provide a .fbx of a character taken from Kuro 1 that you will need to import in your .blend to check that both sizes match. Note that if the character is too big, the camera could clip into it, making it look like the model is not there, where it actually would be.
First, import the dummy fbx to the scene like this:  
![image](https://user-images.githubusercontent.com/69110695/216250978-3640f720-8830-4bbb-951b-00d46c4876b8.png)




