# LibAPH

*Helper library for my addons.*

Everyday helper code my add-ons share, kept in one place so none of them has to carry its own copy. Any functions are subject to change.

## Dependencies

Optionals for additional features:

- **LibAddonMenu-2.0** *(its panels show in the Add-On Settings entry on PC in gamepad mode, and its add-on list gets Search all settings and Recently changed at the top. LibAPH's own settings panel uses it on PC)*
- **LibHarvensAddonSettings** *(so do its panels; on console its add-on list gets Search all settings and Recently changed at the top. LibAPH's own settings panel uses it on console)*

## Features

- Window & Theme: resizable status/scroll-list windows with a shared flat theme
- Add-On Settings in Gamepad Mode: LibAddonMenu-2.0 and LibHarvensAddonSettings pages open from the main menu's Add-On Settings entry on PC in gamepad mode, the same way they do on console
- Search All Settings & Recently Changed: two entries at the top of the add-on settings list: one finds settings by name inside every add-on's page, the other lists the last ten settings you changed this week. Neither runs anything until you open it. Each add-on's settings page also reopens where you stopped scrolling, kept per server
- Console Support: right-stick window drag/resize, console text-entry and picker dialogs
- Context Menu & Search Bar: multi-level context menu, movable expanding search bar, key-hint icons
- Module Manager: soft-disables individual add-on files and rebuilds the Client Info file list
- Wizard Helper: schedules a first-run setup wizard, auto-unloads once completed
- Messaging & Dialogs: chained/window-hiding dialogs, safe CSAs, a chat logger
- Player State: crafting/interacting/menu busy checks, movement and teleport trackers
- SavedVariables: disk-usage reporting, throttled priority saves, unused-SV cleanup
- Library & Version Checks: checks an optional library's version and builds a shared warning message
- Bug Reporting: a shared /xxxbugreport popup format used by every add-on
- QR Codes: shows any text as a QR code in its own window, in parts when it's long; bug report boxes get a QR Code button
- Activity Triggers: a shared table of "is the player doing X" checks
- Scheduler: spreads work across frames within a time budget, loops and sorting across frames, staged add-on init, with an Adaptive switch and a per-frame slider in LibAPH's settings
- Memory Cleanup: the Auto Lua Memory Cleaner cleanup methods for any add-on, shown in Auto Lua Memory Cleaner when it is installed, plus a console hook for the game's Low Add-On memory warning so any add-on can free memory before the game disables add-ons
- Saved Records: packs long number lists for SavedVariables, rounds results and seals them so edits show
- Build Hashes: /libaphhash shows the release build hash of every add-on that reports one, and the SHA-256 of each of its files
- Bug Report: /libaphbugreport opens LibAPH's own bug report popup
- Kept Key Bindings: keeps changed key bindings as defaults in an add-on's own save, so they stop counting toward the game's limit
- Status Line: a one-line text overlay at the top right of the screen, and label text that is only set when it changes
- Text Fitting: wraps text into lines that fit, shrinks one-line text until it fits, and keeps text above graph lines
- Crash Copy: keeps unfinished work through a crash, disconnect or the game disabling add-ons, and says on the next load what cut it off
- Memory Display: Lua and add-on pool memory at the top right, on PC and console
- Game Settings: FPS cap, and Limit Background FPS / Idle Power Reduction held off while measuring
- House Travel: house destinations, random picks, and jumps that report when they fail
- Map Marks: a pulsing circle or shape on the map, with ready-made color and shape settings
- Fast Travel: nearest wayshrine, ways into a zone, the game's own travel dialogs and map pins by icon
- Flash: highlights a control or list row and blinks it, following the row while a list scrolls
- Skill Jump: opens the Skills screen on a skill and blinks it, on keyboard and controller
- Quest Givers: reads quest giver spots from LibQuestData at runtime when it's installed
- Graphs: pooled drawing for graphs that redraw often, with axis-step and time-tick helpers

## Remarks

- Using LibAsync increases the total time the work takes in exchange for a better frame rate. LibAPH takes the opposite trade: it keeps each frame short, so the same work finishes later but the frame rate stays steadier.
- Lua code can cause hiccups and micro-freezes, and that has nothing to do with network lag. It happens when a single chunk is too large to split, such as a heavy string operation or a burst of server requests. Spread that kind of work over frames.
- A long frame in the graphics is Lua time inside that frame, not lag. Red marks the part that runs past the frame budget; blue "Budget cut" is the following frame's smaller allowance after an overrun, not leftover work handed forward.
- Neither scheduler can split one indivisible call. If a single step itself takes 20 ms, it still takes 20 ms inside a 3 ms budget. Break large operations into smaller steps before scheduling them.
- The numbers in these graphics come from one example setup. Your hardware, graphics settings and any FPS cap change the result, so treat them as illustrations rather than measurements.
- If your frame budget is already tight - older hardware, a 30-60 FPS display or a capped frame rate - LibAPH's fixed millisecond slice is the safer fit. LibAsync's target follows measured FPS, so its frame lengths and FPS figures vary with the machine.

**Console Testing Notes:** This addon was developed and tested on **PC / Steam Deck** (using Force Console Flow for console testing).

## License

Copyright © 2026 @APHONlC. All rights reserved. See LICENSE.md

This add-on is not created by, affiliated with, or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.

For permissions or inquiries, contact @APHONlC on ESOUI.

## Credits

I would like to thank the following, for providing resources and their awesome projects:

- ESOUI Wiki
- ESO Forums
- @sirinsidiator
- @Flat-Badger-1971
- @sirinsidiator & @Seerah (LibAddonMenu-2.0)
- @Harven & @votan (LibHarvensAddonSettings)
- @SinusPi, @merlight, @Rhyono, @Dolgubon (Zgoo High Isle)
- @Baertram (Mer Torchbug - Fixed and Improved "Variable inspector/Scripts/Events/and more")
- @Baertram, @IceHeart, @Masteroshi430 (Circonians TextureIt)
- @Sharlikran (LibQuestData) (for its quest data)

Testers & Suggestions:
- @phlupp89
- @Drakius192
- @AHB182
- @HeyIt'sAmber

Check out my other addons/projects:
- Auto Lua Memory Cleaner
- Permanent Memento
- Tamriel Trade Center, HarvestMap, ESO-Hub, ESOUI Auto-Updater (Linux, macOS, SteamDeck, & Windows)
- APH Search
- APH-On Manager
- APH Profiler
- APH FPS Graph
- APH CodeRunner
- Character Bound Item Hider
- One APH a Time
- ALC Benchmark
- LibAPH

## Bug Reports

If you encounter any issues, please submit a report on ESOUI

For feature requests, please submit them on ESOUI
