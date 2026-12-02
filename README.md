# MOLDRISE-VR
VR mod for MOLDRISE


<img width="1658" height="949" alt="make more hd jk" src="https://github.com/user-attachments/assets/f25457ee-ee47-497d-aca3-0500a538b1a1" />


MOLDRISE VR - v0.2.0  (made with UGVR, the Universal Godot VR injector by teddybear082)
==================================================================================
MOLDRISE runs on Godot 4.7.2. UGVR is loaded by Godot itself through override.cfg - no other tools needed.
This is a first version made without the game's scripts (they are encrypted inside MOLDRISE.pck), so it uses
general first-person tricks. See "HELP MAKE IT BETTER" below.

INSTALL
-
  Copy everything in this MOLDRISE_VR.zip (override.cfg, the xr_injector folder and the .godot folder) into the MOLDRISE
  folder, next to MOLDRISE.exe. Start your VR runtime (SteamVR / Oculus / Virtual Desktop / WMR) first, then
  start MOLDRISE

## Launch_VR_or_Flat.bat (optional)
  It asks you to pick: V: turns the VR mod on and starts the game in VR. F: turns the VR mod off and starts the game normally on your monitor. Q: quits without starting.
## Toggle_VR_Mod.bat (optional)
  to just toggle VR or normal it change the override.cfg = VR to override.cfg.bak = no VR]

WHAT THE MOD DOES
-
  - The headset shows the game world, at your own height (taken off about 3 seconds after start - stand or sit
    the way you will play).
  - Your body turns where your head looks, so walking goes where you look, and the game camera looks where you
    look (so interacting / picking things up goes where you look).
  - The flashlight (if the game's flashlight is a spot light on the player) goes into your LEFT hand.
  - The HUD and menus are on a floating screen; point at it with the laser and pull the trigger to click.
  - If the game draws its world in its own low-res viewport, that world is given to the headset.

CONTROLS (UGVR makes your controllers a gamepad; MOLDRISE's own gamepad layout, plus the triggers added by the mod)
-
  Right trigger or A = interact / pick up / search / continue dialog - AIM WITH YOUR RIGHT HAND (the laser)
  Left trigger       = flashlight
  
  Right B            = ideas
  
  Left Y       = your pockets (inventory)
  
  Left X             = back / close menus (escape)
  
  Left stick   = move
  
  Right grip         = sprint (also left stick click) 
  
  Right stick click = crouch (toggle
  
  Right stick left/right = snap turn (your body follows your head anyway)
  
  Hold the left grip + click the left stick = pause menu
  
  Hold the left grip + right stick          = move the HUD screen: up / down = higher / lower,
                                              left / right = smaller / bigger (saved when you let go of the grip)
                                              
  Menus / pockets: point at the floating screen with the laser, trigger = click (the gamepad works there too
  
  UGVR gestures (hand held above your head): + trigger = UGVR menu / laser on-off,  + B or Y = set height again

SETTINGS
-
  XRConfigs\moldrise_vr.cfg (next to MOLDRISE.exe, made on the first start) - edit with Notepad, restart the game:
    [view]
    *  body_follows_head, game_camera_follows_head, only_in_gameplay (head look paused while a game
               menu is open), auto_set_height, headset_shows_game_viewport,
               hide_flat_game_picture (the game's small flat picture off the HUD screen),
               no_head_bob_or_shake (head bob / screen shake / camera roll off while in VR)
    [controls]
    add_gamepad_buttons
    [hands]
    *  interact_with_right_hand (false = aim with your head like the flat game), flashlight_in_left_hand, flashlight_offset (Vector3 from your left controller, metres)
    [hud]
    *  distance (metres, default 2.8), height (metres, default -0.3 = a bit below your eyes),
               size (default 1.0) - delete the [hud] lines to get the defaults back
    [debug]
    *  dump_game_scripts, log_player_tree
  XRConfigs\moldrise_xr_game_options.cfg etc. are UGVR's own settings (turning type / speed, world scale, hands,
  HUD screen size and distance...).










CREDITS
https://github.com/teddybear082/UGVR#credits
