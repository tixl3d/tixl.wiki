# Building an Image Mosaic effect with Tooll3

In this article we will build an effect that uses a large set of images and to reconstruct a reference image. This challenged was proposed by newemka on the Tooll's challenge channel after seeing [this tutorial for TouchDesigner](https://www.youtube.com/watch?v=BtUkUp0JtI4&t=262s). We was also so kind as to provide an image set of 1001 images.

I thought that this tasks is a great example of a more complex shader setup in tooll and wanted to give it a try. To make it slightly more interesting, I didn't watch the original video to see what I would come up with.


## Initial thoughts
On first glance this effect seems very related to the [AsciRender] and the [DrawBillBoards] effect. For the first, Tooll sorts the characters in an texture atlas by brightness and then maps the brightness of the target image to a position in the sorted index list. This works rather well of luminosity, but for also reconstructing the color of the reference image, we will need another dimension.

The [DrawBillBoards] effect can use an optional reference fx-texture parameter to color it's sprites. If we then initialize and use an atlas-texture with all our image, we come surprisingly close to "faking it". Of course now every sprite permanently uses one of the source-image and this is definitely not what we want.

## A simple algorithm

If we think about the problem we have to solve, we can sumarize it as the following:

- We want to render a reprensentation of a reference image.
- For each position xy of this iamge, we have an RGB color.
- We want to find the source image where it's average color is closes to the reference RGB.
- We get that average color when scaling the source images to 1x1 pixel and accessing the lowest mip map level.

If we make small mental jump we see that RGB could also be thought as three coordinates xyz of a cube. I guess that's where the term color space comes from. So the best matching set image is the one with the smallest distance...

`Vector3.Distance(referenceImage.rgb - setImage.rgb);`

Sadly, if we want to do this search for every pixel in our reference-image, this is not going to be possible in realtime if we have more that a couple of 100 images in our set. If you do more experiments with compute shader development you'll notice that many algorithms are based on storing and sorting indices to other buffers. So, I decided that the basis for our effect will be a three dimensional lookup-table that holds the indices of the image with the closes average color within a color-space: It's basically a cube with the edge length of 256 (or which every color resolution we decide to use) where the buttom left corner [0,0,0] represents black and has an index the the darkest image in our set and to the right color [255,255,255] white with an index to the brightest color.

Filling that lookup table will be SLOW (yes in capital letters) because we have to do 256×256×256×1001 tests for it. The good thing: for a production use case this could be cached as 3d-texture that would uncompressed be 64mb if we decide to store our indexes with 4 bytes.

The loading of all images and generation of the lookup table takes several seconds on my GTX2080. I'm sure that with further optimization this could be reduced further until loading and decoding the images will become the bottle neck and further optimization (e.g. converting the images to DDS) will become necessary.

Whenever I hear the word "cache" I get a tingly feeling at my spine and hear Phil Karlton breathing [*There are only two hard problems in computer science...*](https://blog.frankel.ch/hard-things-computer-science/). We'll talk much more about caching and cache invalidation later.

## Overview

So here is what we have to do:

1. Load all images in our set folder
2. Create a texture-altas or array the can be used when drawing the billboards
3. Create a list of average colors for each of those
4. Write a compute shader that generate the lookup table
5. Write a billboard draw effect that uses a reference image, the lookup table and the texture-atlas to draw quads using the best matching texture.
6. Find a method on only initialize the image set and lookup table once.

Ideally you should open the [ImageMosaicExample] in Tooll and follow along. It has many comments and annotation to explain what's going one.

We grouped the final effect into 3 operators to separate and clarify the different stages: 
- [DrawMosaicExample]


## Loading images

Let's start with loading the images. For this we're using the [FilesInFolder] operator

![image](images/howto-mosiac/03-example-op.png)


