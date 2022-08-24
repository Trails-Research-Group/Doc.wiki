# Introduction
This page is here to guide you in the process of adding custom models to Cold Steel IV. It is currently one of the most complex operations in modding as it involves several steps, and is still at a somewhat early stage.
The guide will lead you to insert Van Arkride from Kuro no Kiseki to CSIV, but in a very rough state. He will not be able to fight or doing anything more than running on the field.

The current process includes the following steps in chronological order:
- Obtaining the model to import (Van Arkride) as a FBX file
- Importing it in Maya 2015/2016/2017/2018
- Creating the dummy shaders, then applying them to Van's materials in Maya (including his shadow shader)
- Exporting Van to .dae using the ColladaMaya plugin
- Importing Van in CSIV using CSIVAssetImportTool to obtain a .dae.phyre file
- Updating the shader names in it
- Using Ouroboros' ED84 decompiler, scripting the Idle and Running animations.

Note that this guide could see an extension of it later if we find the time, where we would discuss how to reproduce craft attacks using camera control commands through ani script editing.

# Obtaining the model
To extract Van's model from Kuro no Kiseki game files, we will be using [KuroTools mdl exe](https://github.com/nnguyen259/KuroTools/releases/download/v1.2.1/KuroTools.v1.2.1.zip).\
First we search for Van's model file which is called chr0000.mdl. We will also grab his run (chr0000_mot_run.mdl) and idle (chr0000_mot_wait.mdl) animations. All the mdls are located in "THE LEGEND OF HEROES KURO NO KISEKI\c\asset\common\model".

