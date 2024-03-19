### NOTE

This wiki is **HEAVILY** under development! I am going through and adding as much information as possible, but writing documentation takes time! Some things might not make sense, as it is missing references to other things, or names of things might go unexplained entirely.

Custom story development is very simple to get into! I will show you what you will need in order to get started, as well as provide a plethora of resources for development.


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