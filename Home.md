# **1_kej**

![](https://github.com/kejjjjj/1_kej/blob/master/resources/banner.png)

---


# **Installation**

If you are unable to follow these steps, I can't help you. Please do not message me about this, thanks.


1. Download [7-Zip](https://www.7-zip.org/) or [WinRAR](https://www.win-rar.com/)
2. Extract the [early_version](https://github.com/kejjjjj/1_kej/blob/master/early_version.rar) file
3. Move the __CONTENTS__ of the extracted file to your __Call of Duty 4__ directory
- Do not move the actual extracted folder into your __Call of Duty 4__ folder
- Move the contents to the __ROOT__ folder of __Call of Duty 4__, do NOT move them to a subfolder

## ~~Old guide~~ (removed for being too hard to understand)
> ~~Drop the contents of the [early_version](https://github.com/kejjjjj/1_kej/blob/master/early_version.rar) folder into your cod4 directory~~


# **Features**
:bulb: **Tip:** You can find a detailed explanation for the features in-game

# **How to use**
1. Launch CoD4 with the 1_kej_v2 mod
2. Devmap any map
3. Press your quickresponse bind to open the menu


## Automation
> <img src="https://github.com/kejjjjj/1_kej/blob/master/resources/i_automation.png" alt="autom" width="600"/>
>
> - Strafebot
> - AutoFPS
> - RPG
> - Auto500
> - FPS on bounce

## Jumping
><img src="https://github.com/kejjjjj/1_kej/blob/master/resources/i_jumping.png" alt="jumping" width="600"/>
>
> - Fixed FPS (simulates a stable fps)
> - Bunnyhopping
> - Hit/Jump analyzers
> - Unlimited bouncing
> - Terrain bouncing
> - Adjust bounce height
> - Always bounce (bounce from any surface with ease)
> - Steeper bounces
> - Bounce calculator
> - Custom weapon animations
> - Disallow halfbeat (only for the brave)

## RPG
> <img src="https://github.com/kejjjjj/1_kej/blob/master/resources/i_rpg.png" alt="rpg" width="400"/>
>
> - Show RPG timings/angles
> - Change how the RPG behaves

## Game
> <img src="https://github.com/kejjjjj/1_kej/blob/master/resources/i_game.png" alt="game" width="600"/>
>
> - Asset Manager (edit world materials and shaders)
> - Menu Browser (Browse all loaded .menu files)

## Map
> <img src="https://github.com/kejjjjj/1_kej/blob/master/resources/i_map.png" alt="game" width="600"/>
>
> - Draw all terrain barriers

> <img src="https://github.com/kejjjjj/1_kej/blob/master/resources/vis_terrain1.png" alt="visuals" width="600"/>
> <img src="https://github.com/kejjjjj/1_kej/blob/master/resources/vis_terrain2.png" alt="visuals" width="600"/>

## Visuals
> <img src="https://github.com/kejjjjj/1_kej/blob/master/resources/i_visuals.png" alt="visuals" width="600"/>
>
> - Velometer
> - Coordinates
> - Crosshair color
> - Anglehelper (for strafing)
> - FPS assist (fps bar & text)
> - Bounceable surface (tells you if the surface you are looking at can be bounced)
> - Elevatable surface (tells you if the surface you are looking at can be elevated)
> - Custom viewhands
> - Change crosshair color based on your distance to a transfer zone
> - Velocity direction
> - World axes (optionally can also draw the optimal angle)
> - Draw curve speed

## Jump builder
> <img src="https://github.com/kejjjjj/1_kej/blob/master/resources/i_jumpbuilder.png" alt="jbuilder" width="600"/>
>
> - Craft jumps in the menu (very epic)

## Jump Preview
> <img src="https://github.com/kejjjjj/1_kej/blob/master/resources/i_jumppreview.png" alt="jpreview" width="600"/>
>
> - Record jumps
> - Segment jumps
> - Save/load jumps
> - Playback jumps

# Tutorials

- ## Properly using the strafebot and autofps
❗ the strafebot is able to perform just about any jump if used right

❗ the autofps focuses on speed rather than height

❗  It is recommended to keep the "Long 125fps" feature disabled if you need to do a 333 flick in mid-air 

You can't always rely on the strafebot to do all the work for you, because when performing awkward jumps the bot easily loses track of where it is supposed to go. You can counteract this by manually controlling your direction using your WASD keys. 

The autofps ignores vertical velocity completely, so it will always fail at height bounces. You can counteract this by using the "spacebar 333fps" to use 333fps whenever you need.

### Examples 

> using W after bounce to guide the bot

![awkward_bounce01](https://github.com/kejjjjj/1_kej/blob/master/resources/awkward_bounce01.gif)
> S tech after bounce

![awkward_bounce02](https://github.com/kejjjjj/1_kej/blob/master/resources/awkward_bounce02.gif)

- ## How to record and segment jumps

__Recording__
1. Bind recording and segmenting from __Controls/Multiplayer__ Controls
2. Press your recording key and start moving around (You should see a "RECORDING" text on the screen)
3. Once you are done recording, either press the key again or open the menu
4. Open the Jump Preview tab from the menu
5. Done

__Segmenting__
1. In the Jump Preview tab: go to the frame where you want to start the segment from
2. Press the "Mark Segment" button in the menu and close the menu after that
3. Now you need to press the segmenting keybind
4. You will be teleported to where you marked the segment and then you will be launched after the specified time has passed (Jump Preview/Preferences)
5. Once you are done recording, either press the key again or open the menu
6. Open the Jump Preview tab from the menu
7. You can now see the segmented jump recording
8. To merge this segment to the original recording, press the "Merge" button
9. Done

💡 Tip: You can see all jump preview hotkeys from Jump Preview/Help

- ## How to use the jump builder
❗ The bot will do the same action during each segment. (e.g. WA for 100 frames in segment 0, WD for 50 frames in segment 1)

❗ the "Modify Start" button will __ONLY__ appear when you are on Segment 0

- ### Segments

> Segment slider: change current segment
>
> Add: Add a segment
>
> Delete: Delete a segment
>
> Insert: Insert a segment (-1 from selected segment)

- ### Editing

> Frame: Currently selected frame (this is only for visualization)

> Frame count: How many frames will the bot do this action for


- ### Directional keys (WASD)

> These control the direction where the bot strafes

- ### Project
>
> Modify Start: You can use this to edit the starting position in case you created the project from a bad position/angle
>
> Delete Project: Deletes the current project

💡 Tip: The jump builder uses the same hotkeys as Jump Preview

# Things to keep in mind
1. Changing the settings from the "Jumping" category can lead to unexpected behaviour (e.g. inability to slide from bounces)
2. Most of the features here take time to learn, so don't expect to be a master instantly 😃 
3. you _CANNOT_ record demos when __fixed fps__ is enabled, because the demos are always broken
4. __fixed fps__ will cause frame skipping in the jump preview and jump builder
