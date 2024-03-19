Continuing this guide, let's start by creating a knot for the ```modstart``` we wrote before. The name of the entry for ```modstart``` should match exactly the name of your knot, like so:

```
...
modstart: Scene_MyFirstMod
...
```
```
=== Scene_MyFirstMod ===
# inherit_environment: Library

>>>>ParseTags() # exit: allinstant

-> DONE
```

Note that I added a few more things after the knot declaration:

  * ```# inherit_environment``` is a special tag made for the knot itself. It is a way for you to use the existing "Library" environment from the game.
  * ```>>>>ParseTags()```, is a C# function call that accepts an argument in the form of a tag as the function to execute in the game -- in this case, it's calling some special parse function called ```exit```, and the method of exiting is ```allinstant```. More information can be found in the INK FUNCTIONS section!
  * ```-> DONE``` marks the very end of your custom story. If you do not include this at the end of your custom story, the game will not properly conclude and return to the main menu! Note that it is not necessary to have this in your starting knot unless it is the only knot you write for your story, and you can have multiple DONE markers across your custom story if it contains multiple endings.

The reason why the "ParseTags()" line is important is that it ensures that any characters on screen disappear the moment we enter this knot, as we wouldn't want any lingering characters sitting on screen when we get here. While it may not be entirely important to use this line for the start of your custom story, it's good practice to make sure your stage is cleared at the start of your knots.

Now, let's keep going!

We'll continue by kicking off a built-in music tune to play when we start off the story, and adding an establishing shot title card that displays during the fade-in transition, just like in-game:

```
~ emptyInventory()

>>>>PlayMusic(diningcar1)

>>>>EstablishingShot(Title Shot!)

~ ALLOW_SAVE_LOAD = true
```

...okay, so while the PlayMusic and EstablishingShot C# functions are pretty straightforward, I wasn't entirely truthful on what I wanted to do here -- there are a few more lines to dive into a bit deeper to further our understanding.

First off, the lines ```~ emptyInventory()``` and ```~ ALLOW_SAVE_LOAD = true``` use the squiggle symbol to denote evaluation in Ink. This also shows that there is a difference between functions written in Ink, and special functions written in C# by the developers. Think of Ink functions like the kinds of script functions *you* would be writing (minus a few special cases where the devs made theirs in Ink), and C# functions are the helper tools written for you to use by the devs that do some more complex things.

Documentation about the Ink evaluation lines can be found here (TODO FILL THIS OUT), but the reasoning for these lines being here are simple:

  * ```~ emptyInventory()``` will clear out all of the items in the player's inventory, except for one - an item simply named "menu". This function, while included in Conductor-Core.ink, cannot (and should not) be modified - I will need to return to this, but I'm sure there is a pretty good (read: hard-coded) reason why this item must remain in the player's inventory at all times.
  * ```~ ALLOW_SAVE_LOAD``` is a special case Ink variable read by the game to determine when it should be possible for the player to save their game. Again, this will need some more exploring, but I believe this variable is toggled off when there are special case moments like flashback sequences, mini-games, long animations, and other key moments where loading the game would not work properly - use your best judgement and make sure to test out your own custom story with this variable turned on and off!

Now that you have all of this information, let's return to what we've written in "MyFirstMod.ink":

```
INCLUDE Conductor-Core.ink

# title: My First Mod
# author: gdfauxtrot
# version: 1.0.0
# description: My first mod!
# playername: Sonic
# modstart: Scene_MyFirstMod


=== Scene_MyFirstMod ===
# inherit_environment: Library

>>>>ParseTags() # exit: allinstant

~ emptyInventory()

>>>>PlayMusic(diningcar1)

>>>>EstablishingShot(Title Shot!)

~ ALLOW_SAVE_LOAD = true

-> DONE
```

Once you've gotten this far, you should at least try to export and load into your custom story, even if there's not much to test. Navigate to "File -> Export to JSON..." in Inky, and export your Ink story with the same file name in the same location as your Ink file. Chaos Conductor cannot open .ink files on their own, but parses the JSON version instead! Now, there are a few outcomes while testing our custom story:

  * If you're unable to see the Customs main menu option in-game, then you must have installed the mod incorrectly, or the game may have updated and broke something in this mod.
  * If you do open the Customs menu and your custom story is not visible, then you have not placed your custom story in the "customs" folder, or you placed your "customs" folder in the wrong location.
  * If you're able to see and load your custom story, then congratulations on getting this far! Chaos Conductor is working, and your custom story was exported correctly. Make sure to play through it and ensure that your custom story is working as you intended it to.

This Ink file we created above is a perfectly playable custom story, but if you attempt to try to play it in-game, you'll simply fade in to the Library scene in-game, see the title card "Title Shot!" appear and disappear, and the game simply fades out and ends. This is a great place to start, but you're probably wondering how to add characters and dialogue to your custom story? Keep following this guide to the "Writing With Characters" section!