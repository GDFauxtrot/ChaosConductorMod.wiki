# Ink Functions

This is a comprehensive list of Ink functions that are implemented in the game. All Ink functions are called with a squiggly line '~', followed by the name of the function, and parentheses afterwards with parameters passed in if necessary:

```
~ getItem(Inventory.amyshammer)
```

All functions listed here are implemented in the in-game story Ink, but I manually recreated them **exactly** as implemented when compiled (minus any comments), so you can see how they work -- this implementation was done in "Conductor-Core.ink"! Note any modifications made here will **not** show up in-game, it is simply for your reference!

Function Name               | Parameters            | Notes
----------------------------|-----------------------|-------------------------
getItem                     |                       |
removeItem                  |                       |
emptyInventory              |                       |
startConductorFlashback     |                       |
endConductorFlashback       |                       |

# C# Functions

This is a comprehensive list of C#-implemented functions callable from Ink. All functions listed here are called by name with four greater-than symbols before it, and parentheses afterwards with parameters passed in if necessary:

```
>>>>EstablishingShot("Hello World!")
```

Function Name               | Parameters            | Notes
----------------------------|-----------------------|-------------------------
TestLog                     |                       |
ParseTags                   |                       |
PrepareTooManyChoices       |                       |
UnloadTooManyChoices        |                       |
FadeToTempBG                |                       |
FadeToBlack                 |                       |
FadeFromBlack               |                       |
FadeToWhite                 |                       |
FadeFromWhite               |                       |
SepiaFilter                 |                       |
EndConversation             |                       |
Hold                        |                       |
StageShowImage              |                       |
StageHideImage              |                       |
FadeOutHUD                  |                       |
FadeOutDialogAndHUD         |                       |
FadeInDialogAndHUD          |                       |
FadeInHUD                   |                       |
InventoryChoice             |                       |
InventoryTutorial           |                       |
StartMinigame               |                       |
UnloadFinalPushMinigame     |                       |
InitFinalPushMinigame       |                       |
StartFinalPushMinigame      |                       |
SetTrainChaseStartEnd       |                       |
KickflipTrain               |                       |
EstablishingShot            |                       |
ChangeEnvironment           |                       |
MoveToScreen                |                       |
PlayStorySFX                |                       |
PlaySFX                     |                       |
PlayMusic                   |                       |
StopMusic                   |                       |
ScreenShake                 |                       |
ShowArcadeScreenChoices     |                       |
HideArcadeScreenChoices     |                       |
ShowWhoDunnitScreenChoices  |                       |
HideWhoDunnitScreenChoices  |                       |
ShowLibraryMapScreenChoices |                       |
HideLibraryMapScreenChoices |                       |
ShowNameInputScreen         |                       |
HideNameInputScreen         |                       |