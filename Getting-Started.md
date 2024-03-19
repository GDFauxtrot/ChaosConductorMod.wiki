### NOTE

This wiki is **HEAVILY** under development! I am going through and adding as much information as possible, but writing documentation takes time! Some things might not make sense, as it is missing references to other things, or names of things might go unexplained entirely.

Custom story development is very simple to get into! I will show you what you will need in order to get started, as well as provide a plethora of resources for development.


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