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

All of the work done for your custom story will be done in Inky. Make sure you're using the version of Inky provided in the GETTING STARTED section!

Firstly, create a new, empty Ink file using Inky. Take the included .ink file (TODO NAME) and place it in the same folder as the new Ink file you created, and write the following line at the top:

```
#include (TODO NAME).ink
```

This will ensure that your custom Ink story will be formatted exactly the way the game expects it to. You won't have to do anything with this other Ink file! (In fact, refrain from making any changes to it! You'll never need to.)

After this, you'll want to include a few special comments called "sections" underneath the ```#include``` from before! These sections will appear in the Custom stories menu, as well as affect a few other things about your story (refer to the section INK SECTIONS for a full list of supported sections). An example listing of sections might look something like this:

```
//name: My Date With Amy Rose
//author: Meeeeee
//version: v1.0
//customname: Karry
//description: You go out on a surprise date with Amy Rose on a high-tech train! Though not everything goes according to plan... make sure Dr. Eggman doesn't mess up your date!
//entrypoint: Custom_MyStartingKnot
```

You won't have to fully complete these sections - the only required one will be the "entrypoint" which should match the name of the Knot you're beginning your custom story with. If you're unfamiliar with the concept of Knots in Ink, refer to the guide listed in the GETTING STARTED section, but in short, you can think of these like "chapters" or "rooms" in your story.

Let's start by creating a Knot for the ```entrypoint`` we wrote before:

```
(TODO EMPTY KNOT)
```

(TODO Create a back-and-forth of Tails and Amy in the train talking to each other - basically explain the entire demo story, how to make branching paths, variables)

## Writing Custom Characters

You'll want to refer to ADDING ART ASSETS subsection on CHARACTERS as a prerequisite for this section - I promise it's not long!

Once you've created your custom character portraits and they're properly sized, you'll be able to reference them in your Ink story just like the built-in characters, no extra steps added!

Double-check and make sure in your custom story folder, you've created the character folder according to the steps provided in CHARACTERS, and each portrait is correctly named. From there, simply address your character in Ink like any other:

```
(TODO CREATE CUSTOM CHARACTER DIALOGUE)
```

The above example would be referring to a character named Blonic

## CUSTOM BACKGROUNDS

You'll want to refer to ADDING ART ASSETS subsection on BACKGROUNDS as a prerequisite for this section - I promise it's not long!

## ADDING ART ASSETS

## ADDING AUDIO ASSETS