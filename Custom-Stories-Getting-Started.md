### NOTE

This wiki is **HEAVILY** under development! I am going through and adding as much information as possible, but writing documentation takes time! Some things might not make sense, as it is missing references to other things, or names of things might go unexplained entirely.

Custom story development is very simple to get into! I will show you what you will need in order to get started, as well as provide a plethora of resources for development.

# Software

Firstly, you will need the text editor *Inky*, designed specifically for making [Ink](https://www.inklestudios.com/ink/) stories (which powers a lot of TMoStH under the hood). For the current build of the game and the mod, **Inky v0.13.0** is what you'll need to produce the right versions of Ink files for TMoStH and Chaos Conductor, as there are more current (but unsupported for our case) versions of Ink that contain a few more features.

[Download Inky v0.13.0 from their GitHub releases page!](https://github.com/inkle/inky/releases/tag/0.13.0)

You may also want to brush up on a bit of Ink terminology - [a handy guide can be found here](https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md), but there are plenty of other resources to dive into with a bit of Googling.

If you wish to simply remix existing assets to tell your own story, then you're all set from here! However, if you want to create your own characters, add in your own music, or otherwise make anything custom besides just text, then you might want to grab a few more things:

* An image editing program that supports exporting transparent PNG's: Any will do! Options include Krita, GIMP, CSP, Sketchbook, Photoshop, Paint.net, or a plethora of other software.
* An audio editing program that can export to WAV, MP3, AIFF or OGG: If you want to add in your own sound effects or music pulled from the internet, you can simply drop them into your custom stories folder and give the file a short and simple name. However, making custom SFX/music will require any kind of audio editing software.

A great video by DaFluffyPotato titled "[Free Gamedev Tools I Use](https://www.youtube.com/watch?v=ung_U17kxDI)" goes over a lot of what you might use if you're just getting started with game development. However, feel free to explore your options, learn the tools, and just keep making things in general!

Once you have Inky and any other software you'd like to use ready to go, you can begin by reading further in the "[Writing A Custom Story](#Writing-A-Custom-Story)" section, and/or looking at the custom story included with Chaos Conductor for examples of how to use Ink and Chaos Conductor.


# Writing A Custom Story

All of the work done for your custom story will be done in Inky. Make sure you're using the version of Inky provided in the "[Software](#Software)" section!

I will be using this section to guide you through creating a Chaos Conductor custom story from scratch. If this is your first time making a custom story, you'll probably want to follow along!


## Starting Off Your Story

Start by creating a folder for your custom story. It's best to do so by navigating to the "customs" folder you copied from this mod's release contents, and creating a new folder with a unique name. Spaces and cases are okay, but take note that once you decide to share your custom story, this name must remain locked in place if you wish for save files to work properly! (It's best to use different folders for updated versions of custom stories to avoid crashes -- I haven't tested this stuff out yet very much!)

For example: I created a custom story folder named "MyFirstMod" and placed it in the customs folder on my drive. The file path looks something like this:

```
C:\Users\Sonic\AppData\LocalLow\Sonic Social\The Murder of Sonic The Hedgehog\customs\MyFirstMod
```

Now, from here, create a new **empty** Ink file using Inky. Take the file titled "Conductor-Core.ink" from your Chaos Conductor download, and place it in your custom stories folder. Then, write the following line at the top of your Ink file:

```
INCLUDE Conductor-Core.ink
```

This will ensure that your custom Ink story will be formatted exactly the way the game expects it to. You won't have to do anything with this other Ink file! (In fact, refrain from making any changes to it! You'll never need to.)

After this, you'll want to include a few special comments called "tags" underneath the ```INCLUDE``` line from before! These tags will be used by Chaos Conductor to populate information about your story in the Custom stories menu, as well as affect a few other things about your story (refer to the section INK TAGS for a full list of supported tags). An example listing of tags might look something like this:

```
# title: My First Mod
# author: gdfauxtrot
# version: 1.0.0
# description: My first mod!
# playername: Sonic
# modstart: Scene_MyFirstMod
```

You won't have to fully complete these tags - the only required one will be the ```modstart``` which should match the name of the knot you're beginning your custom story with. If you're unfamiliar with the concept of "Knots" in Ink, refer to the guide listed in the GETTING STARTED section, but in short, you can think of these like "chapters" or "rooms" in your story.

Go ahead and save your .ink file in your folder - the name can be anything, but it's best practice to keep it simple. My advice is to simply make it the same as the folder name you created -- in this case, I'd call it ```MyFirstMod.ink```.


## Your First Story Knot

Let's start by creating a knot for the ```modstart``` we wrote before. The name of the entry for ```modstart``` should match exactly the name of your knot, like so:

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

Information about the Ink evaluation lines can be found here (TODO FILL THIS OUT), but the reasoning for these lines being here are simple:

  * ```~ emptyInventory()``` will clear out all of the items in the player's inventory, except for one - an item simply named "menu". This function, while included in Conductor-Core.ink, cannot (and should not) be modified - I will need to return to this, but I'm sure there is a pretty good (read: hard-coded) reason why this item must remain in the player's inventory at all times.
  * ```~ ALLOW_SAVE_LOAD``` is a special case Ink variable read by the game to determine when it should be possible for the player to save their game. Again, this will need some more exploring, but I believe this variable is toggled off when there are special case moments like flashback sequences, mini-games, long animations, and other key moments where loading the game would not work properly - use your best judgement and make sure to test out your own custom story with this variable turned on and off!

Now that you have all of this information, let's return to what I've written in my own custom story so far! My custom story "MyFirstMod.ink" looks something like this:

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

This .ink file we created above is a perfectly playable custom story, but if you attempt to try to play it in-game, you'll simply fade in to the Library scene in-game, see the title card "Title Shot!" appear and disappear, and the game simply fades out and ends. This is a great place to start, but you're probably wondering how to add characters and dialogue to your custom story? Follow along to the "[Writing With Characters](#Writing-With-Characters)" section below!


## Writing With Characters

**NOTE:** If you're looking to insert your own characters, you'll want to refer to "[Adding Custom Characters](#Adding-Custom-Characters)" as a prerequisite for this section - I promise it's not long!

Let's continue using the ```MyFirstMod``` example I started from earlier.

Writing in characters is a fairly straightforward process. Let's use Tails, Amy and the player (named Barry in the game) to create a simple conversation in which Tails and Amy break the fourth wall to remark about being in a custom story:

```
Tails:: This is a test scene! #stage:left #face:right #expression:supportive #animatein
Amy:: The possibilities are endless! #stage:right #face:left #expression:happy #animatein
Tails:: What are you thinking, {PLAYER_NAME}? #expression:explaining
Barry:: <style=Thought>I can express my thoughts like this...</style>
Barry:: <style=Thought>...and show key items</style> <style=CarName>like this!</style>
```

Let's break down this snippet:

  * The character names start off each line. This lets the game know who is talking, and the corresponding assets for that character are loaded, as well as the dialogue UI for each character getting populated with the character's name here.
  * There appear to be some tags at the end of each line. Refer to the documentation for these tags (TODO LINK HERE), but the ones we're using are ```stage```, ```face```, ```expression``` and ```animatein```.
    * Breaking down the first line as an example: Tails says "This is a test scene!" while being placed on the left-hand side of the in-game stage, facing right (towards Amy of course), with his portrait expression being "supportive" (each character has their own list of these!), and while doing all of this, he's sliding and fading in to position using the "animatein" tag. Phew!
  * The player (referred to as Barry) is addressed to by Tails in the third line using a special Ink variable titled ```PLAYER_NAME```. This name can be forced by the custom story creator using the "playername" tag, or by the player when they begin the custom story.
  * The player styles their inner monologue text using some markup in the form of "<style=...>". This is being handled by TextMeshPro inside of Unity, and there are a list of preset styles to choose from (TODO LIST HERE).

All in all, these 5 lines convey much more than simple character dialogue, but Ink allows you to do so much in an easily-readable format, and the game contains some extra tooling to allow for even further customization!


## Writing Story Branches

Let's continue our example from before by prompting the player to choose their response to Tails:

```
Barry:: I'm thinking about...

    *   [thos beans]
        Barry:: them mofuckin beans, yo.
    *   [How cool this is!]
        Barry:: ...how cool these modding tools are!
        
- Tails:: Haha that's great! (what a weirdo!)
>>>>FadeToBlack(3)
```

They're pretty silly responses, but this example demonstrates how the player can be prompted to respond in conversations! This is called "[branching](https://github.com/inkle/ink/blob/master/Documentation/WritingWithInk.md#5-branching-the-flow)" in Ink, and alongside Knots and Diverts, make up the majority of what you'll be writing in your custom story. Once again, breaking this snippet down:

  * The player's responses are listed in the form of indented bullet points, with brackets around the option text. This is the text that shows up on the option.
  * Each decision leads into a single line of text from the player. This is by no means the only way of handling branching, but is one of the simplest. Common ways of utilizing branches is by either bunching all of the dialogue into that response (ie. a short branching path), utilizing a divert (->) to send the player to another knot, or using a variable to mark that the player chose a certain option with the intent of checking that variable later.
  * It appears that each response in this example doesn't actually go anywhere, but instead lead to the same puzzled response from Tails at the end. The line starting with a dash (-) is called a "gather", and is one option of finishing a branch. (It is also the easiest to make but also the least consequential - try to give your branches some reason for being there!)
  * The last line ```FadeToBlack``` is a C# function that fades the screen to black, with a 3-second timer as the duration.


## Conclusion

Now that we've exhaustively covered all of this information, we're left with an Ink file that should look something like this:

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

Tails:: This is a test scene! #stage:left #face:right #expression:supportive #animatein
Amy:: The possibilities are endless! #stage:right #face:left #expression:happy #animatein
Tails:: What are you thinking, {PLAYER_NAME}? #expression:explaining
Barry:: <style=Thought>I can express my thoughts like this...</style>
Barry:: <style=Thought>...and show key items</style> <style=CarName>like this!</style>
Barry:: I'm thinking about...

    *   [thos beans]
        Barry:: them mofuckin beans, yo.
    *   [How cool this is!]
        Barry:: ...how cool these modding tools are!
        
- Tails:: Haha that's great! (what a weirdo!)
>>>>FadeToBlack(3)
-> DONE
```

Feel free to copy-paste this snippet to use as a jumping off point for your own custom story! Now that we've covered all of this, you're ready to write your own characters, pose them in-game and apply expressions, and create branching narratives using Ink's many features. 

Remember: Don't forget to save often, and export your Ink to JSON before testing!

# Adding Custom Characters

Once you've created your custom character portraits and they're properly sized, you'll be able to reference them in your Ink story just like the built-in characters, no extra steps added!

Double-check and make sure in your custom story folder, you've created the character folder according to the steps provided in CHARACTERS, and each portrait is correctly named. From there, simply address your character in Ink like any other:

```
(TODO CREATE CUSTOM CHARACTER DIALOGUE)
```

## CUSTOM BACKGROUNDS

You'll want to refer to ADDING ART ASSETS subsection on BACKGROUNDS as a prerequisite for this section - I promise it's not long!

## ADDING AUDIO ASSETS