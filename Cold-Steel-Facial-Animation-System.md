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

The keyframes used for each frame are specificied in the .dae.phyre files for the mouth, the eyebrows and the eyeball, inside C_CHRXXX_FC1.pkg. In each of those .dae.phyre, you will find the keyframes for each group of bones related to the mouth, the eyebrows, etc.
Currently to my knowledge there is no easy process to visualize what each frame looks like, which is necessary if you want to make your own set of frames, but you can have a look at that [document](https://docs.google.com/spreadsheets/d/1n-qY9clxxM5-6F3n3OWx6Ig9vQktf48y_ILzKAxKSAA/edit#gid=0) which contains visuals of most of the frames that are used in blinking and speaking animations.

In the document, the whole section highligthed in yellow concerns the frames that are used while speaking, and the highlighted section for the eyebrows is used for blinking. It is important to note that both set of frames are completely uncorrelated. The keyframe of frame 0 for the mouth starts at t = 0s, while the first frame of the eyebrows starts at t = 1.3 s (which is the 40th frame if you're counting at 30 fps, which is the frequency used by the game for this).

# TBL editing