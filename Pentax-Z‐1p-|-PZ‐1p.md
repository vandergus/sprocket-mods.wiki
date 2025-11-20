| Manufacturer | Model | PCB Files | Tested | Metering Modes | Focusing Screen | Alt Formats | Difficulty |
|---|---|:---:|:---:|---|:---:|:---:|:---:|
| Pentax | Z-1p<br>PZ-1p | [Yes](../tree/main/assets/Pentax%20Z-1) | No | Evaluative<br>Center<br>Spot | Removable | Half<br>Square | Easy |

# Camera overview

The Pentax Z-1p is one of the best cameras to mod, period. It has easily selectable metering modes and a removable focusing screen, giving the user lots of options for viewfinder masking. And the size and quality of the viewfinder image makes the smaller cropped field of view much easier to use. It has on-body aperture controls, meaning it can control many modern digital era lenses in all exposure modes (aperture priority, shutter priority, etc.). The sprocket counter PCB is very easy to access, located directly beneath the bottom plate, and the contact geometry is very flexible. It can be changed to support half-frame, square-frame and many sizes in-between. Add in the good overall reliability of the camera and it's an excellent option for a small format conversion.

In terms of general usage, the camera feels much like a modern DSLR. It has a large grip that houses the battery, and uses command dials to control camera settings. It was also the first camera to introduce Pentax's hypermanual and hyperprogram modes, which allow the user to quickly switch between exposure modes with minimal dial twiddling. The autofocus performance is passable, a little slow on longer lenses, but it's snappy enough at shorter focal lengths and quite accurate. The camera has a built in flash and a bevy of user functions that allow deep customization of how the camera behaves. It's a great camera for power users who like to get into the weeds but also for casual shooters who just want a camera that will make reliable exposures.

The Pentax Z-1 and PZ-1 (regional variations of the same camera) are predecessors to the Z-1p and the PZ-1p and are nearly identical. The mod process discussed on this page should be compatible with any of these four cameras.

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

### Film Advance

A step-by-step guide for replacing the sprocket counter PCB can be found on [iFixit](https://www.ifixit.com/Guide/Pentax+PZ-1p+Sprocket+Counter+PCB+Replacement/200848).

### Film Chamber Mask

Cut two pieces of 7.5 mil mylar sheeting with dimensions of 24.8 mm X 16.0 mm. Make two marks on each side of the frame opening 6.5 mm from the edge. These show where the outside edges of the frame mask should end up. Use contact cement to attach the frame masks to the film chamber. Before the adhesive sets, adjust the frame opening so it is precisely 17 mm wide. Make sure the opening is consistent top to bottom and is centered in the original frame. Clean up any excess adhesive with isopropyl alcohol.

The dimensions of the mask can be adjusted to achieve an 18 mm or 24 mm frame opening depending on the intended format.

### Viewfinder

# Recommended lenses

While pretty much all DA lenses (designed for APS-C digital SLRs) will cover half-frame and square image sizes, the lens hoods are sometimes too tight. Especially on lenses like the 21mm Limited, which have very tight hoods with a well defined aspect. Since the half-frame image is rotated 90° compared to the shape of the hood opening, it can sometimes create a vignette.

* **_Pentax-M 28mm f2.8:_** Best budget lens. If you just want to get shooting for the least amount of money. No autofocus, aperture priority only, but it's a good slightly wide, normal focal length. If you spring for the Pentax-A series, you'll be able to shoot in all exposure modes including shutter priority and program.
* **_Pentax-DA 35mm F2.4 AL:_** Next best budget lens. A more typically normal field of view along with autofocus capability. The aperture's not that fast and the build quality is plasticky, but it pairs well with the MZ-3.
* _**Pentax-FA 31mm f1.8 Limited:**_ Best all-around. Great focal length. Fast aperture. A little pricey but used copies of the older SMC version can be found for around $300. The large grip on the PZ-1p helps to balance the slightly larger lens.
* _**Pentax-DA 21mm f3.2 Limited:**_ Best snapshot lens. Nice and wide for getting in close. Super compact. Snappy autofocus. A really wonderful option.
* _**Pentax-FA 77mm f1.8 Limited:**_ Compact telephoto. A wonderful lens for portraits, with a bit of length and a nice big aperture for subject separation. The size feels just right on the PZ-1p.
* _**Pentax-DA 15mm f4 Limited**_: Compact wide angle. It's hard to find a non-fisheye lens this wide on any other half-frame system.