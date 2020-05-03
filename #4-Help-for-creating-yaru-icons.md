## Basic principles

### Style

The Yaru icons are based on [the Suru icon set](https://github.com/snwh/suru-icon-theme).  The main difference is that we use a mix of shapes for app icons, rather than a uniform squircle.

Here are two Suru icons:

![Suru camera icon](https://raw.githubusercontent.com/snwh/suru-icon-theme/2d8102084eaf194f04076ec6949feacb0eb4a1ba/src/fullcolor/apps/camera-app.svg)

![Suru help icon](https://raw.githubusercontent.com/snwh/suru-icon-theme/2d8102084eaf194f04076ec6949feacb0eb4a1ba/src/fullcolor/apps/help-app.svg)

...and here are the corresponding Yaru icons:

![Yaru camera icon](https://raw.githubusercontent.com/ubuntu/yaru/257537c17db6e1539f4218371671f12ba00ddad9/icons/src/fullcolor/apps/camera-app.svg)

![Yaru help icon](https://raw.githubusercontent.com/ubuntu/yaru/257537c17db6e1539f4218371671f12ba00ddad9/icons/src/fullcolor/apps/help-app.svg)

As you can see, apart from the overall shape of the icon, the style is the same.  So, you should follow the [Suru style guide](https://snwh.org/suru/guidelines).  This includes instructions for drop shadows and highlights.

(You'll probably find plenty of Yaru icons that deviate slightly from the Suru guidelines.  This is because we were learning as we went along and made a lot of icons in a short period of time.  If you find a wobbly drop shadow, please feel free to fix it with a PR!)

Our four basic shapes are circle, square, and two kinds of oblong (portrait and landscape).  When you want to make a new icon, copy the svg for an existing one and re-use the basic shape.

### The golden rule

The "golden rule" of contributing icons is to draw as little as you can get away with!

Think about what your icon needs to show.  If we already have a similar design, copy it and modify it, rather than making an icon from scratch.

For a real example of this, compare the generic documents app, which has been part of the theme for ages:

![Yaru documents icon](https://raw.githubusercontent.com/ubuntu/yaru/257537c17db6e1539f4218371671f12ba00ddad9/icons/src/fullcolor/apps/documents-app.svg)

...with the more recent Evince icon, which was adapted from it:

![Yaru Evince icon](https://raw.githubusercontent.com/ubuntu/yaru/257537c17db6e1539f4218371671f12ba00ddad9/icons/src/fullcolor/apps/evince.svg)

When you need a particular element for your icon, see if it already exists somewhere in Yaru.  For instance: if you need a pencil, copy the pencil from [this icon](https://github.com/ubuntu/yaru/blob/master/icons/src/fullcolor/apps/accessories-text-editor.svg).  There are several ways to draw a pencil, so we want to make sure there's some consistency in the theme.

### Colour

Wherever possible, we try to use [the same palette as Suru icon set](https://snwh.org/suru/guidelines).

Gradients should start and end with a Suru shade.  To avoid gradients that are too dramatic, the two colours should normally be a) next to each other on the Suru colour grid and taken b) from the same column.  If in doubt, reuse gradients that already appear in a Yaru icon.

Not all tones have to come from the Suru palette.  For instance: the Suru greys are quite warm.  If you need a cooler grey, you can copy the gradient from [the device icons](https://github.com/ubuntu/yaru/blob/master/icons/src/fullcolor/devices/drive-harddisk.svg).

**Couple of tips for "maximum Yaru" ( = consistency):**

- See if there's an existing icon with a backplate that has the right proportions (in the example of a game-controller the keyboard icon is probably closest)
- If there isn't any that's quite right, start with [the horizontal oblong template](https://github.com/ubuntu/yaru/pull/1920/commits/94c93920db47aec3d475b06cd154e982a17ff7e8#diff-89660b729cdd4da6b13349e61341b99f) from the draft PR with the new templates
- Save a copy of it
- Make the baseplate layer visible, padlock it so you don't accidentally edit it, and press # for grid:

![image](https://user-images.githubusercontent.com/38893390/75063861-b1759480-54dd-11ea-80d7-c3958d278fa9.png)

- Ctrl-A to "select all" and then click edit paths by node:

![image](https://user-images.githubusercontent.com/38893390/75063922-d66a0780-54dd-11ea-992e-162d26168728.png)

- When the nodes appear, click/drag a box to select all the nodes that make the top two corners of the baseplate only, which will also pick up the shadow:

![image](https://user-images.githubusercontent.com/38893390/75064068-23e67480-54de-11ea-802e-28206249f15a.png)

- You can now press the down key repeatedly to lower the top of the baseplate _without_ deforming (squashing) the curve of the corners
- Make sure the top edge is still aligned with the grid (two presses of the down key = one whole grid square lower - so do a number that's a multiple of two)
- Repeat the process on the nodes of the bottom edge, moving it up by the same amount so the baseplate is centred
- If any elements get left behind (like the pale highlight on the top edge and the dark lowlight on the bottom edge) click them individually and use the arrow key to move them precisely back onto the baseplate
- You now have a baseplate that's your chosen dimensions, with the corners having exactly the right curves and the drop shadow exactly right for the theme:

![image](https://user-images.githubusercontent.com/38893390/75064458-eafacf80-54de-11ea-8ac5-1db2edd7bcee.png)
- And you can edit the gradient and add your buttons, etc., in the pictogram layer 

________________________________________________________________

**Tips on baseplates**

drawing a completely new backplate shape is possible, just harder  :)  We copy the styling of the existing backplates so the new shape fits in.  The full size version has these features:

![image](https://user-images.githubusercontent.com/38893390/75066232-57c39900-54e2-11ea-8159-5aaa58bd0824.png)

The smaller sizes have these features (note pixel grid):

![image](https://user-images.githubusercontent.com/38893390/75065967-db30ba80-54e1-11ea-9128-0e15ec46e94e.png)

Having the backplate under the outline, but slighter smaller, does nice things when the icon renders at 100% size on the desktop :)

Small icon baseplate begins and ends halfway through a pixel:

![image](https://user-images.githubusercontent.com/38893390/75066456-c6a0f200-54e2-11ea-87f5-55cba8ebb033.png)

1px black outline (40 opacity) goes on top, starting and ending at whole pixels:

![image](https://user-images.githubusercontent.com/38893390/75066524-ea643800-54e2-11ea-8c85-71cf22c32af1.png)

1px highlight goes inside that...  looks like this one is a tiny bit too fat  :)  but it's a fraction of a pixel, it wouldn't affect the exported png:

![image](https://user-images.githubusercontent.com/38893390/75066579-ff40cb80-54e2-11ea-8e12-fecba9284dbd.png)

________________________________________________________________

**Creating a custom baseplate**

First, here are the detailed instructions for making the 256px background in a new shape - I will do the smaller icons next.

First of all, load an icon template, make the baseplate layer visible, and delete the 256px background.  Then draw the shape you want centred in the 256px canvas.  It's important that this is a single object, so, if you make it out of multiple objects (I used two circles and a rectangle), select them all and do Path --> Union before you continue:

![image](https://user-images.githubusercontent.com/38893390/75111489-63be7080-5632-11ea-94c9-63134b91f4b8.png)

Now make the baseplate layer invisible and add a gradient.  Ideally nick the gradient from an existing icon.  Here, I've used the gradient from the keyboard device icon.  The darker bit should be at the top:

![image](https://user-images.githubusercontent.com/38893390/75111508-a2542b00-5632-11ea-8672-86290c60cf02.png)

Next we add the top highlight.  Copy your shape, turn the copy to white with opacity 30, and put it exactly on top of your shape:

![image](https://user-images.githubusercontent.com/38893390/75111541-f0692e80-5632-11ea-8eb2-f4bb3a8d25b1.png)

Copy the white opacity 30 shape and put it on top of that, then use the down key to move it 2px down:

![image](https://user-images.githubusercontent.com/38893390/75111550-1989bf00-5633-11ea-8a3c-a9098474bdf6.png)

Hold the shift key so you can select both of your white opacity 30 shapes:

![image](https://user-images.githubusercontent.com/38893390/75111565-4fc73e80-5633-11ea-9715-09e5b90ccf5f.png)

Then do Path --> Difference.  The second shape will delete the part of the first shape that it overlaps, leaving a 2px highlight that follows the contour of your controller:

![image](https://user-images.githubusercontent.com/38893390/75111571-5ce42d80-5633-11ea-82d6-550cf9529f6c.png)

Now you repeat the highlight process at the bottom, with some differences.  Instead of making shapes that are white opacity 30, you make two shapes that are _black_ opacity _20_.  Instead of pressing the down key, you press the up key.  When you do the Path --> Difference function, it will make the 2px lowlight along the bottom:

![image](https://user-images.githubusercontent.com/38893390/75111596-c19f8800-5633-11ea-960d-cd806e822dd1.png)

Now you just need to add the subtle drop shadow.  Copy your background shape **twice**, put both copies on top of the background, and make them black.

Now use the pixel controls at the top of Inkscape to move both of them down by 1px (you can't use the down key for this because each press of the down key is 2px).

Make the first black shape blur 1, opacity 10.  Then, with it selected, press the "End" key to move it to the back of the layer, so it's behind the controller.  Make the second black shape blur 4, opacity 20 and press the "End" key on that as well.  Both shadow elements are now behind the controller.

Voila!  You've turned your new shape into a 256px Yaru background:

![image](https://user-images.githubusercontent.com/38893390/75111637-2eb31d80-5634-11ea-8d13-cfc5124d2ef4.png)

_______________________________________________________________

Instructions taken from https://github.com/ubuntu/yaru/issues/1951
Made by @ubuntujaggers