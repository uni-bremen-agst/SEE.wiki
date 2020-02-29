# Preparing the scene
Add an instance of AnimationManager prefab to the scene. It has three components:
   *  A block or house renderer used to draw the leaf nodes.
   *  A state manager with the following possible settings: 
       *  the GXL folder containing the evolutionary GXL data files are contained in
       *  a toggle deciding whether blocks or buildings should be used for leaf nodes; if activated, blocks will be used
       *  the upper limit of revisions that will be loaded from the GXL data folder
   *  An animation with the following possible settings:
       *  the main camera; this camera must have a FlyCamera component attached to it, otherwise one cannot navigate during the game
       *  the in-game canvas (an instance of AnimationCanvas; already set by the prefab)
       *  the main menu canvas (an instance of GameMenuCanvas; already set by the prefab)
       *  the stage manager (must be the parent of this Animation script)

In addition to an AnimationManager, the scene must contain - as usual - a main camera with an instance of FlyCamera attached to it and all other kind of game objects generally added to a SEE scene (e.g., CScapeCity, Directional Light, EventTystem).

# Interactions during game play

When you start the game, you can first press the close button to close the game menu. Then the animation canvas is activated. In that mode, you can use the L key to show the previous revision and the K key to show the next revision. Tab activated the automatic mode which plays all revisions until the last one automatically. ESC brings you back to the game menu, in which you can select the first revision from the selection box.