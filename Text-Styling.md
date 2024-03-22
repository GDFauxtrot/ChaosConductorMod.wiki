The game uses TextMeshPro for Unity to render text to the screen. As such, it supports a variety of styling options. In particular, we have access to a pre-determined list of styles to make our text look different!

In order to access these stylings, we wrap the text we wish to style with a special tag, like so:

```
This is a line of text. <style=CarName>This text is red!</style> <style=Robot>THIS TEXT IS ROBOTIC. *bzzt*</style>
```

If we were to write this line in-game, there would be three stylings of text: one as normal conversation text, one in bright red and bold (used for car names, as the name implies), and one in a unique monospace font for a "robot" effect.

If no style is specified, the default dialogue style "Normal" is used.

A full list of these styles are as follows:

Style Name                     | Preview
-------------------------------|--------
H1                             |
H2                             |
H3                             |
C1                             |
C2                             |
C3                             |
Quote                          |
Link                           |
Title                          |
Normal                         |
Important                      |
InventoryItem                  |
CarName                        |
Robot                          |
AsteriskAction                 |
Italics                        |
Whisper                        |
Thought                        |
HurtSonic                      |
Flashback                      |
LegalText                      |
CreditsPositionName            |
CreditsPositionNameNoUnderline |