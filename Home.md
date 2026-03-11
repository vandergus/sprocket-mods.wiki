# How the mod works

Many auto-advancing cameras use an electro-mechanical sprocket counter to control the film advance. The device consists of two main components, a rotating gear with metal spring fingers and a PCB with a circular pattern of contacts. The two pictures below show an example of the sprocket counter from the Pentax PZ-1p. The small black gear is directly connected to the sprocket in the film chamber of the camera. As film is pulled over the sprocket by the motor advance, the black gear spins and turns the larger sweeper gear. The sweepers spin on the PCB switching the connection from open to closed and vice versa. By counting the number of pulses, the camera can regulate the amount of film pulled from the cannister during the automatic advance.

<img
  src="https://github.com/vandergus/sprocket-mods/blob/main/assets/images/Pentax%20Z-1%20Sprocket%20Counter%20Annotated.jpg"
  alt="Viewfinder with mask"
  width="400"> 
<img
  src="https://github.com/vandergus/sprocket-mods/blob/main/assets/images/Pentax%20Z-1%20Sprocket%20Counter%20PCB.jpg"
  alt="Viewfinder with scribed lines"
  width="400">   

The mechanism varies from brand to brand and from model to model. Sometimes the pattern of contacts is different, sometimes the PCB spins instead of the metal contacts, but the basic concept is the same. A rotary contact creates a series of pulses that is monitored by the camera's software to measure and control the film advance. 

The following plots illustrate what is happening in the electronics during a film advance. The motor voltage is shown in blue while the signal from the sprocket counter is in orange. First, the motor is turned on indicated by an increase in the motor voltage. Next, the film starts to move, spinning the rotary contact. This creates a series of pulses and after 8 pulses, the motor is turned off and the film advance is stopped.

<img src="https://github.com/vandergus/sprocket-mods/blob/main/assets/images/Pentax%20MZ-3%20Full%20Advance%20Oscilloscope%20Data.png"
  alt="Pentax MZ-3 Oscilloscope Data"
  width="800"> 

<img
  src="https://github.com/vandergus/sprocket-mods/blob/main/assets/images/Pentax%20MZ-3%20Sprocket%20Count%20PCB%20Compare.jpg"
  alt="Film chamber mask"
  width="400"
  align="right"> 

This data was collected from a Pentax MZ-3, which has a contact geometry different from the PZ-1p (see right). The stock PCB has three contact spokes, which results in 6 pulses per revolution (a complete film advance requires more than one revolution). The modded PCB for the Pentax MZ-3 has three additional spokes, which doubles the rate of the pulses. Since the pulses occur more frequently, the camera will reach 8 pulses sooner and, in this case, stop advancing the film after just 4 sprockets have passed. In other words, it creates a half-frame film advance.
<br clear="left"/>

<img src="https://github.com/vandergus/sprocket-mods/blob/main/assets/images/Pentax%20MZ-3%20Half%20Advance%20Oscilloscope%20Data.png"
  alt="Pentax MZ-3 Oscilloscope Data"
  width="800"> 

### Film advance length

When determining the new film advance for a camera, it's important to consider not just the target image size but also the spacing between frames. For full frame, the film advance is defined as being 8 sprocket holes long. This works out to a 38 mm length of film, which accommodates a 36 mm wide image with 2 mm spacing between frames. A half-frame film advance is 4 sprockets long, or 19 mm. Some cameras use a "true" half-frame image size of 18 mm but have to sacrifice frame spacing. Others use an image size of 17 mm and keep 2 mm in-between (e.g. the Pentax 17). Most of the instructions presented here recommend a 17 mm image size and staying as close as possible to a 2 mm frame spacing, but it's not the only way to do things. 

