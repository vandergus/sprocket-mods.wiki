| Manufacturer | Model | PCB Files | Tested | Metering Modes | Focusing Screen | Alt Formats | Difficulty |
|---|---|:---:|:---:|---|:---:|:---:|:---:|
| Nikon | F50<br>N50 | [Yes](../tree/main/assets/Nikon%20N60) | Yes | Evaluative<br>Center | Removable | Half<br>Square | Medium |

# Camera overview

The Nikon N50 is an entry level consumer camera with an unconventional control scheme. The user interface is built around the selectable scene modes but can feel a bit clumsy to more experienced shooters. More traditional PSAM modes can be accessed by setting the camera to "Advanced", and the combination of matrix metering and exposure lock make it simple to achieve the best possible exposure. The biggest drawback is that it cannot focus AF-S lenses, only screw drive autofocus lenses. That means more modern DX lenses are only usable with manual focus.

<img
  src="https://github.com/vandergus/sprocket-mods/blob/main/assets/Nikon%20N50/images/N50%20Sprocket%20Counter%20Location.jpg"
  alt="Sprocket counter location"
  width="400"> 
<img
  src="https://github.com/vandergus/sprocket-mods/blob/main/assets/Nikon%20N60/images/Sprocket%20Counter%20PCB.jpg"
  alt="Sprocket counter PCB"
  width="400"> 

The sprocket counter is located on the top side of the camera. Access involves removing the top cover then unsoldering a few wires so the main PCB can be moved out of the way. Unsoldering the large flash capacitors can be tricky, but overall, the disassembly is minimal. Fortunately, the focusing screen is removable through the mirror box, so viewfinder modification is quite simple.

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

For the most part, using a converted N50 is no different than using a stock N50. Film loading is the same and general operation of the camera is unchanged. And unlike the N60, the frame counter will even keep a proper count well beyond the end of a normal roll. The automatic rewind will trigger normally once the increased tension is sensed at the end of the roll.

# Recommended Lenses

The N50 was released alongside Nikon's AF and AF-D lenses and will work most seamlessly with models from that line. AF-S lenses can be manually focused (no AF) and all auto-exposure modes will work normally. DX lenses, designed for cropped sensor digital SLRs, will cover the half-frame image size, but will not be able to autofocus as they are all AF-S lenses. Ai and Ai-S lenses will not be able to use the internal light meter or auto-exposure modes but they can be used in manual mode while the exposure is calculated separately by the user. 

* **_AF Nikkor 28mm f2.8:_** A good, slightly wide, normal focal length for half-frame and well sized for the N60. The lens is quite affordable and easy to find. The main downside is the slow aperture, limiting its use indoors or with low ISO film.
* **_AF Nikkor 35mm f2:_** Closer to a standard 50mm field of view and with a faster aperture, the 35mm f2 is a great fast normal for half-frame. It is a bit more expensive than the 28mm. 
