# TTS Access

TTS Access is a mod that makes Tabletop Simulator playable with a screen reader and the keyboard alone. It speaks
through JAWS or NVDA. It is ready for Legendary Encounters (Alien) and Red Dragon Inn.

## Download

Download the newest version straight away: https://github.com/ArizonaDad/tts-access-download/releases/latest/download/TTS-Access.zip

That link always gives the newest version. Older versions are on the Releases page of this repository.

## What you need

- Windows 10 or 11, 64-bit.
- Tabletop Simulator, bought and installed through Steam, with its update of December 2026 (version 20).
- JAWS or NVDA running.

The zip holds everything else: BepInEx 5 (the mod loader the mod runs in), the mod, and the screen reader libraries.

## Install

1. Close Tabletop Simulator if it is open.
2. Extract the zip. In File Explorer, select the zip file, press the Applications key (or Shift F10), choose Extract
   All, then press Enter to extract.
3. In the extracted folder, select **Install TTS Access** and press Enter.
4. A window reads out each step. It finds Tabletop Simulator in your Steam libraries (if it can't, type the game's
   folder and press Enter). Press Enter to install.
5. If Windows asks for permission, press Alt Y.
6. Press any key to close the window when it says TTS Access is installed.

Start Tabletop Simulator from Steam as usual. The mod speaks once the game has loaded, which can take a minute the
first time. F1 anywhere in the game says where you are and the keys there.

To update, extract the new zip and run Install TTS Access again. To remove the mod, run **Uninstall TTS Access**: it
removes the mod, and BepInEx too if you type Y.

## Playing Legendary Encounters together

1. Subscribe to the Legendary Encounters table: in the game's main menu, the last item is the TTS Access menu. Its
   games list subscribes to Legendary Encounters for you. Or subscribe on its Workshop page:
   https://steamcommunity.com/sharedfiles/filedetails/?id=2035047404
2. One player hosts: Create, Multiplayer, then search the Games list for Legendary Encounters and load it. Control
   Shift F lists your Steam friends; Enter invites one.
3. The other player presses Control Shift J, which lists friends whose games can be joined, and presses Enter on one.
   Or they find the room with Join.
4. Control Shift S lists the seats; Enter takes one. Taking a seat starts the guided setup, a step at a time.
   Control Shift B is the game's menu.

The mod starts in **Streamlined mode**: Enter on a card in your hand offers Play card first, your turn's Hive phase runs by itself
when your turn starts, Control Shift E runs Cleanup and draws your 6 cards before passing the turn, and the fight and
recruit lists show every cost with the Attack or Recruit you have left. Simulator mode, in the TTS Access menu, leaves
every step to you, as at a real table. The mod never moves another player's pieces.

## Licences

TTS Access is shared by its author for you to play. The zip's Licences folder lists every library it bundles, with its
licence and where its source is: BepInEx and its parts, Tolk, the NVDA controller client and the .NET runtime.
