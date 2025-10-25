Inkscape is a free, opensource, vector graphics software. Having been
less than version 1 for slightly less time than OpenSSL was, it is has
now achieved "production" status with version 1. It can be downloaded
for your system from [Inkscape.org](http://inkscape.org).

## to add

set the document space to the size for the large laser (ctrl-shift-r)

# Uses

It is useful for a lot of different things, but the initial focus of
this article is going to be for creating designs to laser cut.

# Getting started

- Install software. I'll leave that to you. I'm running on a Mac, so
  screenshots will be from there, but you can translate.

# Caveats

I'm largely self taught on Inkscape. So there might be things in this
documentation that are a terrible way to do something. That's the joy of
a wiki, update it with a better way if you know of one. Otherwise, this
is what works for me.

## Fix some defaults

### Units of measure

Listen, I get it, we live in America. But "freedom units" have little
place in precision and even less place in the software designed a decade
ago by a Chinese software development company. So, you'll want to change
your defaults to metric, or specifically, mm.

- Change the Document Properties to mm

<figure>
<img src="inkscape-document-properties.png"
title="inkscape-document-properties.png" width="250" />
<figcaption>inkscape-document-properties.png</figcaption>
</figure>

- Change the grid units to mm

<figure>
<img src="inkscape-grid-units.png" title="inkscape-grid-units.png"
width="250" />
<figcaption>inkscape-grid-units.png</figcaption>
</figure>

# Really getting started

## Create a new file

Standard stuff. File -\> New. Now, you're going to see this big box on
it. This is just your canvas, it is not something that is part of your
drawing.

<figure>
<img src="inkscape-canvas.png" title="inkscape-canvas.png"
width="250" />
<figcaption>inkscape-canvas.png</figcaption>
</figure>

## Basic controls

Now, if you're expecting

- Zoom out: - (i.e. hyphen, minus)
- Zoom in: + (i.e. plus sign)
- Other basic controls:

<figure>
<img src="inkscape-basic-controls.png"
title="inkscape-basic-controls.png" width="250" />
<figcaption>inkscape-basic-controls.png</figcaption>
</figure>

## Let's make a key chain tag

One of the most basic laser items, so good to start. Our key chain tag
is going to have 3 simple elements:

1.  Be a small rectangle, 3 cm x 10 cm
2.  Have a hole for the key ring to go through
3.  Have a name on it

### Draw rectangle

First, we're going to draw the outline of the tag. It's not important to
get the size precisely right because we'll change that in the next
section. You can actually size it by doing it initially, but want to
show the process for how you can do it for any element.

Select the rectangle tool.

<figure>
<img src="select-rectangle-icon.png" title="select-rectangle-icon.png"
width="250" />
<figcaption>select-rectangle-icon.png</figcaption>
</figure>

Then just click and drag to create the rectangle.

<figure>
<img src="click-and-drag-rectangle.png"
title="click-and-drag-rectangle.png" width="250" />
<figcaption>click-and-drag-rectangle.png</figcaption>
</figure>

### Resize rectangle

The rectangle isn't the size we wanted, so let's fix that. First, click
or click and drag to select the rectangle.

<figure>
<img src="select-arrow-then-rectangle.png"
title="select-arrow-then-rectangle.png" width="250" />
<figcaption>select-arrow-then-rectangle.png</figcaption>
</figure>

You can see where the Height and Width dimensions.

<figure>
<img src="beginning-rectangle-size.png"
title="beginning-rectangle-size.png" width="250" />
<figcaption>beginning-rectangle-size.png</figcaption>
</figure>

Just click into those and change them to the desired dimensions. You'll
recall we said 3 cm and 10 cm, which is 30mm and 100mm.

<figure>
<img src="resize-rectangle-to-30x100.png"
title="resize-rectangle-to-30x100.png" width="250" />
<figcaption>resize-rectangle-to-30x100.png</figcaption>
</figure>

### Draw hole

Now we need the key ring hole. So, we'll just make a circle. We want it
close to the area we want, and we'll center it in the enxt step.

<figure>
<img src="draw-circle.png" title="draw-circle.png" width="250" />
<figcaption>draw-circle.png</figcaption>
</figure>

### Align everything horizontal

There are all sorts of way to try to get this exact, but the best way is
to just let the software do it for you. You'll see there are all sorts
of options for alignment and distribution, we're going to have them
centered.

<figure>
<img src="align-circle.png" title="align-circle.png" width="250" />
<figcaption>align-circle.png</figcaption>
</figure>

Here is what it looks like afterwards.

<figure>
<img src="align-circle-result.png" title="align-circle-result.png"
width="250" />
<figcaption>align-circle-result.png</figcaption>
</figure>

### Add text

Select the text tool and type in your information.

<figure>
<img src="add-text.png" title="add-text.png" width="250" />
<figcaption>add-text.png</figcaption>
</figure>

### Resize text

Easiest way to resize is to just grab a corner and expand it. If you
want to make sure it expands proportionally (so it doesn't just stretch
width or height) it will do that if you just hold the Control key while
you do it.

<figure>
<img src="text-created-and-resized.png"
title="text-created-and-resized.png" width="250" />
<figcaption>text-created-and-resized.png</figcaption>
</figure>

### Align horizontal again

Just do the same thing we did for the circle above.

### Create layers

Layers are an easy way to separate the actions you might want on your
design. So, in our case we know we want to Cut and Engrave. This way we
can ensure we are organized on the export.

<figure>
<img src="create-new-engrave-layer.png"
title="create-new-engrave-layer.png" width="250" />
<figcaption>create-new-engrave-layer.png</figcaption>
</figure>

#### Move things to easy to remember layers

Now, when I took this screenshot I was on my laptop, so I did it through
the menus. You can also do this by selecting the object and using your
right mouse button to move it to a layer.

<figure>
<img src="move-text-to-engrave-layer.png"
title="move-text-to-engrave-layer.png" width="250" />
<figcaption>move-text-to-engrave-layer.png</figcaption>
</figure>

#### How to view layers

Make the layers either visible or not by clicking on the eye with the
unnaturally large eyelashes. Here you can see how these look.

<figure>
<img src="only-cut-visible.png" title="only-cut-visible.png"
width="250" />
<figcaption>only-cut-visible.png</figcaption>
</figure>

<figure>
<img src="only-engrave-visible.png" title="only-engrave-visible.png"
width="250" />
<figcaption>only-engrave-visible.png</figcaption>
</figure>

### Save your file

Make sure to save your file as an Inkscape svg.

<figure>
<img src="save-your-file-as-svg.png" title="save-your-file-as-svg.png"
width="250" />
<figcaption>save-your-file-as-svg.png</figcaption>
</figure>

### Object To Path

Now you want to turn your text in the file from being strokes (i.e.
connected lines) to paths (i.e. long lines with different directions).
This is done via the Path -\> Object to Path command.

<figure>
<img src="stroke-to-path.png" title="stroke-to-path.png" width="250" />
<figcaption>stroke-to-path.png</figcaption>
</figure>

You might want to save your file again as a different Inkscape SVG after
this step, because now that everything is a path, doing things like
editing text becomes annoying.

You can be done here if you're planning on working on the
<a href="Mini_60W_Laser" class="wikilink" title="Mini 60W Laser">Mini
60W Laser</a>, but if you want to work on the
<a href="Large_80W_Laser" class="wikilink" title="Large 80W Laser">Large
80W Laser</a> you'll need to save it as a different format.

#### Do NOT Object to Path Everything

Unless you have a very good reason. When you do that, you risk turning
lines you had, into pairs of strokes. If you select everything and then
do "Object to Path" on the whole object, this is what it will look like
when you bring it into
<a href="LaserCut" class="wikilink" title="LaserCut">LaserCut</a> on the
<a href="Large_80W_Laser" class="wikilink" title="Large 80W Laser">Large
80W Laser</a>.

<figure>
<img src="lasercut-all-s2p.jpg" title="lasercut-all-s2p.jpg"
width="250" />
<figcaption>lasercut-all-s2p.jpg</figcaption>
</figure>

Now, maybe it's not obvious what is wrong with this, after all, they're
all vectors, right?

<figure>
<img src="lasercut-bad-s2p.jpg" title="lasercut-bad-s2p.jpg"
width="250" />
<figcaption>lasercut-bad-s2p.jpg</figcaption>
</figure>

Notice how our cut lines, which used to be lines are now two lines. You
then get into the position of attempting to delete one and figuring out
which size you needed, etc. So, try to avoid that.

### Save your file as DXF 14 too

Simply "Save As" and choose DX 14 as your format type.

<figure>
<img src="save-your-file-as-dxf.png" title="save-your-file-as-dxf.png"
width="250" />
<figcaption>save-your-file-as-dxf.png</figcaption>
</figure>

Here are the options to select on the resulting popup.

<figure>
<img src="dxf-popup.png" title="dxf-popup.png" width="250" />
<figcaption>dxf-popup.png</figcaption>
</figure>

## Making Your Job Easier

You can actually make your job in LaserCut easier if you set some things
up in Inkscape. In particular, if you have a palette file configured in
InkScape you can assign the colors there, and they will survive the
transition to LaserCut. You might be tempted to try to do it with Layers
as well, but that doesn't work.

### Colors

There is a good [tutorial on
TinkerMill](http://wiki.tinkermill.org/index.php/Preparing_Files_With_Inkscape)
how how to setup Inkscape with a custom palette. I won't go into all of
the details of that, but TinkerMill does want you to login to download
their file. I didn't want to do that, so I created one by hand and
loaded it up per the instructions. And Inkscape got into a crash loop
that required me to burn it to the ground to get it running again. So, I
got a different file and got it to work. [Here it
is](https://wiki.heatsynclabs.org/wiki/File:lasercut.gpl). Follow the
directions from TinkerCad.

On the Inkscape side you can color code your items by using the "Fill &
Stroke" colors. In this case I have made "cut" red and "engrave" black.

<figure>
<img src="inkscape-colors.png" title="inkscape-colors.png"
width="250" />
<figcaption>inkscape-colors.png</figcaption>
</figure>

And this is the resulting DXF when imported into LaserCut or LighBurn

<figure>
<img src="lasercut-colors.jpg" title="lasercut-colors.jpg"
width="250" />
<figcaption>lasercut-colors.jpg</figcaption>
</figure>

Note that you'll still need to change the settings (upper right) on
speed/power/etc, but now it's already grouped. So, a little work in
Inkscape can save you some frustration on the laser side

# Get your file to the laser

The lasers behave differently, so the specifics for processing the files
will be on the individual laser pages. Regardless though, you're going
to be "Sneakernet"ing your file via a USB drive, so make sure you have
one handy.

- <a href="Mini_60W_Laser" class="wikilink" title="Mini 60W Laser">Mini
  60W Laser</a>
- <a href="Large_80W_Laser" class="wikilink" title="Large 80W Laser">Large
  80W Laser</a>

# External links

- [Ponoko Inkscape
  Tutorial](https://www.ponoko.com/blog/how-to-make/inkscape-vector-tutorials/)
- [TinkerMill
  tutorial](http://wiki.tinkermill.org/index.php/Preparing_Files_With_Inkscape)

<a href="Category:Laser" class="wikilink"
title="Category:Laser">Category:Laser</a>