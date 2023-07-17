# WIP
A few notes that should be valid for Cold Steel (3 and 4) and Reverie's animation system .
##### Summary
* [Facial animations](#facial-animations) 
* [Scripting](#scripting) 
* [TBL editing](#tbl-editing)    


# Facial animations  
The first thing to understand about Cold Steel's facial animation system is that there are no "real" animation for speaking like you would have one for walking, running, etc. It is more of a succession of static frames that are selected then interpolated together in a cycle.
Basically all the characters in the game should share the same type of order for the frames: frame 1 is a normal mood, eyes open, frame 2 is the same mood but eyes closed. Then frame 2 is a more "determined" kind of mood with eyes open, then frame 3 the same but eyes closed.
You can already tell that eyes will be closed on even frame numbers and open for odd numbers. It is not actually always the case, because out of the ~30 different frames there are, only 10 are used for blinking, while around 20 are used for the mouth movement when speaking.

The keyframes used for each frame are specificied in the .dae.phyre files for the mouth, the eyebrows and the eyeball, inside C_CHRXXX_FC1.pkg. This pkg is linked to the character using the t_name table. In each of the .dae.phyre, you will find the keyframes for each group of bones related to the mouth, the eyebrows, etc.
Currently to my knowledge there is no easy process to visualize what each frame looks like, which is necessary if you want to make your own set of frames, but you can have a look at that [document](https://docs.google.com/spreadsheets/d/1n-qY9clxxM5-6F3n3OWx6Ig9vQktf48y_ILzKAxKSAA/edit#gid=0) which contains visuals of most of the frames that are used in blinking and speaking animations.

In the document, the whole section highligthed in yellow concerns the frames that are used while speaking, and the highlighted section for the eyebrows is used for blinking. It is important to note that both set of frames are completely uncorrelated. The keyframe of frame 0 for the mouth starts at t = 0s, while the first frame of the eyebrows starts at t = 1.3 s (which is the 40th frame if you're counting at 30 fps, which is the frequency used by the game for this).

All of the above means that you need to create your own frames of angry, sad, happy faces for the mouth and eyebrows, animating the bones that are part of the mouth and eyebrows groups, separately. The most important thing to do however is making sure that your faces are at the correct frame. For this you can use the document above, where the frame nunmber is specified for each face.

For example if you want to first make sure that blinking works, you need at least the "regular mood blinking". The document tells you that the blinking section starts at frame 50 and goes until frame 60. You need to at least make frame 50 and frame 51 (eyes open in regular mood, eyes closed in regular mood). More explanation on why you specifically need frame 50 and frame 51 will come later. 
![image](https://github.com/Trails-Research-Group/Doc/assets/69110695/68f9b8da-67bc-4ec1-b122-f08cc37c1041)
Like on the above screenshot, it is also important to set an initial frame at frame 0 for blender to not "simplify" it too much and erase the first second that is not used. Timing is very important and your two frames need to be placed at the 50 and 51 frames.
You also should make sure your scene is set at 30 fps: 
![image](https://github.com/Trails-Research-Group/Doc/assets/69110695/79b1736f-62b7-4f54-bf6b-1840b2242dab)
And finally note that eyebrows come in two files: one for the left and one for the right, both with the same timings but with different keyframe values for rotation/translation/scaling, and different bones.

Once your model is ready (all the faces are set at the correct frames), export it from Blender to fbx in order to open it in Maya. For this the export settings are really important. You need to make sure:
- that Armature is the only thing exported
- No leaf bones should be added 
- Key all bones is disabled
- No force Start/End keys
- Simplify is set to 1.00
![image](https://github.com/Trails-Research-Group/Doc/assets/69110695/5fa7c729-38de-479a-84e2-070edc3d8e92)
![image](https://github.com/Trails-Research-Group/Doc/assets/69110695/eefe4a89-fc58-4692-ba55-d87dc19854da)

After reimportation in Maya, you can directly export it to dae with the following settings:   
![image](https://github.com/Trails-Research-Group/Doc/assets/69110695/efa8d739-965a-43a0-a532-eb817c45a9da)

Note: for the whole process in Blender and Maya, it is very important that the armature is preserved as in the base model. Do not make any change like removing parent bones, just keep it as was in the original model file.
Also, you have to make sure that your facial animations will not overlap with your global animations. This means that your regular animations (event, run, etc) where you're not supposed to be using the facial animation system (because the blinking is baked into those animations, for example) can have facial bones keyframes, BUT the animations that will use the facial animation system (typically, the WAIT animation, which will often be used to talk), SHOULD NOT have keyframes for the bones of the mouth and eyebrows. Failing to make sure of that will heavily alter the facial animations.

Finally, you'll have to repack it into a pkg (C_CHRXXX_FC1.pkg).
# Scripting

So the reason why you need to edit frames 50 and 51 for the regular blinking animation is actually related to scripts. Remember when in scena scripts you can often see the strings "0[autoE0]", "0[autoM0]", etc?
![image](https://github.com/Trails-Research-Group/Doc/assets/69110695/6ed7d92d-d71b-4da7-aeea-00bc33834a5e)

The 0 designates the frame 0, while E and M are for Eyes and Mouth respectively.
The game actually replaces "autoM0" with a facial string pattern that will describes the cycle. This string is defined in face.dat and comes in a few different combinations.
![image](https://github.com/Trails-Research-Group/Doc/assets/69110695/3c084778-78e1-41e6-a18a-43fb6239a100)  

# TBL editing