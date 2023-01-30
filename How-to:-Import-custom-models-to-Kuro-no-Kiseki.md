# WORK IN PROGRESS


The present guide will use the [Kuro Tools MDL Importer](https://github.com/nnguyen259/KuroTools). It will describe the essential steps and provide details on certain parts in order for you to inject a model into Kuro no Kiseki (CLE version) while being able to more or less understand what you are doing.

Make sure you have [Blender](https://www.blender.org/download/) installed on your computer as it is the only modeling software that was validated for this injection process. This guide also assumes you have a FBX file in your possession, preferably with custom animations. For this guide we will use a FBX file and his corresponding animations that we provide here[Link will be once it's ready].

##### Steps
* [Setting up the model (not game specific)](#)  
* [Setting up the model 2 (game specific)](#)   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Textures](#)    
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Armature](#)   
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;[Animations](#)   
* [Export to FBX](#)    
* [Materials json files](#)  
* [Import](#)  

# Setting up the model (not game specific)
The first thing you need is a model of the character open in Blender, at the very least in bind pose (Usually the T-pose), with or without animations. The demo files we provide for this guide contain a FBX with only the mesh, rigged and in bind pose, as well as a few FBX each containing a different animation that we want to import.



