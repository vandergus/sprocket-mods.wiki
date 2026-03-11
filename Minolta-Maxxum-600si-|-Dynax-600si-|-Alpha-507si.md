| Manufacturer | Model | PCB Files | Tested | Metering Modes | Focusing Screen | Alt Formats | Difficulty |
|---|---|:---:|:---:|---|:---:|:---:|:---:|
| Minolta | Maxxum 600si<br>Dynax 600si<br>Alpha 507si| No | No | Evaluative<br>Center<br>Spot | Removable | Half<br>Square |  |

# Camera overview

The Maxxum 600si (aka, Dynax 600si or Alpha 507si) was a unique camera in Minolta's lineup, and a sign of cameras to come. It changed the menu based user interface employed since the beginning of the A-mount era in favor or a more tactile experience where nearly every feature had its own dedicated dial or button or switch. The result was a camera loved by enthusiasts for its extensive capabilities and its clear and direct handling.

<img
  src="https://github.com/vandergus/sprocket-mods/blob/main/assets/Minolta%20600si/images/Sprocket%20Counter%20Location.jpg"
  alt="Sprocket counter location"
  width="400"> 

The sprocket counter mechanism is accessible through the bottom of the camera. The level of disassembly is low but it does require removal of some complex gearing involved in the film advance. Careful attention should be paid during disassembly and reassembly to ensure that everything goes back in its proper place.

There is one additional quirk to address before shooting a modded 600si. Rather than rely solely on film tension to sense the end of the roll, the 600si first looks at the DX code on the film cannister. If a standard 36 frame roll is being used, the camera will automatically begin rewinding the film at frame 37, preventing the user from getting extra frames out of their half frame or square frame rolls. Fortunately, the behavior can be changed by spoofing the DX code. If all three squares dedicated to communicating the frame number are grounded, then the camera will read it as a 72 frame roll, and continue shooting past normal roll lengths. The simplest method is to scrape off the black paint on each of those squares. Alternately, the camera itself can be modified by wiring the three DX code pins directly to ground, giving a more permanent solution. In both cases, the camera will keep shooting to the 73rd frame or until it feels the end-of-roll tension and automatically trigger the rewind.

<img
  src="https://github.com/vandergus/sprocket-mods/blob/main/assets/Minolta%20600si/images/Film%20Can%20DX%20Code%20Mod.jpg"
  alt="Sprocket counter location"
  width="400"> 

# Frame advance options

The table lists possible film advance lengths that can be created with various numbers of contacts.

| PCB Contacts | Contact Rotation | Sprockets per Advance | Length of Advance | Frames per Roll |
| :---: | :---: | :---: | :---: | :---: |
| 4 (stock) | 720° | 8.0 | 38.0 mm | 36 |
| 5 | 576° | 6.4 | ?? mm | ?? |
| 6 | 480° | 5.3 | 27 mm | 45 |
| 7 | 411° | 4.6 | ?? mm | ?? |
| 8 | 360° | 4.0 | ?? mm | ?? |

# Mod instructions

# Recommended Lenses