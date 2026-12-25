# NFL 2K5 Access

Play the original USA Xbox edition of ESPN NFL 2K5 on Windows with screen reader support, spoken play calling, controller help, and optional audio cues for running and defending passes. This is an independent accessibility project from Paws Together Gaming.

## Download

- [Full Windows installer](https://github.com/PawsTogetherGaming/NFL-2K5-Access/releases/latest/download/NFL.2K5.Access.Setup.exe) for a new installation.
- [Small updater](https://github.com/PawsTogetherGaming/NFL-2K5-Access/releases/latest/download/NFL.2K5.Access.Update.exe) for an existing compatible installation, including Preview 6.

**Choose one file.** The automatically generated GitHub archives contain this page only. You can download and install without a GitHub account.

## What you need

- A 64-bit Windows PC with Direct3D 12, .NET Framework 4.8, and at least 9 GB free on a local drive.
- Your own supported USA Xbox game. Use an Xbox XISO file ending in `.iso` or select `default.xbe` with all 16 files in `vc_53450030` beside it. Other editions and compressed archives are unsupported.
- An Xbox-compatible controller and a screen reader such as NVDA or JAWS. Stereo headphones help with directional cues.

The installer includes the runtime, local build tools, accessibility reader, Prism, and guides. The game and screen reader are supplied separately. No emulator or separate developer tools are needed.

## First installation

1. Run **NFL.2K5.Access.Setup.exe**. The Windows builds are unsigned. Keep your security settings in place.
2. Press Alt+B to select your game file. Use Alt+N to change the destination if needed. Choose a new folder.
3. Press Alt+I to start. Press Alt+S for status. Setup checks and builds the game locally, which can take several minutes.
4. When asked, choose Yes to open the accessibility guide. Both guides are also available under **Guides** in HTML and plain text.
5. Start your screen reader, connect the controller, and open **Play NFL 2K5.exe**. This launcher starts speech with the game.

## Load the included NFL 2026 roster

Version 0.1.0.10 includes the [NFL 2K5 modding community’s Week 1 roster](https://github.com/lostsoul63b/NFL-Ratings) for the 2026 season, released September 23, 2026. Both the full installer and the small updater include it. You can still play with the original 2004 roster.

1. Save any pending edits. From the main menu, choose **Options**, **Load / Save**, then **Load**.
2. If asked to continue, press D-pad Down for **Yes** and press A.
3. Use D-pad Up or Down to find **NFL 2026, 41 blocks, Roster**. Press A to load it and A to confirm.
4. Back out with B. Choose **Quick Game** or start a new franchise.

Existing franchises keep their rosters. To switch back to a saved roster, repeat the steps and choose its name. Setup skips the included roster if the name or save slot is already in use, preserving your edits.


## First controls

- F1 repeats speech. F5 reads the screen. F12 gives help for your current screen.
- Hold View for half a second, release when you hear “Accessibility,” then press X to repeat, A to read the screen, or Y for help. Tap View to return to game controls.
- Open Options, then Controller Setup. Press F12 for the situation guide. Left and Right on the D-pad change situations. Up and Down read one action. Press View or F12 to exit.
- Shift+F8 toggles running lane tones. Shift+F7 toggles the defensive pass guide. Both start off each session.
- The reader follows controller one’s playbook during games. If you stream screen reader audio, listeners can hear your choices.

## Updating

**Already on 0.1.0.8 or later?** Open **Play NFL 2K5.exe** as usual. It checks GitHub for up to three seconds before play. If a newer public release is available, read the notes with the arrow keys. Press Alt+U to download and verify the update, then confirm installation. Press Escape or Alt+P to play without updating. Hold Shift when opening the launcher to skip the check. If you're offline, play continues.

**On 0.1.0.7 or Preview 6?** Close the game and use the [small updater](https://github.com/PawsTogetherGaming/NFL-2K5-Access/releases/latest/download/NFL.2K5.Access.Update.exe) once. The old checker can fail to connect on some PCs. Choose the folder containing **Play NFL 2K5.exe**, press Alt+I and confirm. Compatible updates keep your game files, VIPs, saves and settings.

Open **Check for updates.exe** for a manual check. Press Alt+R in setup to read the changes, or open **Release notes.txt** in the game folder after installation. You can also read the [latest release notes](https://github.com/PawsTogetherGaming/NFL-2K5-Access/releases/latest).

## Reporting a problem

Use [Issues](https://github.com/PawsTogetherGaming/NFL-2K5-Access/issues) and include your installed version, the game mode, what you pressed, and what you heard. Reports are public. Leave out personal details, game files, saves, and full logs.