Depending on the specific design of a camera's sprocket counter, and what image size is being created, the choice of film advance can involve some compromise. For example, when converting a Pentax PZ-1p to shoot square format you can't achieve exactly 26 mm for the film advance. But you can get [25.3 mm](https://github.com/vandergus/sprocket-mods/wiki/Pentax-Z%E2%80%901p-%7C-PZ%E2%80%901p#frame-advance-options), which is pretty close. With the Pentax MZ-3, on the other hand, the closest you can get is [28.5 mm](https://github.com/vandergus/sprocket-mods/wiki/Pentax-MZ%E2%80%903-%7C-MZ%E2%80%905n-%7C-ZX%E2%80%905n#frame-advance-options), which leaves a lot of wasted film between frames. 

### Film chamber mask

<img
  src="https://github.com/vandergus/sprocket-mods/blob/main//assets/images/Film%20chamber%20mask.jpg"
  alt="Film chamber mask"
  width="400"
  align="right">  
  
The opening in the film chamber needs to be reduced to expose a smaller area of film. Black PET or mylar sheets work well as a mask because the material is opaque, thin, easy to cut and sturdy enough to hang over the opening. If the sheets are shiny, use a fine grit sand paper to create a matte finish. This will reduce reflections of stray light onto the film.

Cut the material to the necessary dimensions and attach with contact cement. Contact cement creates a sturdy bond but can be removed with a mild solvent if the mask needs to be adjusted or taken out. 7.5 mil thick sheets should sit below the surface of the rails allowing the film to pass over top without interference. Use calipers or a spacer block to ensure the width of the opening is correct. Also check that the new opening is centered in the original frame.
<br clear="left"/>

### Viewfinder indications

Lastly, the viewfinder needs to be modified to indicate the new field of view. There are two main options and the best one depends on the the metering modes of the camera as well as user's personal preferences.

The first option is to mask the viewfinder in a manner similar to the film chamber. Cut a piece of the mylar sheet and place it above or below the focusing screen (whichever leaves focusing unaffected). This creates a central area the size of the new format with pure black areas on either side. Some users prefer seeing only the final frame without extra information in the viewfinder. The main drawback of this strategy is its effect on evaluative metering. Since the metering cell measures the light on the focusing screen, it sees the large black areas on either side. It interprets this as part of the scene and calculates an exposure much higher than what the real scene calls for. Fortunately, center weighted and spot metering modes are not affected by the masked areas. If your camera has these modes available, a viewfinder mask is a good solution.

The second option is to create markings on the focusing screen indicating the new field of view. For example, two lines can be scribed onto the matte side of the screen that appear as faint lines in the viewfinder. The main downside is that the markings can be harder to see in busy scenes and the user has to think more about what is in the frame and what isn't. But for cameras with limited metering modes, it's a good solution as the markings will not affect the accuracy of the meter readings.

<img
  src="https://github.com/vandergus/sprocket-mods/blob/main/assets/images/Viewfinder%20with%20mask.jpg"
  alt="Viewfinder with mask"
  width="400"> 
<img
  src="https://github.com/vandergus/sprocket-mods/blob/main/assets/images/Viewfinder%20with%20lines.jpg"
  alt="Viewfinder with scribed lines"
  width="400">  

### Testing the film advance

You can test if the modified film advance is working correctly before shooting a live roll of film. Take a dead roll and load it in the camera. Put the camera in bulb mode and fire the shutter. Note that some cameras will have shutter locks or other safeguards in place to prevent the camera from shooting without a lens attached. Consult the user manual for specific instructions on how to disable them. While the mirror is up, use a pen or marker to mark the right and left edges of the frame. Repeat for several frames then rewind and unload the film. Pop the film door early to leave the leader out on the roll. Pull out the film and inspect the markings. They should represent where the exposed images will fall on the film.

<img
  src="https://github.com/vandergus/sprocket-mods/blob/main/assets/images/Frame%20advance%20marking.jpg"
  alt="Viewfinder with scribed lines"
  height="225">
<img
  src="https://github.com/vandergus/sprocket-mods/blob/main/assets/images/Frame%20advance%20test%20roll.jpg"
  alt="Viewfinder with scribed lines"
  height="225"> 

# What cameras can be converted

Fully mechanical cameras use a series of gears connected between the advance lever and the sprocket to pull film from the cannister. The amount of film pulled is determined by the nature of the gearing. One full actuation of the lever (sometimes two) will yield a full advance. Changing the length of the advance usually means changing the physical gearing in the system. Not a simple task.

Early auto-advancing cameras used similar systems but simply replaced the advance lever with a motor. The motor is still geared directly to the sprocket, which means it won't spin freely if you try to rotate it with your finger. These cameras don't typically use the rotary sprocket counters and aren't eligible for sprocket-mods.

The next generation of cameras, most common in the late 80s and 90s, are when rotary sprocket counters became popular. Many models across all the major brands used similar mechanisms. See the table below for a list of cameras from this era.

Eventually, the latest model film cameras moved away from electro-mechanical sprocket counters in favor of optical counters. They use an IR LED and a sensor in place of the sprocket. As the film travels, they detect the openings in the film base and measure how much has passed by. Cameras from this era won't have any sprockets at all in the film chamber.

With this understanding, the following criteria can be used to identify cameras where this mod could potentially be used.

1. Uses motor driven film advance
2. Has a sprocket in the film chamber
3. The sprocket is free spinning

The following table lists cameras that meet these criteria. Some conversions have been fully developed and tested while others are only speculative. See the individual camera pages for more details about converting specific models. If you think a particular camera model is missing from the table, check out this [discussion thread](../discussions/2) to recommend new additions.

| Manufacturer | Model | PCB Files | Tested | Metering Modes | Focusing Screen | Alt Formats | Difficulty |
|---|---|:---:|:---:|---|:---:|:---:|:---:|
| Canon| EOS 620<br>EOS 650 | No | No | Evaluative<br>Spot | Removable |  |  |
| Canon| [EOS Rebel<br>EOS 1000](Canon-EOS-Rebel-%7C-EOS-1000) | No | No | Evaluative<br>Center<br>Spot | Fixed | Half | Hard |
| Minolta | [Maxxum 3000i<br>Dynax 3000i<br>Alpha 3700i](Minolta-Maxxum-3000i-%7C-Dynax-3000i-%7C-Alpha-3700i) | No | No | Evaluative<br>Center | Removable | Half<br>Square | Medium |
| Minolta | [Maxxum 600si<br>Dynax 600si<br>Alpha 507si](Minolta-Maxxum-600si-%7C-Dynax-600si-%7C-Alpha-507si) | No | No | Evaluative<br>Center<br>Spot | Removable | Half<br>Square | Medium |
| Minolta | [Maxxum 7xi<br>Dynax 7xi<br>Alpha 7xi](Minolta-Maxxum-7xi-%7C-Dynax-7xi-%7C-Alpha-7xi) | No | No | Evaluative<br>Spot | Removable | Half<br>Square | Medium |
| Minolta | Maxxum 9<br>Dynax 9<br>Alpha 9| No | No | Evaluative<br>Center | | Half<br>Square | |
| Nikon | [N50<br>F50](Nikon-F50-%7C-N50) | [Yes](../tree/main/assets/Nikon%20N60) | Yes | Evaluative<br>Center | Removable | Half<br>Square | Medium |
| Nikon | [N60<br>F60](Nikon-F60-%7C-N60) | [Yes](../tree/main/assets/Nikon%20N60) | Yes | Evaluative<br>Center | Removable | Half<br>Square | Medium |
| Nikon | [N70<br>F70](Nikon-F70-%7C-N70) | No | No | Evaluative<br>Center | Removable |  |  |
| Nikon | N8008<br>F801 | No | No | Evaluative<br>Center | Removable |  |  |
| Nikon | [F100](Nikon-F100) | No | No | Evaluative<br>Center<br>Spot | Removable | | |
| Pentax | [MZ-3<br>MZ-5n<br>ZX-5n](Pentax-MZ%E2%80%903-%7C-MZ%E2%80%905n-%7C-ZX%E2%80%905n) | [Yes](../tree/main/assets/Pentax%20MZ-3) | Yes | Evaluative<br>Center<br>Spot | Removable | Half | Easy |
| Pentax | [MZ-6<br>ZX-L](Pentax-MZ%E2%80%906-%7C-ZX%E2%80%90L) | [Yes](../tree/main/assets/Pentax%20MZ-3) | Yes | Evaluative<br>Spot | Removable | Half | Easy |
| Pentax | [Z-1p<br>PZ-1p](Pentax-Z%E2%80%901p-%7C-PZ%E2%80%901p) | [Yes](../tree/main/assets/Pentax%20Z-1) | Yes | Evaluative<br>Center<br>Spot | Removable | Half<br>Square | Easy |
| Pentax | Z-5p | [Yes](../tree/main/assets/Pentax%20Z-1) | Yes | Evaluative<br>Center<br>Spot | Removable | Half<br>Square | Easy |

# How to choose a camera

# Where to get parts and supplies
