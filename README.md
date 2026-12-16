# ASA-GenesisMissionAutoComplete

Starting a Genesis mission records it as completed for that player, with no loot and without ending the run - they can still play it, fail it, or walk away. The ascension boss fights on both Genesis maps are excluded. Silent apart from one message when the mission ends. ASA port of the ASE plugin.

For ARK: Survival Ascended (AsaApi). Private backup of the confirmed-working build.

- [`release`](release): the DLL and configs as running on the servers (webhooks, passwords and tokens blanked).

## How it works
- Watches each player's active Genesis mission (checked every `CheckIntervalSeconds`).
- Once a mission has been held for `CancelGraceSeconds` (default 120 s), it is recorded as completed for that player, with no loot. They can still play it, fail it or leave.
- Ending it sooner (fail, cancel, time out, walk away) grants nothing (`RevokeOnCancel`).
- Silent while the mission runs; one chat line (`EndMessage`) when it ends, so players know rewards still need a real finish.
- The ascension boss fights are never auto-completed (`ExcludedFragments`: VR battle, teleport-to-VR, final battle).
- ASA port of the ASE plugin.
## Install
Copy the files in [`release`](release) into `ShooterGame/Binaries/Win64/ArkApi/Plugins/GenesisMissionAutoComplete/` and run `plugins.load GenesisMissionAutoComplete` (or restart the server).

## Source code

The source code is kept private. This repo holds the release only.