Then we will put all the files inside a folder near ED9AssetExporter.exe:\
![image](https://user-images.githubusercontent.com/69110695/185991227-d2ad821a-addd-4b6f-8380-65b6feefebb2.png)\
And the folder (called "model", above) content:\
![image](https://user-images.githubusercontent.com/69110695/185991161-4dcfac71-ca52-4ba0-85f7-079809a53a4e.png)\
All that is left is drag and drop the folder containing van mdl and his animations onto ED9AssetExporter.exe.\
![van1](https://user-images.githubusercontent.com/69110695/185992671-d884f066-c27f-474a-b522-f4794c1234fa.gif)\
The tool outputs a FBX file. However, it does not have any texture. It is because textures are separate from the mdl file,
since they are located in "\THE LEGEND OF HEROES KURO NO KISEKI\c\asset\dx11\image".
To know which texture you need to use, you will have to run the tool and take note of what the tool is outputting on the console;
those are the missing textures:\
![image](https://user-images.githubusercontent.com/69110695/185995998-c4bc180e-d0ee-4e98-acd1-e7461cae5cc5.png)\
Get them all from c\asset\dx11\image and place them in the same directory than ED9AssetConverter:
![image](https://user-images.githubusercontent.com/69110695/185997459-a68df074-d912-4e49-8c84-0f0f777fac6e.png)

# Setting up the model in Maya
At the time of writing this guide, we didn't find a better tool than Maya 2015 to 2018, as Blender dae export doesn't seem to work well when injected in CSIV (supposedly, the skeleton doesn't seem compatible).\
That's why we will be using Maya 2018 from here.\
Once Maya is launched, import chr0000.fbx into the scene:\
![image](https://user-images.githubusercontent.com/69110695/185993530-9924f2ca-c36e-4472-86e3-9af4f68c99ee.png)\
You can ignore the possible warnings that show up. The result should look like this:\
![image](https://user-images.githubusercontent.com/69110695/185993749-091b952f-a8df-4ec0-9185-f95ad4109bc6.png)\
When enabling the texture, nothing really shows up. It is because Van's shadow is a mesh itself and is covering him.\
You can hide that mesh by selecting the kage one and CTRL + H.\
![image](https://user-images.githubusercontent.com/69110695/186008758-403e6306-bd17-4736-89c6-5eb5ef1e85cd.png)\
Note: if any texture looks wrong, you might want to convert them to DDS BC1.\
Right now, we don't really care, as the only thing we will be doing is applying a shader to each material.(Actually only she shadow, because it is a tedious process).

Something that might reveal important later, is that some of the Kuro character models have too many bones to import correctly in Cold Steel. There is a hardcoded limit of bones per model that you need to respect, otherwise some bones will be removed without the associated weights being remapped, leading to animation issues. The only solution we found was to manually remove a few "non important" bones, and remap the vertexes they affected to another bone, close to the one being removed.

# Applying shaders
Shaders are by far the most complex part of the process, so read carefully this section.

The very first step is to select existing shaders from original Cold Steel models. We will select one for the shadow and will only do
one material for this tutorial, because it is a very tedious process. Normally you would do all materials.
The shader used for shadow is "ed8_chr.fx#7D5B6AA14716CB4C48A6EB8A4185E522.phyre", which is available in a lot of characters' PKGs.\
![image](https://user-images.githubusercontent.com/69110695/186251155-2c5fd0e6-17ed-4fdf-86c0-fda12cbdc68e.png)\
(Example here, it is taken from a Rean DLC pkg)\

So first, we need to open the .dae.phyre which is using this shadow shader with the PhyreDummyShaderCreator.
To do that, just drag and drop the .dae.phyre onto the PhyreDummyShaderCreator executable.\
![DummyShader](https://user-images.githubusercontent.com/69110695/186252733-b02b9a8e-c4ea-42d5-9c86-c15204d103de.gif)\
It will produce a list of fx files, one for each shader variant used by the .dae.phyre. The one we will open with notepad is the shadow one, #7D5.\
![image](https://user-images.githubusercontent.com/69110695/186252849-14262bc6-692d-490c-95c1-3ffaed4dde18.png)\
It gives us the shader parameter for the shadow. Those are the ones we will copy in Maya for the ed8_chr.fx file applied to the shadow material.

Note that we know #7D5 is used for the shadow because the DummyShaderCreator produces a txt file called materials.txt which links each material to its shader:\
![image](https://user-images.githubusercontent.com/69110695/186452310-2845bf74-b414-4c04-9f2c-166ce8c17652.png)\
"shadow_collada" (the las one) gives you #7D5.
We will also use a default shader in the rest of the process, the default one we will use will be body_skin => ed8_chr.fx#F797E04B6E5A5AC069D06B3241589336, so grab the dummy fx corresponding to that file, we will need it later. If you didn't unpack the same pkg than me, just grab one of the shaders used for the body in general. We only need something generic that will not mess up the model too much, because we will not be making a shader for each material. Normally you wouldn't need a default shader as you would make a shader for each material of your model, but for this tutorial we just go the easy way, and only make one shader for the shadow, and a default one for the rest of the materials.

We provide a generic ed8_chr.fx dummy shader without any code in it, only parameters. Well, technically the current version has some code in there but we don't care about it, we only need the switches.\
The trick is that we will be using existing shaders from Cold Steel that were already compiled by the developers. In Maya, we are just using empty shaders to set the parameters in the output dae.

So in order to do that, move the COLLADA.mll file corresponding to your Maya version to the Maya/bin/plug-ins folder. You also should switch
the rendering engine to DirectX11 (Windows > Preferences):\
![image](https://user-images.githubusercontent.com/69110695/186246925-26a795ef-2e66-4bdd-8a65-ef1bdb515dd3.png)\
Then restart Maya.
Once Maya is restarted, you need to open the plugins manager (Windows > Preferences > Plug-in manager), find COLLADA and tick the Loaded box.\
![image](https://user-images.githubusercontent.com/69110695/186244862-e15d4b3c-1097-4476-b749-0b80ae77e3da.png)\
Now you will be able to import .fx files and set the parameters for each material. As explained before, for this tutorial we will only do the shadow material.

In Hypershade (Windows > Rendering Editors > Hypershade), select the chr_shadow material.\
![image](https://user-images.githubusercontent.com/69110695/186253758-7726a20f-71c7-4b04-9677-ab61946b4355.png)
On the right (The attribute editor), instead of "Lambert", select colladadx11Shader1.\
![image](https://user-images.githubusercontent.com/69110695/186246169-cb1af7f0-ca5d-4764-87fe-f81dd8d66ad5.png)\
And then below, select the provided ed8_chr.fx.

Here is the hard part. Once the fx is selected, a few sections appears.\
![image](https://user-images.githubusercontent.com/69110695/186258285-04cb4f15-d1ec-4be5-9c02-5dcb6f8806ab.png)\
You will first open the Material Switches one, and proceed to select every switches (every parameter name, if you want) that is present
in the dummy shader file we created for the shadow previously (and opened in notepad).
When you reach the "sampler" part after BloomIntensity, instead of activating all Samplers, just tick the "Activate Samplers" box, which will take care of all of them. Finally, the last one you want to tick is the Texture2D (the last line of the dummy fx file), DiffuseMapSampler.\
![image](https://user-images.githubusercontent.com/69110695/186258739-8fbef591-b38e-45d3-b686-c57811c77337.png)\
Once this is done, close this section and open the Material Parameters > Uniform section. You will get something like this:
![image](https://user-images.githubusercontent.com/69110695/186258877-5581dfed-0e5b-4e92-9da3-65dbc59de37a.png)\
We will now port all the values obtained from the dummy fx file:\
![image](https://user-images.githubusercontent.com/69110695/186259223-1d1ba4ec-8f0c-4503-9df5-43876820bc1c.png)\
Including the chr_shadow_conv.dds texture that will be used for the Texture2D parameter called DiffuseMapSampler. You will find this texture in any character PKG after conversion from .dds.phyre to .dds.
For the half4 parameters, they use a color + a ".w" component". 
You set the color in RGB value which will deal with the first 3 values and you set the .w to the fourth one.\
![image](https://user-images.githubusercontent.com/69110695/186262665-387a709a-e2c8-4dfe-8845-177c0f1983e5.png)\
![image](https://user-images.githubusercontent.com/69110695/186262771-b2173e94-9f8e-4f01-bea2-7fe0c29323cb.png)\
However, usually they all have the same set of values, so the default values should do, and you shouldn't have to fill them.

You should finally obtain something like this:\
![image](https://user-images.githubusercontent.com/69110695/186262895-a41f15a8-1e83-4d6a-be0e-2c6e5dcdd4e0.png)\
where file1 is chr_shadow_conv.dds.

OK, that's one material done, now do all the others!...For this tutorial, we will stop here.\ 
But you get the idea: the same process has to be gone through for all the materials so that each\
of them has a different, custom shader.

# Export to dae
Now that the shader(s) have been taken care of, we will export the model to dae, which is the format used by the game.\
To do this, go to File > Export All, create a new folder where we will extract the model, and set the export parameters like this:\
![image](https://user-images.githubusercontent.com/69110695/186264413-fb724f85-60bd-4b08-af4f-e0c40138a148.png)\
The "Files of type" field must be set to COLLADA exporter (not DAE_FBX export)\
![image](https://user-images.githubusercontent.com/69110695/186264545-eaafbf98-cf71-408b-9903-053bc9c39e27.png)\
It might take some time, the file might be quite large, but we can now proceed to the next step.
# Conversion to phyre format
Now we will use the CSIVAssetImportTool to produce the .dae.phyre and dds.phyre to later be packaged into a pkg. To do this, move Van's dae and all of his textures next to CSIVAssetImportTool.exe.
For this part, we have a very specific environment to set up. We have to match the file structure used when packaging the original assets, so let's first take a look at a generic asset_D3D11.xml file as you can find in any PKG.\






