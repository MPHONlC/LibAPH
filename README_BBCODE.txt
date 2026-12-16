[SIZE="5"][COLOR="SeaGreen"]LibAPH[/COLOR][/SIZE]
[COLOR="Gray"][i]Helper library for my addons.[/i][/COLOR]

Everyday helper code my add-ons share, kept in one place so none of them has to carry its own copy. Any functions are subject to change.

[SIZE="3"][COLOR="DarkOrchid"]Dependencies:[/COLOR][/SIZE]

Optionals for additional features:
[LIST]
[*] [url="https://www.esoui.com/downloads/info7-LibAddonMenu-2.0.html"][COLOR="#FF69B4"]LibAddonMenu-2.0[/COLOR][/url] [COLOR="Gray"][i](Its panels show in the Add-On Settings entry on PC in gamepad mode, and its add-on list gets Search all settings and Recently changed at the top. LibAPH's own settings panel uses it on PC)[/i][/COLOR]
[*] [url="https://www.esoui.com/downloads/info584-LibHarvensAddonSettings.html"][COLOR="#FF69B4"]LibHarvensAddonSettings[/COLOR][/url] [COLOR="Gray"][i](So do its panels; on console its add-on list gets Search all settings and Recently changed at the top. LibAPH's own settings panel uses it on console)[/i][/COLOR]
[/LIST]

[SIZE="3"][COLOR="DarkOrchid"]Features[/COLOR][/SIZE]

[LIST]
[*] [b]Window & Theme[/b] - resizable status/scroll-list windows with a shared flat theme
[*] [b]Add-On Settings in Gamepad Mode[/b] - LibAddonMenu-2.0 and LibHarvensAddonSettings pages open from the main menu's Add-On Settings entry on PC in gamepad mode, the same way they do on console
[*] [b]Search All Settings & Recently Changed[/b] - two entries at the top of the add-on settings list, in keyboard and gamepad mode: one finds settings by name inside every add-on's page, the other lists the last ten settings you changed this week. Neither runs anything until you open it. Each add-on's settings page also reopens where you stopped scrolling, kept per server
[*] [b]Console Support[/b] - right-stick window drag/resize, console text-entry and picker dialogs
[*] [b]Context Menu & Search Bar[/b] - multi-level context menu, movable expanding search bar, key-hint icons
[*] [b]Module Manager[/b] - soft-disables individual add-on files and rebuilds the Client Info file list
[*] [b]Wizard Helper[/b] - schedules a first-run setup wizard, auto-unloads once completed
[*] [b]Messaging & Dialogs[/b] - chained/window-hiding dialogs, safe CSAs, a chat logger
[*] [b]Player State[/b] - crafting/interacting/menu busy checks, movement and teleport trackers
[*] [b]SavedVariables[/b] - disk-usage reporting, throttled priority saves, unused-SV cleanup
[*] [b]Library & Version Checks[/b] - checks an optional library's version and builds a shared warning message
[*] [b]Bug Reporting[/b] - a shared [color=#00FFFF]/xxxbugreport[/color] popup format used by every add-on
[*] [b]QR Codes[/b] - shows any text as a QR code in its own window, in parts when it's long; bug report boxes get a QR Code button
[*] [b]Activity Triggers[/b] - a shared table of "is the player doing X" checks
[*] [b]Scheduler[/b] - spreads work across frames within a time budget, loops and sorting across frames, staged add-on init, with an Adaptive switch and a per-frame slider in LibAPH's settings
[spoiler]
[b]Compared with LibAsync[/b]
Capped at 60 FPS:
[IMG]https://i.postimg.cc/x1cBW1dM/LIBAPH-SCHEDULER-SIMPLE-CAPPED.png[/IMG]

The same comparison with no FPS cap:
[IMG]https://i.postimg.cc/zfh6G2Km/LIBAPH-SCHEDULER-SIMPLE-UNCAPPED.png[/IMG]
[LIST]
[*] [b]Work per frame:[/b] LibAsync 3.1.6 fills each frame up to a frame-rate target [COLOR="Gray"][i](60, 30, 20 or 15 fps)[/i][/COLOR]. LibAPH adds up to 3 ms [COLOR="Gray"][i](2 ms on console)[/i][/COLOR], or up to 12 ms [COLOR="Gray"][i](10 ms on console)[/i][/COLOR] for a job started with [color=#00FFFF]adaptive = true[/color].
[*] [b]While work runs:[/b] LibAsync finishes sooner, but the frame rate drops while it works. LibAPH takes longer, but frames stay short and smooth.
[*] [b]Console add-on CPU limit:[/b] both stop 5 ms short of it.
[/LIST]
[/spoiler]
[spoiler]
[b]Multiple add-ons at once[/b]
Three add-ons with different workloads. Staggered starts: A at frame 1, B at frame 4, C at frame 7.
[IMG]https://i.postimg.cc/J4hFkzZK/LIBAPH-SCHEDULER-WORKLOAD-STAGGERED.png[/IMG]

The same staggered case with no FPS cap:
[IMG]https://i.postimg.cc/cLg5FkDZ/LIBAPH-SCHEDULER-WORKLOAD-STAGGERED-UNCAPPED.png[/IMG]
All three starting together at frames 1, 4 and 7.
[IMG]https://i.postimg.cc/Pxz7mLSR/LIBAPH-SCHEDULER-WORKLOAD-REPEATING.png[/IMG]

The same repeated case with no FPS cap:
[IMG]https://i.postimg.cc/Y2RV0WGw/LIBAPH-SCHEDULER-WORKLOAD-REPEATING-UNCAPPED.png[/IMG]
LibAPH keeps each named job inside the per-frame budget, so every frame stays short. LibAsync takes turns too, but fills each frame to its frame-rate target.

The same two cases as compact frame-time graphics:
[IMG]https://i.postimg.cc/Bt9bKVbd/LIBAPH-SCHEDULER-ESOUI-FRAME-TIME-STAGGERED.jpg[/IMG]
[IMG]https://i.postimg.cc/Zq7rdJSc/LIBAPH-SCHEDULER-ESOUI-FRAME-TIME-STAGGERED-UNCAPPED.jpg[/IMG]
[IMG]https://i.postimg.cc/hPkTL2Nv/LIBAPH-SCHEDULER-ESOUI-FRAME-TIME-REPEATING.jpg[/IMG]
[IMG]https://i.postimg.cc/nhf9jCQn/LIBAPH-SCHEDULER-ESOUI-FRAME-TIME-REPEATING-UNCAPPED.jpg[/IMG]
[/spoiler]
[spoiler]
[b]How the two schedulers work[/b]
Both schedulers step every pending job in the same frame. LibAPH rotates a cursor through its job list; LibAsync calls [color=#00FFFF]next(jobs, name)[/color]. That is why the frames above show [b]A[/b], then [b]A B[/b], then [b]B C[/b] when add-ons overlap.

LibAPH keeps frames short with a small per-frame budget - 3 ms on PC, 2 ms on console - and stops once that budget is spent:
[highlight=lua]local budget = LibAPH.GetSchedulerBudgetMs()
local start = NowMs()
while pass <= 2 and not spent_all do
    local job = jobs[cursor]
    if job and not job.paused then
        now = RunStep(job, now)
        cursor = cursor + 1
        if now - start >= budget then spent_all = true end
    end
end[/highlight]

With Adaptive on, the budget grows one ms per smooth frame up to 12 ms (10 on console) and halves after a hitch. The player's Background work per frame setting overrides it when Adaptive is off. Frames stay around 10 ms in the graphics - roughly 7 ms of game work plus a ~3 ms add-on slice - and [color=#00FFFF]~[/color] marks that the slice varies.

LibAsync fills each frame up to a frame-rate target instead. [color=#00FFFF]spendTime[/color] comes from the measured frame rate and the [color=#00FFFF]/async stall <fps>[/color] setting:
[highlight=lua]local frameTimeTarget = VSYNC_FRAME_TIME_MS  -- 0.01667 s at 60 fps
frameTimeTarget = min(1 / ASYNC_STALL_THRESHOLD, frameTimeTarget)
spendTime = spendTime * 0.8 + frameTimeTarget * 0.2
local spendTime = min(spendTime - nextFrameReduce, GetConsoleRemainingBudgetSeconds())
while (now - start) <= spendTime do
    name, job = next(jobs, name)
    if job then DoJob(job) end
end[/highlight]

So it uses more of each frame - the 21.5 ms working frames in the graphics - and the frame rate dips while work runs. After an overrun it raises [color=#00FFFF]nextFrameReduce[/color], which lowers the next frame's budget; it does not push the leftover work forward.

Normal coding has no scheduler: each add-on does all its work at once, so the frame lasts as long as the whole job (79 ms in the repeated example) and then returns to normal.

The compact graphics use three shades: violet = Lua work inside the frame budget, red = work that goes over the budget in that frame, blue = the reduced allowance on the following frame. Capped graphics use 16.6 ms (one 60 FPS frame) as a full box; uncapped ones use the console's 1000 ms add-on CPU limit as the ruler.

The FPS figures are [color=#00FFFF]1000 / frame time[/color]: a 10 ms frame is ~100 FPS, 21.5 ms is ~46 FPS, 37 ms is ~27 FPS, and 79 ms is ~13 FPS. A 60 Hz cap shows at most 60 FPS regardless of extra frames the PC renders. On console the game's per-frame add-on CPU limit is 1000 ms, used as the ruler in the uncapped graphics.
LibAPH is the better fit when your frame budget is already tight - older hardware, a 30-60 FPS display, or a capped frame rate. Its budget is a fixed millisecond slice (3 ms on PC, 2 ms on console; up to 12/10 ms with Adaptive), so add-on work uses only a few ms of a frame and your frame time stays close to what the game would do with no add-on work.

LibAsync is doing exactly what it is designed to do, but its figures are not fixed: it fills each frame up to a target derived from your measured FPS and the [color=#00FFFF]/async stall[/color] setting. How long its working frames last - and how far the frame rate dips while it works - depends on your hardware, graphics settings and any FPS cap. The millisecond and FPS numbers here come from one example setup; treat them as illustrations, not guarantees.

[spoiler]
[b]Remarks[/b]
[LIST]
[*] Using LibAsync increases the total time the work takes in exchange for a better frame rate. LibAPH takes the opposite trade: it keeps each frame short, so the same work finishes later but the frame rate stays steadier.
[*] Lua code can cause hiccups and micro-freezes, and that has nothing to do with network lag. It happens when a single chunk is too large to split, such as a heavy string operation or a burst of server requests. Spread that kind of work over frames.
[*] A long frame in the graphics is Lua time inside that frame, not lag. Red marks the part that runs past the frame budget; blue "Budget cut" is the following frame's smaller allowance after an overrun, not leftover work handed forward.
[*] Neither scheduler can split one indivisible call. If a single step itself takes 20 ms, it still takes 20 ms inside a 3 ms budget. Break large operations into smaller steps before scheduling them.
[*] The numbers in these graphics come from one example setup. Your hardware, graphics settings and any FPS cap change the result, so treat them as illustrations rather than measurements.
[*] If your frame budget is already tight - older hardware, a 30-60 FPS display or a capped frame rate - LibAPH's fixed millisecond slice is the safer fit. LibAsync's target follows measured FPS, so its frame lengths and FPS figures vary with the machine.
[/LIST]
[/spoiler]
[/spoiler]
[*] [b]Memory Cleanup[/b] - the Auto Lua Memory Cleaner cleanup methods for any add-on, shown in Auto Lua Memory Cleaner when it is installed, plus a console hook for the game's Low Add-On memory warning so any add-on can free memory before the game disables add-ons
[*] [b]Saved Records[/b] - packs long number lists for SavedVariables, rounds results and seals them so edits show
[*] [b]Build Hashes[/b] - /libaphhash shows the release build hash of every add-on that reports one, and the SHA-256 of each of its files
[*] [b]Bug Report[/b] - /libaphbugreport opens LibAPH's own bug report popup
[*] [b]Kept Key Bindings[/b] - keeps changed key bindings as defaults in an add-on's own save, so they stop counting toward the game's limit
[*] [b]Status Line[/b] - a one-line text overlay at the top right of the screen, and label text that is only set when it changes
[*] [b]Text Fitting[/b] - wraps text into lines that fit, shrinks one-line text until it fits, and keeps text above graph lines
[*] [b]Crash Copy[/b] - keeps unfinished work through a crash, disconnect or the game disabling add-ons, and says on the next load what cut it off
[*] [b]Memory Display[/b] - Lua and add-on pool memory at the top right, on PC and console
[*] [b]Game Settings[/b] - FPS cap, and Limit Background FPS / Idle Power Reduction held off while measuring
[*] [b]House Travel[/b] - house destinations, random picks, and jumps that report when they fail
[*] [b]Map Marks[/b] - a pulsing circle or shape on the map, with ready-made color and shape settings
[*] [b]Fast Travel[/b] - nearest wayshrine, ways into a zone, the game's own travel dialogs and map pins by icon
[*] [b]Flash[/b] - highlights a control or list row and blinks it, following the row while a list scrolls
[*] [b]Skill Jump[/b] - opens the Skills screen on a skill and blinks it, on keyboard and controller
[*] [b]Quest Givers[/b] - reads quest giver spots from LibQuestData at runtime when it's installed
[*] [b]Graphs[/b] - pooled drawing for graphs that redraw often, with axis-step and time-tick helpers
[/LIST]

[SIZE="3"][COLOR="DarkOrchid"]Installation[/COLOR][/SIZE]

Extract [b]LibAPH[/b] into your AddOns directory, then declare it as a dependency in your add-on manifest:

[code]## DependsOn: LibAPH>=<version>[/code]

It loads as a global table; no require or manual initialization needed:

[code]LibAPH.GetPlatformString()[/code]

[SIZE="3"][COLOR="DarkOrchid"]Usage[/COLOR][/SIZE]

LibAPH's functions hang off the single global [color=#00FFFF]LibAPH[/color] table, organized internally by folder [COLOR="Gray"][i](UI/, UTILS/, MODULES/, MENU/, HELPERS/, DATA/)[/i][/COLOR]. Call whatever you need directly:

[code]local status = LibAPH.CreateStatusWindow({ name = "MyAddonUI", title = "My Addon" })
LibAPH.RegisterAddonDependencies("MyAddon", { "LibAPH" }, { "LibAddonMenu-2.0" })
LibAPH.Schedule("MyAddon_Cleanup", function() --[[ heavy work, one chunk per frame ]] end)[/code]

Editor support: the folder (~/LibAPH/EditorSupport) is for authors using any coding editor (Notepad++, VS Code, IntelliJ, Neovim, Sublime Text, etc.): it gives autocomplete, hover help and parameter hints for LibAPH's functions while you write your own add-on.

[center]

[b][COLOR="Orange"]⚠️ CONSOLE TESTING NOTES ⚠️[/COLOR][/b]
This addon was developed and tested on [b][COLOR="#FF69B4"]PC / Steam Deck[/COLOR][/b] [COLOR="Gray"][i](using Force Console Flow for console testing)[/i][/COLOR].

[SIZE="5"][COLOR="Red"]LICENSE & USAGE[/COLOR][/SIZE]

Copyright © 2026 [COLOR="#FF69B4"]@APHONlC[/COLOR]. All rights reserved. See LICENSE.md

[COLOR="Gray"][i](For permissions or inquiries, contact [COLOR="#FF69B4"]@APHONlC[/COLOR] on ESOUI.)[/i][/COLOR]

[SIZE="5"][COLOR="Red"]Credits[/COLOR][/SIZE]
[b][COLOR="Orange"]I would like to thank the following:[/COLOR][/b]
[COLOR="Gray"][i](For providing resources and their awesome projects)[/i][/COLOR]
[url="https://wiki.esoui.com/Main_Page"][color=#fa9c1b]ESOUI Wiki[/color][/url]
[url="https://forums.elderscrollsonline.com/en/discussion/689370/libharvensaddonsettings-to-libvotan-change-guide"][color=#fa9c1b]ESO Forums[/color][/url]
[url="https://github.com/esoui/esoui"][color=#fa9c1b]@sirinsidiator[/color][/url]
[url="https://www.esoui.com/downloads/info4074-ESOluaAPIintellisenseforVisualStudioCode.html"][color=#fa9c1b]@Flat-Badger-1971[/color][/url]
[url="https://www.esoui.com/downloads/info7.html"][color=#fa9c1b]@sirinsidiator & @Seerah[/color][/url][COLOR="Gray"][i](LibAddonMenu-2.0)[/i][/COLOR]
[url="https://www.esoui.com/downloads/info584.html"][color=#fa9c1b]@Harven & @votan[/color][/url][COLOR="Gray"][i](LibHarvensAddonSettings)[/i][/COLOR]
[url="https://www.esoui.com/downloads/info1624.html"][color=#fa9c1b]@SinusPi, @merlight, @Rhyono, @Dolgubon[/color][/url][COLOR="Gray"][i](Zgoo High Isle)[/i][/COLOR]
[url="https://www.esoui.com/downloads/info2601.html"][color=#fa9c1b]@Baertram[/color][/url][COLOR="Gray"][i](Mer Torchbug - Fixed and Improved "Variable inspector/Scripts/Events/and more")[/i][/COLOR]
[url="https://www.esoui.com/downloads/info970-CirconiansTextureIt.html"][color=#fa9c1b]@Baertram, @IceHeart, @Masteroshi430[/color][/url][COLOR="Gray"][i](Circonians TextureIt)[/i][/COLOR]
[url="https://www.esoui.com/downloads/info2625-LibQuestData.html"][color=#fa9c1b]@Sharlikran[/color][/url][COLOR="Gray"][i](LibQuestData)[/i][/COLOR] [COLOR="Gray"][i](for its quest data)[/i][/COLOR]

[b][COLOR="Orange"]Testers & Suggestions:[/COLOR][/b]
[color="#FF69B4"]@phlupp89[/color]
[color="#FF69B4"]@Drakius192[/color]
[color="#FF69B4"]@AHB182[/color]
[color="#FF69B4"]@HeyIt'sAmber[/color]

[b][color=#9CD04C]Check out my other addons/projects:[/color][/b]

[url="https://www.esoui.com/downloads/fileinfo.php?id=4388#info"][color=#fa9c1b]Auto Lua Memory Cleaner[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4116#info"][color=#fa9c1b]Permanent Memento[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=3249#info"][color=#fa9c1b]Tamriel Trade Center, HarvestMap, ESO-Hub, ESOUI Auto-Updater[/color][/url] [COLOR="Gray"][i](Linux, macOS, SteamDeck, & Windows)[/i][/COLOR]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4965#info"][color=#fa9c1b]APH Search[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4964#info"][color=#fa9c1b]APH-On Manager[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4963#info"][color=#fa9c1b]APH Profiler[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4962#info"][color=#fa9c1b]APH FPS Graph[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4961#info"][color=#fa9c1b]APH CodeRunner[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4922#info"][color=#fa9c1b]Character Bound Item Hider[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4923#info"][color=#fa9c1b]One APH a Time[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4960#info"][color=#fa9c1b]ALC Benchmark[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4917#info"][color=#fa9c1b]LibAPH[/color][/url]

[b][color=#ff3300][SIZE="4"]BUG REPORTS[/SIZE][/color][/b]
If you encounter any issues, please submit a report [url="https://www.esoui.com/portal.php?id=360&a=listbugs"]here[/url]
For feature requests, please submit them [url="https://www.esoui.com/portal.php?id=360&a=listfeatures"]here[/url]
[/center]
