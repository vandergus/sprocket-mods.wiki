| Manufacturer | Model | PCB Files | Tested | Metering Modes | Focusing Screen | Alt Formats | Difficulty |
|---|---|:---:|:---:|---|:---:|:---:|:---:|
| Nikon | F60<br>N60 | [Yes](../tree/main/assets/Nikon%20N60) | Yes | Evaluative<br>Center | Removable | Half<br>Square | Medium |

# Camera overview

The Nikon N60 is a pretty basic camera but is well built and has enough controls to put the photographer in charge of the picture making process. Several scene modes, reliable matrix metering and a built in flash make it a good point-and-shoot experience while the choice of full PASM modes, exposure compensation, and exposure lock are there for more intentional shooting. The biggest drawback is that it cannot focus AF-S lenses, only screw drive autofocus lenses. That means more modern DX lenses are only usable with manual focus.

<img
  src="https://github.com/vandergus/sprocket-mods/blob/main/assets/Nikon%20N60/images/Sprocket%20Counter%20Location.jpg"
  alt="Sprocket counter location"
  width="400"> 
<img
  src="https://github.com/vandergus/sprocket-mods/blob/main/assets/Nikon%20N60/images/Sprocket%20Counter%20PCB.jpg"
  alt="Sprocket counter PCB"
  width="400"> 

The sprocket counter is located on the top side of the camera. Access involves removing the top cover then unsoldering a few wires so the main PCB can be moved out of the way. Not the most accessible place but the soldering is not difficult either. Fortunately, the focusing screen is removable through the mirror box, so viewfinder modification is quite simple.

# Frame advance options

The PCB files provided in this repository can create a half-frame and a square-frame film advance but there are other options. The table shows additional film advance lengths that can be created with various numbers of contacts.

| PCB Contacts | Contact Rotation | Sprockets per Advance | Length of Advance | Frames per Roll |
| :---: | :---: | :---: | :---: | :---: |
| 8 (stock) | 360° | 8.0 | 38.0 mm | 36 |
| 9 | 320° | 7.1 | 33.8 mm | 41 |
| 10 | 288° | 6.4 | 30.4 mm | 45 |
| 11 | 262° | 5.8 | 27.6 mm | 50 |
| 12 | 240° | 5.3 | 25.3 mm | 54 |
| 13 | 222° | 4.9 | 23.4 mm | 59 |
| 14 | 206° | 4.6 | 21.7 mm | 63 |
| 15 | 192° | 4.3 | 20.3 mm | 68 |
| 16 | 180° | 4.0 | 19.0 mm | 72 |

# Mod instructions

# Using a converted camera

For the most part, using a converted N60 is no different than using a stock N60. Film loading is the same and general operation of the camera is unchanged. 

One area of inconvenience is the frame counter. The digits on the LCD will only count up to 39. You can keep shooting beyond that, but the user won't know how many additional frames have been shot or how many are left on the roll. The automatic rewind still works and is typically triggered around frame 75, at which point the film will be completely rewound back inside the canister.

# Recommended Lenses

The N60 was released alongside Nikon's AF and AF-D lenses and will work most seamlessly with models from that line. AF-S lenses can be manually focused (no AF) and all auto-exposure modes will work normally. DX lenses, designed for cropped sensor digital SLRs, will cover the half-frame image size, but will not be able to autofocus as they are all AF-S lenses. Ai and Ai-S lenses will not be able to use the internal light meter or auto-exposure modes but they can be used in manual mode while the exposure is calculated separately by the user. 

* **_AF Nikkor 28mm f2.8:_** A good, slightly wide, normal focal length for half-frame and well sized for the N60. The lens is quite affordable and easy to find. The main downside is the slow aperture, limiting its use indoors or with low ISO film.
* **_AF Nikkor 35mm f2:_** Closer to a standard 50mm field of view and with a faster aperture, the 35mm f2 is a great fast normal for half-frame. It is a bit more expensive than the 28mm. 
