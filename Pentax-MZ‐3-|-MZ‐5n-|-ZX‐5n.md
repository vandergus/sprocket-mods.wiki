| Manufacturer | Model | PCB Files | Tested | Metering Modes | Focusing Screen | Alt Formats | Difficulty |
|---|---|:---:|:---:|---|:---:|:---:|:---:|
| Pentax | MZ-3<br>MZ-5n<br>ZX-5n | [Yes](../tree/main/assets/Pentax%20MZ-3) | Yes | Evaluative<br>Center<br>Spot | Removable | Half | Easy |

# Camera overview

The Pentax MZ-3, MZ-5n, and ZX-5n are essentially the same camera. The only functional difference is the 1/4000 shutter speed only available on the MZ-3. Aside from that, the differences are strictly cosmetic and regional accessibility. For the purpose of this project, they can be talked about as one camera.

The MZ-3 is an autofocus camera from the late 1990's. Its most distinguishing feature is its user interface. Instead of using buttons and modal command dials like most other cameras of the era, it uses a traditional shutter speed dial along with a few other switches and levers to control various functions. It also takes advantage of lens aperture rings to shoot in aperture priority or manual mode. The camera is quite small, but still manages to fit a built in flash, which makes it quite suited as a snapshot camera. It also has easily selectable center-weighted and spot metering modes, giving the user a lot of flexibility in choosing the best option for masking the viewfinder.

Maybe the biggest draw of the MZ-3 as a half-frame camera is the huge number of available lenses. It can use nearly any K-mount lens, including old manual focus lenses, film era AF lenses, as well as lenses made for modern digital SLRs. There are many compact primes designed for the smaller DSLR sensor size that are right at home on a half-frame camera. The main thing to be aware of when choosing a lens is the presence or lack of an aperture ring. Without an aperture ring, the camera will be limited to shutter priority and program exposure modes. Additionally, modern lenses with internal focusing motors will not work with the MZ-3's screw-driven AF system.

The biggest downside of the MZ-3 (and most other MZ cameras) is its baseline reliability. There is a plastic gear in the mirror mechanism that is particularly prone to failure and usually needs replacing, preferably with an upgraded brass version. That means the conversion process usually includes a more lengthy camera dissection to fix the broken gear in addition to the sprocket counter mod.

Aside from that, the camera is quite easy to convert. The sprocket counter is located on the bottom of the camera. Some disassembly is required to reach it but there is very little soldering involved, just the two wires that run to the counter PCB. The focusing screen is user changeable, which makes viewfinder masking very simple.  

# Frame advance options

The PCB file provided in this repository creates a half-frame film advance but there are other options. The table shows additional film advance lengths that can be created with various numbers of contacts.

| PCB Contacts | Contact Rotation | Sprockets per Advance | Length of Advance | Frames per Roll |
| :---: | :---: | :---: | :---: | :---: |
| 3 (stock) | 480° | 8.0 | 38.0 mm | 36 |
| 4 | 360° | 6.0 | 28.5 mm | 48 |
| 5 | 288° | 4.8 | 22.8 mm | 60 |
| 6 | 240° | 4.0 | 19.0 mm | 72 |

# Mod instructions

### Film Advance

A step-by-step guide for replacing the sprocket counter PCB can be found on [iFixit](https://www.ifixit.com/Guide/Pentax+ZX-5n+Sprocket+Counter+PCB+Replacement/181996).

### Film Chamber Mask

Cut two pieces of 7.5 mil mylar sheeting with dimensions of 24.8 mm X 16.0 mm. Make two marks on each side of the frame opening 6.5 mm from the edge. These show where the outside edges of the frame mask should end up. Use contact cement to attach the frame masks to the film chamber. Before the adhesive sets, adjust the frame opening so it is precisely 17 mm wide. Make sure the opening is consistent top to bottom and is centered in the original frame. Clean up any excess adhesive with isopropyl alcohol.

The dimensions of the mask can be adjusted to achieve an 18 mm frame opening as well.

### Viewfinder

# Recommended Lenses

While pretty much all DA lenses (designed for APS-C digital SLRs) will cover half-frame and square image sizes, the lens hoods are sometimes too tight. Especially on lenses like the 21mm Limited, which have very tight hoods with a well defined aspect. Since the half-frame image is rotated 90° compared to the shape of the hood opening, it can sometimes create a vignette.

* **_Pentax-M 28mm f2.8:_** Best budget lens. If you just want to get shooting for the least amount of money. No autofocus, aperture priority only, but it's a good slightly wide, normal focal length. If you spring for the Pentax-A series, you'll be able to shoot in all exposure modes including shutter priority and program.
* **_Pentax-DA 35mm F2.4 AL:_** Next best budget lens. A more typically normal field of view along with autofocus capability. The aperture's not that fast and the build quality is plasticky, but it pairs well with the MZ-3.
* _**Pentax-FA 31mm f1.8 Limited:**_ Best all-around. Great focal length. Fast aperture. A little pricey but used copies of the older SMC version can be found for around $300. It feels slightly unbalanced on the smaller MZ bodies due to its all metal construction, but it's not too bad. See the Pentax-FA 35mm f2 for a lighter weight option.
* _**Pentax-DA 21mm f3.2 Limited:**_ Best snapshot lens. Nice and wide for getting in close. Super compact. Snappy autofocus. A really wonderful option.
* _**Pentax-DA 70mm f2.4 Limited:**_ Super compact telephoto. A tiny lens that still provides quite a bit of reach. Not the fastest aperture but enough to get some background separation for pleasing portraits.
* _**Pentax-DA 15mm f4 Limited**_: Compact wide angle. It's hard to find a non-fisheye lens this wide on any other half-frame system.