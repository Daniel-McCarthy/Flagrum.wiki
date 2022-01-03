# Vertex Colors - Special Effects
## How to set up vertex color Ambient Occlusion as well as special effects such as dirt, magic damage and sweat

![](https://i.imgur.com/pqBEyaW.jpg)

Let’s start with an overview of what the vertex color layers
do and what they look like on in-game assets. 
If you want to follow along, you can see these by importing
any suitable model (generally outfits, and some of the 
full body NPC models) into Blender with the Flagrum add-on.

The first layer, natively named colorSet, looks like this.
Its use is controlling special effects that get applied to the
model. We will go back to this one later and examine
its color channels individually.

***

![](https://i.imgur.com/hN2e4XU.jpg)

The colorSet1 layer, aka the second layer from the top,
looks like this technicolor rave. 
Its use is controlling normal map strength based on
bone deformations.
As of right now, we don’t have a full understanding
of how this layer is created from the rig information,
so unless you somehow paint it manually and get it
correct, we’ll have to leave this off.
The good part is that it won’t really make a visible 
difference to your model if you just fill this layer with
black.
***

![](https://i.imgur.com/pFK15L3.jpg)

The colorSet2 layer contains baked Ambient Occlusion

This one is the easiest to prepare for your models.
All you need to do is bake AO to it.

Just switch your render engine
to Cycles and set your bake up
like so:

![](https://i.imgur.com/mLzaoEB.jpg)

The only thing you need to remember is that this 
layer must be the third from the top.
***

![](https://i.imgur.com/T8umsQZ.jpg)

We’re back with the first vertex color layer, but this time we’re
looking at each channel individually. The red channel is what
controls the magic damage effect. As you can see it has the
appearance of being mid-gray all over with lighter areas on top.

We’re going to prepare that channel by baking light from a lamp.
Add an area light and place it facing down at 3m high. Then set it
up like so, with the color set to about 70% brightness gray: 

![](https://i.imgur.com/pS5sDuo.jpg)

And prepare your bake settings like so:

![](https://i.imgur.com/1kbxXIz.jpg)

Finally, you will want to take the resulting texture into your
image editor and use a gradient overlay to adjust the brightness
to fine tune it to perfection. These settings work well for skin: 

![](https://i.imgur.com/swdgBNT.jpg)

20% brightness at 0% 

40% brightness at 75%

60% brightness at 100%

***
![](https://i.imgur.com/170ge08.jpg)

After the wild ride of magic damage we arrive at the
green channel of the first vertex color layer. This one
controls sweat and is vastly easier to prepare.

You pretty much want white on all skin meshes, and
black on clothes. If you want to be extra fancy,
add a splash of mid gray to shirts that would normally
get sweaty as well.

The easiest way about this is to fill the texture a solid 
color on all the meshes, and then go back in with a 
brush for that added detail.

***

![](https://i.imgur.com/5BOy2vh.jpg)

True to its appearance, the blue channel of the first color
layer controls dirt. 

In order to prepare this one, you will want to apply a
noise texture to your model. 

Start with a setup like
this going into your
shader’s color input

![](https://i.imgur.com/gQUaLDF.jpg)

Texture coordinate: Object

going into the vector input of a Noise Texture

The Noise Texture set to: 3D, scale: 8.9, detail: 1, roughness: 1, 
distortion: 0

Then a Color Ramp node set about how you see in this image.
Adjust until you get something like this for skin and leather:

![](https://i.imgur.com/Lt1T2xo.jpg)

and conversely
lower the contrast
to nearly zero for
the cloth meshes.

***

![](https://i.imgur.com/zEdzyuH.jpg)

Now comes the time to combine all the three channels
into one vertex color layer. 

The first step is making them into a single texture. 
All you need to do is put each texture into its respective
color channel.

Once you have that, bring that image back into Blender
and set it to the diffuse color of your model.

The next step is using the Bake Vertex Color add-on to
bake your texture into the color layer. Just set it up like so:

![](https://i.imgur.com/qInkput.jpg)

If you don't have the Bake Vertex Color add-on yet, [get it here](https://3dbystedt.gumroad.com/l/zdgxg)

Once you have all your layers prepped, there is one
las thing to remember.
Flagrum and the game both rely on layer ORDER to get
these set up how they should be.
So make sure that the layers are, top to bottom, appearing
in the correct order in Blender before exporting.

Hope you enjoy being able to make your mods get dirty
and sweaty and damaged~! <3 