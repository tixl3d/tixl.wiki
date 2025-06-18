# Notes on Implementing ArtNet Support

## Preface

Based on the support from @banidu, @nr4, @messy, and @yoda, we implemented and tested how to control lights with TiXL. This allows you to combine visuals with tightly synchronized and controlled stage light effects.

## What You Need to Know About ArtNet and DMX

If you're already familiar with this, you can skip this section (or verify and improve it). DMX is similar to MIDI: it's old, it works, but it sucks—because it feels like a technology that should have been long forgotten and replaced with something more precise, flexible, and well-documented. Dream on.

DMX defines that we can use blocks of 512 bytes (i.e., channels of integer values between 0 and 255) to control *fixtures* (i.e., types of lighting equipment). Such a block is called a universe, and you can have a limited number of those.

DMX defines how a light connected to a universe (i.e., a DMX wire) uses a range of bytes to control its parameters. For example, two lights of a certain fixture type might use 3 bytes to drive their RGB color and brightness. Then, in our universe, we could define that one starts at index 0 and the other at index 8. The start index (0 and 8) has to be configured via the on-screen menu on each light.

With DMX, updates are always complete: the whole 512 bytes for each universe are pushed in a single go, typically at 20–40 fps depending on the DMX hardware. ArtNet defines how DMX can be used over Ethernet by mapping IP address ranges to universes.

### Problems

**Poor resolution:** Obviously, a value range of 0–255 might be good enough for light intensity, but for rotations we need at least a second byte for higher precision. Most moving heads support that.

**Missing fixture definitions:** Each vendor defines their own channel mappings for their products. Most fixtures also support different *modes* using more or fewer channels. There’s no proper free database of fixture definitions, and vendors aren’t motivated or required to provide specs in a machine-readable format.

We don’t currently support fixture type imports. While [MA Lighting Fixture Share](https://fixtureshare.malighting.com) offers \~50,000 definitions, they cannot legally be used elsewhere. The only free and open option, [OFL](https://open-fixture-library.org), has about 700 definitions. [OpenGDTF](https://gdtf-share.com) might eventually improve this situation.

Long story short: to drive lights with TiXL, you will need to enter the channel mapping for each light manually using the vendor's PDF documentation.

### TL;DR

Every frame, we send one or more 512-byte blocks (universes) with control signals (channels). Each light (fixture) uses a slice of these bytes to update its state.

## Driving Lights with TiXL

The integration uses a modular setup with multiple operators:

![alt text](images/image-3.png)

You define **Points** with your light information.

**PointsToArtnetLight** converts *Points* (and their `Color`, `Orientation`, `FX1`, `FX2`) into DMX value sequences. Through various parameters, you define which channels correspond to which attributes.

**[ArtnetOutput](lib.io.artnet.ArtnetOutput)** broadcasts these value sequences.

### PointsToArtnetLight

We added a new grid display mode to inspect the output values of **PointsToArtnetLight**:

![alt text](images/anim-1.gif)

In our case, the light fixture uses 15 channels (set via `FixtureChannelSize`). We adjust the grid’s column count accordingly and can verify how point attributes like color and rotation are mapped to 0–255 values.

⚠️ DMX channel indices start at 1. For convenience, we follow this convention in all `*Channel` parameters and convert internally (i.e., Channel #1 maps to index 0).

### Combining Multiple Fixture Types

Use the \[MergeIntLists] operator to merge outputs from multiple fixture definitions into a single universe:

![alt text](images/anim-2.gif)

The `Length` parameter ensures a 512-byte buffer. The optional `StartIndices` parameter allows manual offset placement for each fixture.

### Light Orientations

Controlling “moving heads” (lights with servo motors) is more advanced.

Getting *some* rotation is straight forward: Just activate the  `GetRotation` Parameter in **PointsToArtnetLight**, enter the correct channel ids, and the light will do _something_. 

To set this up precisely, e.g. so that a group of spotlight will follow a point in space, will require more work:

![alt text](images/anim-3.gif)

1. You probably want to create an accurate (\~5cm) 3D model of your setup (e.g., in Blender).
2. Position your light points using the **VisualizeSpotLights** helper.
3. Enable *Show Gizmos* in the output window, select points, and move them with transform handles.
4. Adjust orientations.
5. Apply effects to the points.
6. **Combine** effect points with reference points.
7. Enable `WithReferencePoints` in **PointsToArtnetLight**.

## Additional Resources

### NuGet Packages

* [https://github.com/HakanL/Haukcode.ArtNet](https://github.com/HakanL/Haukcode.ArtNet)
* [https://github.com/DMXControl/ArtNetSharp/blob/main/Examples/ControllerExample/Program.cs](https://github.com/DMXControl/ArtNetSharp/blob/main/Examples/ControllerExample/Program.cs)

### Example Mapping Table

* [https://www.germanlightproducts.com/wp-content/uploads/2020/05/JDC-Line-500-DMX-Channel-Index-Rev-20211129-01.pdf](https://www.germanlightproducts.com/wp-content/uploads/2020/05/JDC-Line-500-DMX-Channel-Index-Rev-20211129-01.pdf)

### Possibly Useful

* [Open Fixture Library](https://open-fixture-library.org/generic/drgb-fader)
* [Fixture.id](https://www.fixture.id/) for finding compatible alternatives
* [MA Fixture Share](https://fixtureshare.malighting.com) (proprietary, not usable)
* [OpenGDTF](https://gdtf-share.com) and [GitHub](https://github.com/mvrdevelopment/spec) for open fixture standards
