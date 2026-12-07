# Changelog

## v2.0.0 (2026-12-07)
- Driving missions: uncapped frame rate at the normal speed, ported from TGP482's NightFire port (MIT licence): the
  cars, the AI, the weapons, the cameras, the timers and the collisions step by real time, and cutscenes and movies are
  drawn smoothly between their own steps. Frame Cap sets it.
- Driving missions: the pause screen (Mission, Objectives, Controls, Score), its questions and Mission Failed in the
  Modern look, by keys, controller and mouse.
- Driving missions: PC Settings from the pause screen (Options).
- Driving missions: slow motion while the weapon wheel is open (the Wheel Slow Motion setting).

## v1.7 (2026-12-07)
- Menus: the key hints at the bottom are buttons, lists follow the pointer faster, and a double click no longer
  chooses on the page it opens. Multiplayer and the driving missions' pause and Mission Failed menus have a mouse
  pointer, in the game's own look.
- PC Settings: up and down skipped rows or jumped (v1.6's 22 rows overlapped on the game's page), and Back threw the
  changes away. The page now takes its input itself; a change is made and saved at once, sliders can be dragged, and
  the display mode and resolution are applied with Enter or on leaving the page.
- Escape goes back in the menus under the main menu.
- Driving: the hints say "Press" instead of "Pull" for a mouse button or a key. The pause's Controls tab showed the
  car's keys on a mounted gun (W for Fire); it shows the mouse buttons now.
- Driving, other languages' discs: the hint plates D and H are the right trigger, not Black and White.
- Fixed: Enter, clicks and the wheel in the F1 window also worked the menu behind it.
- Fixed: a right click in another program went back in the game's menus.
- Fixed: the key that closed a page or the F1 window could act on the next page too.
- Fixed: the pause screen named one difficulty too high (Agent as 00 Agent).

## v1.6 (2026-11-21)
Ported from TGP482's NightFire port (MIT licence), and added to PC Settings and the F1 window:
- Uncapped frame rate: the game steps by real time, so it keeps its normal speed at 120, 144, 240 fps or more. The
  things that counted 60 fps frames (gadget recharge, grapple, helicopters, particles, glass, debris, doors, timers,
  shots, menu key repeat) keep their pace. Frame Cap now offers 30 to 360 or Unlimited. The driving missions stay at
  the console's rate.
- Ambient occlusion: SSAO or GTAO, fading out with the game's fog.
- HDR10 output on a display with Windows HDR on.
- 5.1 surround sound (automatic on a surround device), stereo or mono.
- Texture packs (`textures\replacement`) and texture dumping (`textures\dumps`, PNG or DDS).
- Gyro aiming (DualSense, DualShock 4, Switch Pro and others): on foot, in zero gravity and on mounted guns, with
  sensitivity and axis settings.
- PC Settings is now a scrolling list with the new rows.

## v1.5 (2026-11-21)
- Driving missions: the hint pictures show PC keys and mouse buttons (for example "Pull [left mouse button] to
  Fire" in Paris Prelude) instead of the Xbox controller's.
- Equinox: firing the Phoenix Samurai no longer pushes Bond down through the floor.
- Equinox: the mouse aims in zero gravity the same as in the rest of the game (no more capped, stick-like turning).
- The vehicle weapon wheel also works on mounted guns (Alpine Escape's snowmobile gun and rockets).
- PC Settings opened from the pause screen: the arrows and left/right change the values again.

## v1.4.1
- Codenames pages in the Modern style, weapon pictures in the weapon wheel, the car's weapon wheel.
- Fixed a crash when a mission loads its next area (The Exchange), and the mouse in the menus.

## v1.4
- Modern menus for the dossier, results, mission failed, credits and the pause screen's tabs.
