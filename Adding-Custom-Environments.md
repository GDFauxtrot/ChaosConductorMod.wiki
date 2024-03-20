(This aspect of the mod is **extremely** underbaked and will need more work put into it! However, you'll be able to create simple environments with custom background art with what's been created so far.)

***

In order to add custom environments to your game, you will first need to follow the guide for "[Writing Your First Custom Story](https://github.com/GDFauxtrot/ChaosConductorMod/wiki/Writing-Your-First-Custom-Story)" up to the "[Starting Off Your Story](https://github.com/GDFauxtrot/ChaosConductorMod/wiki/Starting-Off-Your-Story)" section. (tl;dr you will just need a custom story folder in the "customs" folder you placed from your Chaos Conductor download!)

***

Inside your custom story folder, create a folder titled "Environments" (case insensitive!), then inside the "Environments" folder, create a folder whose name matches the name of the environment you're adding to the game.

From here, you'll be able to add environment background art by dropping in the entire background as a PNG titled "BG.png" *That's it!*

Note that the size of your background must be AT LEAST 1920 pixels wide and 1080 pixels tall! Most backgrounds in-game are much wider (>2500px) and a little bit taller (>1140px), typically to allow the screen to scroll across the background during establishing shots.

To apply this custom environment to a scene in-game, simply refer to it by the folder name in Ink as a knot tag:

```
=== Scene_MyFirstMod ===
# environment: CustomEnvironment
...
```

And you're done! (For the most part...)

***

But, how is the background applied in-game? Is the art stretched or squashed to fit the screen? Is it centered? Can I change the background to something else at any time?

Well, first off, background art is not stretched or squashed at all! The art will simply be centered to fit onto the in-game canvas, which is 1920x1080 pixels in size (yes, even at different video resolutions).

Secondly, I have created a few extra C# functions to allow you to do a few more extra things. Take for example the following setup:

```
In customs/MyFirstMod/Environments/CustomEnvironment:
  - BG.png
  - AltBG.png

In customs/MyFirstMod/MyFirstMod.ink:
...
>>>>Custom_LoadEnvironmentImage(AltBG)
>>>>Custom_SetEnvironmentPos(1, 1)
...
```

In this example, we've created a background for CustomEnvironment, and another image called "AltBG.png" (though it can be named anything!). In our Ink file, we call a few special functions to switch backgrounds on-the-fly, and additionally, set the "position" of the background. The first function is pretty straightforward (use the specified image in the current environment's folder, without the file extension), but the second one needs a bit more explaining...

In short, think of your background's positioning like a scale from (0,0) to (1,1) for X (left/right) and Y (up/down): (0,0) is **top-left**, and (1,1) is **bottom-right**. The default position for custom backgrounds is centered, or (0.5,0.5).

So, if you want a background to be positioned to the center-right of the image, you would use (1,0.5): X is 1, for all the way to the right, and Y is 0.5, for the center.
