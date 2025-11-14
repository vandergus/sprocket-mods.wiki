| Manufacturer | Model | PCB Files | Tested | Metering Modes | Focusing Screen | Alt Formats | Difficulty |
|---|---|:---:|:---:|---|:---:|:---:|:---:|
| Pentax | MZ-6<br>ZX-L | [Yes](../tree/main/assets/Pentax%20MZ-3) | Yes | Evaluative<br>Spot | Removable | Half | Easy |

# Camera overview

The Pentax MZ-6 and ZX-L are the same camera with different regional names. They are compact autofocus cameras from the late 1990's, but not entry level by any means. They're packed with advanced features like double exposure, built-in flash, exposure bracketing, and customizable user functions. 

Maybe the biggest draw of the MZ-6 as a half-frame camera is the huge number of available lenses. It can use nearly any K-mount lens, including old manual focus lenses, film era AF lenses, as well as lenses made for modern digital SLRs. There are many compact primes designed for the smaller DSLR sensor size that are right at home on a half-frame camera. And unlike the MZ-3, the MZ-6 has on-body aperture controls, meaning it can fully utilize newer digital era lenses. It can shoot in aperture priority without an aperture ring on the lens. Unfortunately, the metering modes on the camera are somewhat limited. It has the same reliable evaluative metering as other Pentax cameras but no center-weighted mode, and spot metering is only available through the exposure lock feature. Without good alternative metering modes, viewfinder masking is not recommended and more subtle field of view indications should be used to mark the half-frame area.

The biggest downside of the MZ-6 (and most other MZ cameras) is its baseline reliability. There is a plastic gear in the mirror mechanism that is particularly prone to failure and usually needs replacing, preferably with an upgraded brass version. That means the conversion process usually includes a more lengthy camera dissection to fix the broken gear in addition to the sprocket counter mod.

Aside from that, the camera is quite easy to convert. The sprocket counter is located on the bottom of the camera. Some disassembly is required to reach it but there is very little soldering involved, just the two wires that run to the counter PCB. The focusing screen is user changeable, which makes viewfinder modification very simple.  

# Frame advance options

The PCB file provided in this repository creates a half-frame film advance but there are other options. The table shows additional film advance lengths that can be created with various numbers of contacts.

| PCB Contacts | Contact Rotation | Sprockets per Advance | Length of Advance | Frames per Roll |
| :---: | :---: | :---: | :---: | :---: |
| 3 (stock) | 480° | 8.0 | 38.0 mm | 36 |
| 4 | 360° | 6.0 | 28.5 mm | 48 |
| 5 | 288° | 4.8 | 22.8 mm | 60 |
| 6 | 240° | 4.0 | 19.0 mm | 72 |

# Mod instructions

# Using a converted camera

# Recommended Lenses

While pretty much all DA lenses (designed for APS-C digital SLRs) will cover half-frame and square image sizes, the lens hoods are sometimes too tight. Especially on lenses like the 21mm Limited, which have very tight hoods with a well defined aspect. Since the half-frame image is rotated 90° compared to the shape of the hood opening, it can sometimes create a vignette.

* **_Pentax-M 28mm f2.8:_** Best budget lens. If you just want to get shooting for the least amount of money. No autofocus, aperture priority only, but it's a good slightly wide, normal focal length. If you spring for the Pentax-A series, you'll be able to shoot in all exposure modes including shutter priority and program.
* **_Pentax-DA 35mm F2.4 AL:_** Next best budget lens. A more typically normal field of view along with autofocus capability. The aperture's not that fast and the build quality is plasticky, but it pairs well with the MZ-6.
* _**Pentax-FA 31mm f1.8 Limited:**_ Best all-around. Great focal length. Fast aperture. A little pricey but used copies of the older SMC version can be found for around $300. It feels slightly unbalanced on the smaller MZ bodies due to its all metal construction, but it's not too bad. See the Pentax-FA 35mm f2 for a lighter weight option.
* _**Pentax-DA 21mm f3.2 Limited:**_ Best snapshot lens. Nice and wide for getting in close. Super compact. Snappy autofocus. A really wonderful option.
* _**Pentax-DA 70mm f2.4 Limited:**_ Super compact telephoto. A tiny lens that still provides quite a bit of reach. Not the fastest aperture but enough to get some background separation for pleasing portraits.
* _**Pentax-DA 15mm f4 Limited**_: Compact wide angle. It's hard to find a non-fisheye lens this wide on any other half-frame system.