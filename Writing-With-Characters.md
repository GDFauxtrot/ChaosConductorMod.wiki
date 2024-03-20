**NOTE:** If you're looking to insert *your own* custom characters, you'll want to refer to "[Adding Custom Characters](https://github.com/GDFauxtrot/ChaosConductorMod/wiki/Adding-Custom-Characters/)" as a prerequisite for this section - I promise it's not very long!

Let's continue using the ```MyFirstMod``` example we started from earlier.

Writing characters into your custom story is a fairly straightforward process. Let's use Tails, Amy, and the player (code-named Barry in the game) to create a simple conversation in which Tails and Amy break the fourth wall to remark about being in a custom story:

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