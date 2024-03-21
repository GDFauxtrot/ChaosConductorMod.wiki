# Ink Variables

This section contains a list of pre-defined Ink variables, as well as what they do. These variables are tied to common game functions on the C# game code side. Their definitions have also been painstakingly re-created in "Conductor-Core.ink" in a way that is compiler-accurate to the original game's story Ink (minus comments), for your reference!

Some of these variables are one-off and very specific - you may never need (or want) to touch them! So, the variables are broken up into sections below.

## Common Globals

Variable Name                    | Type   | Usage
---------------------------------|--------|--------
PLAYER_NAME                      | string | The player's name (don't set in Ink! Use #forcedname or let player set it themselves!)
ALLOW_SAVE_LOAD                  | bool   | Toggle true/false to enable or disable saving
Inventory                        | LIST   | The LIST of Inventory items in the game
INVENTORY_SELECTED_ITEM          | string | The Inventory item name last selected in the UI
IN_INTERROGATION
POETRY_CURTAINS_ACTIVE
knucklesAngry
ArcadeMachineIsBroken
TAILS_HAS_TICKET
NAPKIN_HOLDER_HAS_TICKET
LibraryDoorUnlocked
WardrobeOpen
FoundPassage
IsLoungeExitOpen
PrintedImage
IN_LOCKDOWN
CONDUCTOR_CAR_TRASHCAN_CLICKABLE
SafeDoorOpen
SafeEggStolen
ClosetDoorIsBlocked
LOCKDOWN_DINING_DOOR_OPEN
SCREEN_IN_LOCKDOWN_MODE