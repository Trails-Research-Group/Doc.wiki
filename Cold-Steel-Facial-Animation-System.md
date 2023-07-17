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


# TBL editing