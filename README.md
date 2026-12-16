<div align="center">

# LibAPH

*Helper library for my addons.*

![Version](https://img.shields.io/badge/version-2026.12.09.01.04-9CD04C?style=flat-square)
![ESO API](https://img.shields.io/badge/ESO%20API-101051%20%7C%20101052-00FFFF?style=flat-square)
![License](https://img.shields.io/badge/license-All%20Rights%20Reserved-fa9c1b?style=flat-square)
![Platform](https://img.shields.io/badge/platform-PC%20%7C%20Xbox%20%7C%20PlayStation-FF69B4?style=flat-square)

</div>

Everyday helper code my add-ons share, kept in one place so none of them has to carry its own copy. Any functions are subject to change.

## Dependencies

Optionals for additional features:
- **[LibAddonMenu-2.0](https://www.esoui.com/downloads/info7-LibAddonMenu-2.0.html):** its panels show in the Add-On Settings entry on PC in gamepad mode, and its add-on list gets Search all settings and Recently changed at the top. LibAPH's own settings panel uses it on PC.
- **[LibHarvensAddonSettings](https://www.esoui.com/downloads/info584-LibHarvensAddonSettings.html):** so do its panels; on console its add-on list gets Search all settings and Recently changed at the top. LibAPH's own settings panel uses it on console.

## Features

- **Window & Theme** - resizable status/scroll-list windows with a shared flat theme
- **Add-On Settings in Gamepad Mode** - LibAddonMenu-2.0 and LibHarvensAddonSettings pages open from the main menu's Add-On Settings entry on PC in gamepad mode, the same way they do on console
- **Search All Settings & Recently Changed** - two entries at the top of the add-on settings list, in keyboard and gamepad mode: one finds settings by name inside every add-on's page, the other lists the last ten settings you changed this week. Neither runs anything until you open it. Each add-on's settings page also reopens where you stopped scrolling, kept per server
- **Console Support** - right-stick window drag/resize, console text-entry and picker dialogs
- **Context Menu & Search Bar** - multi-level context menu, movable expanding search bar, key-hint icons
- **Module Manager** - soft-disables individual add-on files and rebuilds the Client Info file list
- **Wizard Helper** - schedules a first-run setup wizard, auto-unloads once completed
- **Messaging & Dialogs** - chained/window-hiding dialogs, safe CSAs, a chat logger
- **Player State** - crafting/interacting/menu busy checks, movement and teleport trackers
- **SavedVariables** - disk-usage reporting, throttled priority saves, unused-SV cleanup
- **Library & Version Checks** - checks an optional library's version and builds a shared warning message
- **Bug Reporting** - a shared `/xxxbugreport` popup format used by every add-on
- **QR Codes** - shows any text as a QR code in its own window, in parts when it's long; bug report boxes get a QR Code button
- **Activity Triggers** - a shared table of "is the player doing X" checks
- **Scheduler** - spreads work across frames within a time budget, loops and sorting across frames, staged add-on init, with an Adaptive switch and a per-frame slider in LibAPH's settings
  <details>
  <summary>Compared with LibAsync</summary>

  Frame time and FPS with no scheduler, with LibAsync and with LibAPH, capped at 60 FPS:

  ![Capped at 60 FPS](https://i.postimg.cc/x1cBW1dM/LIBAPH-SCHEDULER-SIMPLE-CAPPED.png)

  The same comparison with no FPS cap:

  ![Uncapped FPS](https://i.postimg.cc/zfh6G2Km/LIBAPH-SCHEDULER-SIMPLE-UNCAPPED.png)

  - **Work per frame:** LibAsync 3.1.6 fills each frame up to a frame-rate target *(60, 30, 20 or 15 fps)*. LibAPH adds up to 3 ms *(2 ms on console)*, or up to 12 ms *(10 ms on console)* for a job started with `adaptive = true`.
  - **While work runs:** LibAsync finishes sooner, but the frame rate drops while it works. LibAPH takes longer, but frames stay short and smooth.
  - **Console add-on CPU limit:** both stop 5 ms short of it.

  </details>
  <details>
  <summary>Multiple add-ons at once</summary>

  Three add-ons with different workloads. Staggered starts: A at frame 1, B at frame 4, C at frame 7.

  ![Three add-ons with staggered starts](https://i.postimg.cc/J4hFkzZK/LIBAPH-SCHEDULER-WORKLOAD-STAGGERED.png)

  The same staggered case with no FPS cap:

  ![Staggered starts, uncapped](https://i.postimg.cc/cLg5FkDZ/LIBAPH-SCHEDULER-WORKLOAD-STAGGERED-UNCAPPED.png)

  All three starting together at frames 1, 4 and 7.

  ![Three add-ons with repeated starts](https://i.postimg.cc/Pxz7mLSR/LIBAPH-SCHEDULER-WORKLOAD-REPEATING.png)

  The same repeated case with no FPS cap:

  ![Repeated starts, uncapped](https://i.postimg.cc/Y2RV0WGw/LIBAPH-SCHEDULER-WORKLOAD-REPEATING-UNCAPPED.png)

  LibAPH keeps each named job inside the per-frame budget, so every frame stays short. LibAsync takes turns too, but fills each frame to its frame-rate target.

  The same two cases as compact frame-time graphics:

  ![Frame time graphic with staggered starts](https://i.postimg.cc/Bt9bKVbd/LIBAPH-SCHEDULER-ESOUI-FRAME-TIME-STAGGERED.jpg)

  ![Frame time graphic with staggered starts, uncapped](https://i.postimg.cc/Zq7rdJSc/LIBAPH-SCHEDULER-ESOUI-FRAME-TIME-STAGGERED-UNCAPPED.jpg)

  ![Frame time graphic with repeated starts](https://i.postimg.cc/hPkTL2Nv/LIBAPH-SCHEDULER-ESOUI-FRAME-TIME-REPEATING.jpg)

  ![Frame time graphic with repeated starts, uncapped](https://i.postimg.cc/nhf9jCQn/LIBAPH-SCHEDULER-ESOUI-FRAME-TIME-REPEATING-UNCAPPED.jpg)

  </details>
  <details>
  <summary>How the two schedulers work</summary>

  Both schedulers step every pending job in the same frame. LibAPH rotates a cursor through its job list; LibAsync calls `next(jobs, name)`. That is why the frames above show `A`, then `A B`, then `B C` when add-ons overlap.

  LibAPH keeps frames short with a small per-frame budget — 3 ms on PC, 2 ms on console — and stops once that budget is spent:

  ```lua
  local budget = LibAPH.GetSchedulerBudgetMs()
  local start = NowMs()
  while pass <= 2 and not spent_all do
      local job = jobs[cursor]
      if job and not job.paused then
          now = RunStep(job, now)
          cursor = cursor + 1
          if now - start >= budget then spent_all = true end
      end
  end
  ```

  With Adaptive on, the budget grows one ms per smooth frame up to 12 ms (10 on console) and halves after a hitch. The player's Background work per frame setting overrides it when Adaptive is off. Frames stay around 10 ms in the graphics — roughly 7 ms of game work plus a ~3 ms add-on slice — and `~` marks that the slice varies.

  LibAsync fills each frame up to a frame-rate target instead. `spendTime` comes from the measured frame rate and the `/async stall <fps>` setting:

  ```lua
  local frameTimeTarget = VSYNC_FRAME_TIME_MS  -- 0.01667 s at 60 fps
  frameTimeTarget = min(1 / ASYNC_STALL_THRESHOLD, frameTimeTarget)
  spendTime = spendTime * 0.8 + frameTimeTarget * 0.2
  local spendTime = min(spendTime - nextFrameReduce, GetConsoleRemainingBudgetSeconds())
  while (now - start) <= spendTime do
      name, job = next(jobs, name)
      if job then DoJob(job) end
  end
  ```

  So it uses more of each frame — the 21.5 ms working frames in the graphics — and the frame rate dips while work runs. After an overrun it raises `nextFrameReduce`, which lowers the next frame's budget; it does not push the leftover work forward.

  Normal coding has no scheduler: each add-on does all its work at once, so the frame lasts as long as the whole job (79 ms in the repeated example) and then returns to normal.

  The compact graphics use three shades: violet = Lua work inside the frame budget, red = work that goes over the budget in that frame, blue = the reduced allowance on the following frame. Capped graphics use 16.6 ms (one 60 FPS frame) as a full box; uncapped ones use the console's 1000 ms add-on CPU limit as the ruler.

  The FPS figures are `1000 / frame time`: a 10 ms frame is ~100 FPS, 21.5 ms is ~46 FPS, 37 ms is ~27 FPS, and 79 ms is ~13 FPS. A 60 Hz cap shows at most 60 FPS regardless of extra frames the PC renders. On console the game's per-frame add-on CPU limit is 1000 ms, used as the ruler in the uncapped graphics.

  LibAPH is the better fit when your frame budget is already tight — older hardware, a 30–60 FPS display, or a capped frame rate. Its budget is a fixed millisecond slice (3 ms on PC, 2 ms on console; up to 12/10 ms with Adaptive), so add-on work uses only a few ms of a frame and your frame time stays close to what the game would do with no add-on work.

  LibAsync is doing exactly what it is designed to do, but its figures are not fixed: it fills each frame up to a target derived from your measured FPS and the `/async stall` setting. How long its working frames last — and how far the frame rate dips while it works — depends on your hardware, graphics settings and any FPS cap. The millisecond and FPS numbers here come from one example setup; treat them as illustrations, not guarantees.

  <details>
  <summary>Remarks</summary>

  - Using LibAsync increases the total time the work takes in exchange for a better frame rate. LibAPH takes the opposite trade: it keeps each frame short, so the same work finishes later but the frame rate stays steadier.
  - Lua code can cause hiccups and micro-freezes, and that has nothing to do with network lag. It happens when a single chunk is too large to split, such as a heavy string operation or a burst of server requests. Spread that kind of work over frames.
  - A long frame in the graphics is Lua time inside that frame, not lag. Red marks the part that runs past the frame budget; blue "Budget cut" is the following frame's smaller allowance after an overrun, not leftover work handed forward.
  - Neither scheduler can split one indivisible call. If a single step itself takes 20 ms, it still takes 20 ms inside a 3 ms budget. Break large operations into smaller steps before scheduling them.
  - The numbers in these graphics come from one example setup. Your hardware, graphics settings and any FPS cap change the result, so treat them as illustrations rather than measurements.
  - If your frame budget is already tight — older hardware, a 30–60 FPS display or a capped frame rate — LibAPH's fixed millisecond slice is the safer fit. LibAsync's target follows measured FPS, so its frame lengths and FPS figures vary with the machine.

  </details>
  </details>
- **Memory Cleanup** - the Auto Lua Memory Cleaner cleanup methods for any add-on, shown in Auto Lua Memory Cleaner when it is installed, plus a console hook for the game's Low Add-On memory warning so any add-on can free memory before the game disables add-ons
- **Saved Records** - packs long number lists for SavedVariables, rounds results and seals them so edits show
- **Build Hashes** - `/libaphhash` shows the release build hash of every add-on that reports one, and the SHA-256 of each of its files
- **Bug Report** - `/libaphbugreport` opens LibAPH's own bug report popup
- **Kept Key Bindings** - keeps changed key bindings as defaults in an add-on's own save, so they stop counting toward the game's limit
- **Status Line** - a one-line text overlay at the top right of the screen, and label text that is only set when it changes
- **Text Fitting** - wraps text into lines that fit, shrinks one-line text until it fits, and keeps text above graph lines
- **Crash Copy** - keeps unfinished work through a crash, disconnect or the game disabling add-ons, and says on the next load what cut it off
- **Memory Display** - Lua and add-on pool memory at the top right, on PC and console
- **Game Settings** - FPS cap, and Limit Background FPS / Idle Power Reduction held off while measuring
- **House Travel** - house destinations, random picks, and jumps that report when they fail
- **Map Marks** - a pulsing circle or shape on the map, with ready-made color and shape settings
- **Fast Travel** - nearest wayshrine, ways into a zone, the game's own travel dialogs and map pins by icon
- **Flash** - highlights a control or list row and blinks it, following the row while a list scrolls
- **Skill Jump** - opens the Skills screen on a skill and blinks it, on keyboard and controller
- **Quest Givers** - reads quest giver spots from LibQuestData at runtime when it's installed
- **Graphs** - pooled drawing for graphs that redraw often, with axis-step and time-tick helpers

## Installation

Extract `LibAPH` into your `AddOns` directory, then declare it as a dependency in your add-on manifest:

```
## DependsOn: LibAPH>=<version>
```

It loads as a global table; no `require` or manual initialization needed:

```lua
LibAPH.GetPlatformString()
```

## Usage

LibAPH's functions hang off the single global `LibAPH` table, organized internally by folder (`UI/`, `UTILS/`, `MODULES/`, `MENU/`, `HELPERS/`, `DATA/`). Call whatever you need directly:

```lua
local status = LibAPH.CreateStatusWindow({ name = "MyAddonUI", title = "My Addon" })
LibAPH.RegisterAddonDependencies("MyAddon", { "LibAPH" }, { "LibAddonMenu-2.0" })
LibAPH.Schedule("MyAddon_Cleanup", function() --[[ heavy work, one chunk per frame ]] end)
```

Editor support: the folder (~/LibAPH/EditorSupport) is for authors using any coding editor (Notepad++, VS Code, IntelliJ, Neovim, Sublime Text, etc.): it gives autocomplete, hover help and parameter hints for LibAPH's functions while you write your own add-on.

> [!WARNING]
> **Console Testing Notes:** This addon was developed and tested on **PC / Steam Deck** *(using Force Console Flow for console testing)*.

## API Reference

<details>
<summary><b>Window & Theme</b> (<code>UI/Window.lua</code>, <code>UI/Theme.lua</code>, <code>UI/Position.lua</code>)</summary>

- `MakeWindowResizable(control, opts)`: adds corner-drag resizing to a window
- `CreateStatusWindow(opts)`: builds a movable, resizable status window with the shared theme; `win.libaph_gamepad_resizer` resizes it with the left stick; `win.libaph_set_background_opacity(alpha)` fades its background from 0 to 1 and hides borders at 0
- `CreateRowList(parent, opts)`: builds a themed scroll list of rows
- `CreateScrollListWindow(opts)`: builds a full window wrapping a themed scroll list; controller support in gamepad mode and on console
- `CreateCopyTextBox(opts)`: builds a read-only, selectable copy-text box; `esouiBugReport` adds a Report Bug button to its footer.
- `CreateCopyTextBox(opts)` on console and in gamepad mode: button hints, sticks move and resize the box, Y opens Options; `esouiBugReport` and `links` add Report Bug and the add-on's links there. (Select All and Pastebin PC only)
- `CreateCopyTextBox(opts)`: `esouiBugReport` or `qrCode` adds QR Code button (Options entry with controller) that shows box's text as QR code and redraws it when text changes
- `OpenPastebin(win)` / `ConfirmOpenPastebin(win)`: opens (or confirms opening) external pastebin link; `win` steps aside in keyboard UI until the game's link confirm is answered
- `PASTEBIN_URL`: pastebin address those open
- `OpenBugList(win)` / `ConfirmOpenBugList(win)`: opens (or confirms opening) ESOUI bug list; `win` steps aside in keyboard UI until the game's link confirm is answered
- `StepActiveSearch(direction)`: cycles a search box's matches forward/backward
- `AddButtonHoverEffects(control, baseColor)`: adds the hover/press color states to a button
- `AddGhostText(editBox, ghostText)`: shows greyed-out placeholder text in an empty edit box
- `HandleKeybindButtonKey(keybind)` / `RegisterKeybindDefaults(namespace, store, defaults, modifiers)` / `CreateKeybindLabelButton(parent, opts)`: keybind-button handling and default-binding registration
- `SetWindowActive(window, label, isActive, opts)`: shows/hides a window based on whether it has anything to display
- `AddFragmentToScenes(fragment, sceneNames)` / `RemoveFragmentFromScenes(fragment, sceneNames)`: batch scene-fragment registration
- `CreateCogwheelButton(parent, name, onClicked, tooltipText)`: builds the settings-cogwheel button
- `IsScrollableMenuAvailable()` / `ShowScrollableMenu(control, entries, opts)` / `CloseScrollableMenu()` / `RefreshScrollableMenu()`: older names for context menu (`ShowContextMenu` / `CloseContextMenu` / `RefreshContextMenu`)
- `CreateToggleArrowButton(parent, name, onToggle, tooltipText)` / `SetToggleArrowOpen(button, open)`: expand/collapse arrow control
- `DockWindowBeside(win, other, gap, prefer)`: anchors one window beside another
- `PixelSize()`: returns the current UI pixel scale
- `AddPixelBorder(control, name, color)`: adds one-pixel border
- `ApplyPanelBackdrop(win, name, fill)`: applies flat panel background
- `CreateHeaderStrip(win, name, height)`: builds the header strip
- `CreateThemedCloseButton(win, name, onClick, right, top)`: builds the close button
- `StyleRowBackground(texture, index, is_section)` / `StyleScrollList(list, name)`: row striping and scrollbar styling
- `UseGreenSelection(combo)`: colors a dropdown's selected entry green
- `UseTextSelection(combo)`: shows a dropdown's selected entries as colored text with no background.
- `CreateStickyFragment(control, scenes)`: keeps a window's own close state sticky across scene changes
- `OpenGamepadSettings()`: opens the Add-On Settings list on PC in gamepad mode.
  - Search all settings finds settings and panels by name across every panel and submenu, and results work in place; Y resets a setting to its LibAddonMenu-2.0 or LibHarvensAddonSettings default; multi-select dropdowns open a page with All, None and every choice, up to the most allowed; Recently changed lists the last ten settings you changed this week, kept per server, and changes them in place; Reset all to defaults resets the whole panel after a confirm and runs the panel's own reset; sliders take a typed number and show the add-on's `decimals`, `format` and `unit`; icon pickers list their icons; dropdown choices show their `choicesTooltips` and follow `sort`; warnings and reload notes sit in tooltips; About shows author, version and links, and X opens a setting's `helpUrl`; links ask first and show the address they open, as the keyboard menu does; panels registered before LibAPH loaded show their settings at once when LibAddonMenu-2.0 has `GetOptionsTable`, otherwise once opened in the keyboard menu; the left and right triggers jump 10 rows or to the next header, a D-pad tap moves one row and holding it keeps moving either way
  - A custom control can give `gamepadPreview(holder, width, pending)`: it draws into `holder` in the tooltip panel while its row is selected and returns the height it used. LibAPH hides the holder's children before each call; `pending` is the highlighted, unsaved value in a slider or dropdown list, and nil on a tick. A custom control with `gamepadPreview` doesn't count as keyboard-only
- `GetRecentSettings()`: returns the last ten settings changed this week as `{ panel, name }`, newest first, kept per server; changes in every add-on menu count.
- `RememberSetting(panel, name)`: adds a setting to that list, for an add-on menu of its own.
- `SkipRecentSettingsPanel(name)`: keeps panel's settings out of that list.
- `GetSettingsSpot(kind, name)` / `SetSettingsSpot(kind, name, value)`: reads and saves settings page's scroll spot, kept per server. kind is "keyboard", "pad" or "console"; nil clears it.
- `GetLamSettingsPanels(retry)`: returns LibAddonMenu-2.0 panels with options as `{ id, name, options, settings }`, sorted by name; each setting is `{ control, name, path }`. A panel that errors while it is read is left out, and `retry` runs next frame to build the list again; PC only.
- `SkipLamSettingsPanel(id)`: keeps LibAddonMenu-2.0 panel out of that list and out of Add-On Settings.
- `CloseGamepadSettings()`: closes Add-On Settings if it is open.
- `RegisterLamOptions(lam, id, controls)`: registers panel's options with LibAddonMenu-2.0 without `gamepadOnly` rows; Add-On Settings gets the full list.
- `KeyboardControls(controls)`: returns the list without `gamepadOnly` rows, submenus included; the same table when nothing is left out.
- `gamepadOnly = true` on an option: shows the row only in Add-On Settings. (needs RegisterLamOptions)
- `noControlNeeded = true` on an option: keeps setting with `reference` in Add-On Settings and Search all settings before LibAddonMenu-2.0 builds its control. Without it, such settings stay out until the panel has been opened in the keyboard menu; set it only when the setting's functions don't read that control.
- `CreateWindowPosition(win, opts)`: saves and restores a movable window's spot, resets it to a default, and runs the console right-stick move
  - optional `opts.resizer`: `CreateGamepadResizer` that resizes the window with the left stick while the right stick moves it
  - optional `opts.onMoving(win)` runs every `opts.watchMs` (default 50 ms) while the window is dragged with the mouse or moved with the right stick; `opts.onMoveStop(win)` runs after the new spot is saved; `opts.onMoveEnd(win)` runs whenever a right-stick move ends, moved or not
  - `pos:WatchMove()` starts the `onMoving` loop by hand (returns false without `onMoving`); `pos:StopWatch()` stops it
- `GetScreenThirdAlign(control)` / `GetScreenThirdAlignAt(centerX, screenWidth)`: returns `TEXT_ALIGN_LEFT`, `TEXT_ALIGN_CENTER` or `TEXT_ALIGN_RIGHT` for whichever third of the screen a control's center sits in, so text can hug the nearest edge
- `IsPcGamepadUi()`: true on PC in gamepad mode, false on keyboard and on console.
- `UiModeStore(store, seed)`: returns the table holding the current mode's settings: `store` on keyboard and console, `store.gamepad_ui` on PC in gamepad mode. `seed` lists keys copied from `store` the first time gamepad mode is used.
- `UiModeValue(store, defaults, key, seed)`: reads `key` for the current mode, falling back to `defaults[key]`.
- `CreateUiModeLayout(getStore, getDefaults, keys, seed)`: returns table whose `keys` read and write per mode, other keys go to the store as before; `seed = true` starts gamepad mode from the keyboard values.
- `WatchUiMode(fn)`: runs `fn(gamepad)` when PC switches between keyboard and gamepad mode. (PC only)
- `EnableUndoRedo(edit, opts)`: keeps undo history for edit box, with typing grouped into steps; call `:Undo()` from your own button

<details>
<summary>Show a full Window & Theme example</summary>

```lua
local DemoWindow = { saved = {} }
local PAD = 12

local function Font(size)
	return string.format("$(MEDIUM_FONT)|%d|soft-shadow-thin", size)
end

local function MakeLabel(parent, text, size, color)
	local label = WINDOW_MANAGER:CreateControl(nil, parent, CT_LABEL)
	label:SetFont(Font(size or 14))
	label:SetColor(unpack(color or LibAPH.THEME.TEXT))
	label:SetText(text)
	return label
end

local function MakeButton(name, parent, text, width, onClick)
	local button = WINDOW_MANAGER:CreateControlFromVirtual(name, parent, "ZO_DefaultButton")
	button:SetDimensions(width, 26)
	button:SetText(text)
	button:SetHandler("OnClicked", onClick)
	return button
end

local function MakeTipLabel(parent, text, onEnter, onExit)
	local label = MakeLabel(parent, text, 14, LibAPH.THEME.ACCENT)
	label:SetMouseEnabled(true)
	label:SetHandler("OnMouseEnter", onEnter)
	label:SetHandler("OnMouseExit", onExit)
	return label
end

local function BuildDemoWindow()
	local win = WINDOW_MANAGER:CreateTopLevelWindow("LibAPHDemoWindow")
	win:SetDimensions(460, 520)
	win:SetClampedToScreen(true)
	win:SetMouseEnabled(true)
	win:SetMovable(true)
	win:SetDrawTier(DT_MEDIUM)
	win:SetDrawLayer(DL_OVERLAY)
	win:SetDrawLevel(9100)
	DemoWindow.window = win

	LibAPH.ApplyPanelBackdrop(win, "LibAPHDemoWindowBG", LibAPH.THEME.BG)
	LibAPH.CreateHeaderStrip(win, "LibAPHDemoWindowHeader", 30)
	LibAPH.CreateThemedCloseButton(win, "LibAPHDemoWindowClose", function() win:SetHidden(true) end, 12, 10)
	LibAPH.MakeWindowResizable(win, { minWidth = 440, minHeight = 500 })

	DemoWindow.position = LibAPH.CreateWindowPosition(win, {
		get = function() return DemoWindow.saved.left, DemoWindow.saved.top end,
		set = function(x, y) DemoWindow.saved.left, DemoWindow.saved.top = x, y end,
		placeDefault = function(control) control:SetAnchor(CENTER, GuiRoot, CENTER, 0, 0) end,
		mover = LibAPH.CreateGamepadMover(win),
	})
	DemoWindow.position:Apply()

	local title = MakeLabel(win, "LibAPH Demo", 16)
	title:SetAnchor(TOPLEFT, win, TOPLEFT, PAD, 7)

	local gear = LibAPH.CreateCogwheelButton(win, "LibAPHDemoGear", function()
		d("LibAPH Demo: gear clicked")
	end, "Cogwheel tooltip, built into the button")
	gear:SetAnchor(TOPRIGHT, win, TOPRIGHT, -40, 1)

	local y = 42
	local function Place(control, height)
		control:SetAnchor(TOPLEFT, win, TOPLEFT, PAD, y)
		y = y + height + 8
	end
	local function Section(text)
		Place(MakeLabel(win, text, 13, LibAPH.THEME.MUTED), 16)
	end

	Section("Buttons")
	local hover = MakeLabel(win, "Hover Me", 14, LibAPH.THEME.ACCENT)
	hover:SetDimensions(90, 26)
	hover:SetVerticalAlignment(TEXT_ALIGN_CENTER)
	hover:SetMouseEnabled(true)
	hover.libaph_click_action = function() d("LibAPH Demo: hover label clicked") end
	LibAPH.AddButtonHoverEffects(hover, LibAPH.THEME.ACCENT)
	Place(hover, 26)

	local copy_box = LibAPH.CreateCopyTextBox({ name = "LibAPHDemoCopyBox", titleText = "Demo Copy Box" })
	local copy_button = MakeButton("LibAPHDemoCopyButton", win, "Copy Box", 100, function()
		copy_box:Show("Select-and-copy text lives here.")
	end)
	copy_button:SetAnchor(LEFT, hover, RIGHT, 8, 0)
	local pastebin_button = MakeButton("LibAPHDemoPastebinButton", win, "Pastebin", 100, function()
		LibAPH.ConfirmOpenPastebin(win) -- LibAPH.OpenPastebin(win) skips the confirm dialog
	end)
	pastebin_button:SetAnchor(LEFT, copy_button, RIGHT, 8, 0)

	Section("Checkbox")
	local check = WINDOW_MANAGER:CreateControlFromVirtual("LibAPHDemoCheck", win, "ZO_CheckButton")
	ZO_CheckButton_SetLabelText(check, "Show the row list")
	ZO_CheckButton_SetCheckState(check, true)
	Place(check, 20)

	Section("Dropdowns")
	local combo_container = WINDOW_MANAGER:CreateControlFromVirtual("LibAPHDemoCombo", win, "ZO_ComboBox")
	combo_container:SetDimensions(180, 26)
	Place(combo_container, 26)
	local combo = ZO_ComboBox_ObjectFromContainer(combo_container)
	combo:SetSortsItems(false)
	for _, size_name in ipairs({ "Small", "Medium", "Large" }) do
		combo:AddItem(combo:CreateItemEntry(size_name, function(_, choice)
			d("LibAPH Demo: picked " .. choice)
		end))
	end
	combo:SelectFirstItem(true)
	LibAPH.UseGreenSelection(combo)

	local menu_combo_container = WINDOW_MANAGER:CreateControlFromVirtual("LibAPHDemoMenuCombo", win, "ZO_ComboBox")
	menu_combo_container:SetDimensions(180, 26)
	menu_combo_container:SetAnchor(LEFT, combo_container, RIGHT, 12, 0)
	local menu_combo = ZO_ComboBox_ObjectFromContainer(menu_combo_container)
	menu_combo:SetSelectedItemText("Opens a context menu")
	LibAPH.UseContextMenuForCombo(menu_combo_container, function()
		return {
			{ text = "Option A", onClick = function() menu_combo:SetSelectedItemText("Option A") end },
			{ text = "Option B", onClick = function() menu_combo:SetSelectedItemText("Option B") end },
		}
	end)

	Section("Context menu: right-click anywhere in this window")
	local show_hints = true
	win:SetHandler("OnMouseUp", function(control, button, upInside)
		if not upInside or button ~= MOUSE_BUTTON_INDEX_RIGHT then return end
		LibAPH.ShowContextMenu(control, {
			{ header = true, text = "LibAPH Demo" },
			{ text = "Say hello", hint = show_hints and "d()" or nil, onClick = function() d("LibAPH Demo: hello") end },
			{ text = "Show hints", checkbox = true, checked = show_hints, onToggle = function(on) show_hints = on end },
			{ divider = true },
			{ text = "More", submenu = function()
				return {
					{ text = "Sub item", onClick = function() d("LibAPH Demo: sub item") end },
					{ text = "Disabled item", enabled = false },
				}
			end },
		})
	end)
	y = y + 4

	Section("Tooltips: hover each word")
	local text_tip = MakeTipLabel(win, "Text", function(self)
		InitializeTooltip(InformationTooltip, self, BOTTOM, 0, -4)
		SetTooltipText(InformationTooltip, "InformationTooltip with plain text")
	end, function() ClearTooltip(InformationTooltip) end)
	Place(text_tip, 20)

	local side_tip = MakeTipLabel(win, "Side", function(self)
		ZO_Tooltips_ShowTextTooltip(self, RIGHT, "ZO_Tooltips_ShowTextTooltip, anchored to one side")
	end, function() ZO_Tooltips_HideTextTooltip() end)
	side_tip:SetAnchor(LEFT, text_tip, RIGHT, 24, 0)

	local item_tip = MakeTipLabel(win, "Item", function(self)
		local link = GetItemLink(BAG_WORN, EQUIP_SLOT_CHEST)
		InitializeTooltip(ItemTooltip, self, BOTTOM, 0, -4)
		if link ~= "" then
			ItemTooltip:SetLink(link)
		else
			SetTooltipText(ItemTooltip, "No chest piece equipped")
		end
	end, function() ClearTooltip(ItemTooltip) end)
	item_tip:SetAnchor(LEFT, side_tip, RIGHT, 24, 0)

	local ability_tip = MakeTipLabel(win, "Ability", function(self)
		local ability_id = GetSlotBoundId(ACTION_BAR_FIRST_NORMAL_SLOT_INDEX + 1, HOTBAR_CATEGORY_PRIMARY)
		InitializeTooltip(AbilityTooltip, self, BOTTOM, 0, -4)
		if ability_id ~= 0 then
			AbilityTooltip:SetAbilityId(ability_id)
		else
			SetTooltipText(AbilityTooltip, "First front-bar slot is empty")
		end
	end, function() ClearTooltip(AbilityTooltip) end)
	ability_tip:SetAnchor(LEFT, item_tip, RIGHT, 24, 0)

	Section("Search box")
	local search_bg = WINDOW_MANAGER:CreateControlFromVirtual("LibAPHDemoSearchBG", win, "ZO_EditBackdrop")
	search_bg:SetDimensions(220, 26)
	Place(search_bg, 26)
	local search_box = WINDOW_MANAGER:CreateControlFromVirtual("LibAPHDemoSearch", search_bg, "ZO_DefaultEditForBackdrop")
	LibAPH.AddGhostText(search_box, "Search rows...")
	search_box:SetHandler("OnEnter", function()
		LibAPH.StepActiveSearch(1) -- -1 steps to the previous match instead
	end)

	Section("Row list")
	local row_area = WINDOW_MANAGER:CreateControl("LibAPHDemoRowArea", win, CT_CONTROL)
	row_area:SetDimensions(200, 66)
	Place(row_area, 66)
	LibAPH.CreateRowList(row_area, { spacing = 2 }):SetRows({ "Row one", "Row two", "Row three" })
	ZO_CheckButton_SetToggleFunction(check, function(_, checked)
		row_area:SetHidden(not checked)
	end)

	LibAPH.RegisterKeybindDefaults("LibAPHDemo", DemoWindow.saved, { LibAPHDemo_Toggle = KEY_F5 })
	local keybind_button = LibAPH.CreateKeybindLabelButton(win, {
		action = "LibAPHDemo_Toggle",
		name = "Toggle Demo",
		callback = function() win:SetHidden(not win:IsHidden()) end,
	})
	keybind_button:SetAnchor(BOTTOMLEFT, win, BOTTOMLEFT, PAD, -PAD)

	local arrow, list_sticky
	local list_api = LibAPH.CreateScrollListWindow({
		name = "LibAPHDemoListWindow",
		titleText = "Demo List Window",
		rowHeight = 20,
		onClose = function()
			list_sticky:Close()
			LibAPH.SetToggleArrowOpen(arrow, false)
		end,
	})
	list_api:SetRows({ { text = "Row one", tooltip = "Rows can carry their own tooltip" }, { text = "Row two" } })
	list_api:Hide()
	LibAPH.MakeWindowResizable(list_api.window, { minWidth = 150, minHeight = 100 })

	list_sticky = LibAPH.CreateStickyFragment(list_api.window, { "hud", "hudui" })
	arrow = LibAPH.CreateToggleArrowButton(win, "LibAPHDemoArrow", function(wants_open)
		if wants_open then
			LibAPH.DockWindowBeside(list_api.window, win, 6)
			list_sticky:Open()
		else
			list_sticky:Close()
		end
		return wants_open
	end, "Show/hide the list window")
	arrow:SetAnchor(BOTTOMRIGHT, win, BOTTOMRIGHT, -8, -8)
	LibAPH.SetToggleArrowOpen(arrow, false)

	local demo_fragment = ZO_SimpleSceneFragment:New(win)
	LibAPH.AddFragmentToScenes(demo_fragment, { "hud", "hudui" })

	d(string.format("LibAPH Demo: UI pixel scale is %.3f", LibAPH.PixelSize()))
end

SLASH_COMMANDS["/demowindow"] = function()
	if not DemoWindow.window then
		BuildDemoWindow()
	else
		DemoWindow.window:SetHidden(not DemoWindow.window:IsHidden())
	end
end
```

</details>

</details>

<details>
<summary><b>QR Codes</b> (<code>UTILS/QRCode.lua</code>, <code>UI/QRWindow.lua</code>)</summary>

- `ShowQRCode(opts)` / `UpdateQRCode(owner, text)` / `HideQRCode()` / `IsQRCodeShown()`: shows `opts.text` as QR code in its own window under `opts.title`; `opts.owner` closes it with that window; long text splits into parts that Previous and Next, D-pad or LB and RB turn; B closes it
- `NewQRCode(text, opts)`: QR encoder (byte mode, level L, versions 1 to 40) that builds one step per `code:Step()` until `code:IsDone()`, then `code:IsDark(x, y)` reads modules; returns nil, "too long" when text doesn't fit `opts.maxVersion`
- `EncodeQRCode(text, opts)`: same code, built at once
- `QR_CODE_MAX_VERSION`: largest QR code version encoder builds (40)
- `SplitQRCodeText(text, maxBytes)`: splits text into equal parts that fit, at line break where it can, never inside character
- `QRCodeCapacity(version)` / `QRCodeSize(version)`: bytes that fit and modules per side

</details>

<details>
<summary><b>Console</b> (<code>UI/Gamepad.lua</code>, <code>UI/GamepadDialogs.lua</code>)</summary>

- `CreateGamepadMover(target)`: right-analog-stick window dragging
- `CreateGamepadResizer(target, opts)`: stick window resizing; opts take minWidth, minHeight, maxWidth, maxHeight, onResizing and onResizeStop, and `onStick(x, y, speed, target)` to use the stick for something else, such as text size. `ToggleGamepadResize(enable, timeoutMs)` sets how long it waits without input
- `ForceControllerKeybindIcons()`: forces controller-button icons instead of keyboard keys
- `AskText(spec)`: asks for text with the gamepad entry in gamepad mode and a keyboard dialog otherwise. spec takes id, title, body, prompt, initial, maxChars, onConfirm and onClosed
- `ShowGamepadTextEntry(opts)` / `ShowGamepadPicker(opts)`: console text entry and picker dialogs; `allowEmpty = true` lets A accept empty text entry
- `GAMEPAD_TEXT_ENTRY_DIALOG` / `GAMEPAD_PICKER_DIALOG` / `GAMEPAD_OPTIONS_DIALOG`: dialog names behind those three, for `ZO_Dialogs_IsShowing` or `ZO_Dialogs_ReleaseDialog`
- `RefreshGamepadTextGhost()`: reads suggestion for open text entry again after its list changed; returns true when suggestion shows
  - optional `opts.textType`: edit box text type, such as `TEXT_TYPE_NUMERIC` (default `TEXT_TYPE_ALL`)
  - optional `opts.onOptions(text)`: adds Y, which closes the box and passes on the typed text; `opts.optionsText` names the button (default Options)
- `ShowGamepadOptions(opts)`: gamepad list of ticks and choices under headers. Rows take `header`, `text`, `hint` and either `checkbox` with `checked()` and `onToggle(now)`, or `callback(index)`; a tick flips in place and the list keeps its row. Takes `opts.title`, `opts.rows`, `opts.selected` and `opts.onCancel`
- `AttachGamepadListKeys(dialog)` / `DetachGamepadListKeys()`: gives gamepad dialog's `entryList` left and right trigger jumps of 10 rows, stopping at headers, and held D-pad repeat both ways. Attach in `OnShownCallback`, detach in `onHidingCallback`; ShowGamepadOptions, ShowGamepadPicker and Add-On Settings already do
- `GamepadListPress(key)` / `GamepadListRelease(key)`: key handlers bound in `UI/Bindings.xml` for `up`, `down`, `page_up` and `page_down`. Return true only for trigger keys, so D-pad presses still reach the game's list
- `RegisterPadSettingsPanel(name)`: gives add-on's LibHarvensAddonSettings panel trigger jumps of 10 rows, stopping at sections, while the game's settings screen shows it; AppendConsoleLinks and ConsoleLinkSettings call it. (console only)
- `SettingsListPress(key)`: key handler bound in `UI/Bindings.xml` for `page_up` and `page_down` in registered panels; returns false while a dialog is on screen or another author's panel is open
- `AcceptSuggestionPress()` / `AcceptSuggestionRelease()`: RT key handlers for ShowGamepadTextEntry's greyed completion; holding RT for 0.6 s fills it in, and with no completion RT goes to the dialog

</details>

<details>
<summary><b>Controller Focus</b> (<code>UI/PadFocus.lua</code>, <code>UI/Bindings.xml</code>)</summary>

- `RegisterPadFocus(name, spec)`: one shared controller layer for every add-on window. Returns a handle with `:Request(auto)`, `:Release(passOn)`, `:IsFocused()` and `:Unregister()`. `spec.canFocus(auto)` says whether the window can act, `spec.onFocus()` and `spec.onBlur(reason)` run when it gets or loses the buttons (`reason` is `"taken"` or `"released"`), `spec.buttons[button]()` handles a press and returns `true` when it used it, and `spec.release[button]()` runs when that button comes up
- `GetPadFocusOwner()`: the name of the window that has the controller, or `nil`

<details>
<summary>For add-on authors: the shared controller layer</summary>

LibAPH has one controller layer that every add-on window can share. Only the window with focus gets the buttons: opening another add-on's window takes focus from yours, closing it hands focus back to the window used before, and a button the focused window doesn't use goes to the game. Dialogs always get their buttons, and a window that is hidden behind a menu lets the menu have them.

Register once with a name and a handler for each button your window uses: `up`, `down`, `left`, `right`, `lb`, `rb`, `lt`, `rt`, `a`, `x`, `y`, `ls`, `rs` or `b`. A handler returns true when it used the press. `release` handlers run when the button comes up, or at once if your window loses focus while it is held, so a hold never keeps running.

`Request(false)` takes focus, for when the player opens your window. `Request(true)` takes it only when no other window has it, for a window that takes control on its own (on console, for example). `Release(true)` hands focus back to the window used before; call it when your window closes. `canFocus` must say false while your window can't act. Keep the `LibAPH.RegisterPadFocus` check (or your own layer as a fallback), so your add-on still works with an older version of LibAPH. (not recommended so please update to latest version)

```lua
local DemoPad = { name = "DemoPad" }

local function IsPad() return LibAPH.IsGamepadUI() end

local function Close()
	DemoPadWindow:SetHidden(true)
	if DemoPad.focus then DemoPad.focus:Release(true) end
end

local function Open()
	DemoPadWindow:SetHidden(false)
	if DemoPad.focus then DemoPad.focus:Request(false) end
end

EVENT_MANAGER:RegisterForEvent(DemoPad.name, EVENT_ADD_ON_LOADED, function(_, addon_name)
	if addon_name ~= DemoPad.name then return end
	EVENT_MANAGER:UnregisterForEvent(DemoPad.name, EVENT_ADD_ON_LOADED)
	if not (LibAPH and LibAPH.RegisterPadFocus) then return end
	DemoPad.focus = LibAPH.RegisterPadFocus(DemoPad.name, {
		canFocus = function() return IsPad() and not DemoPadWindow:IsHidden() end,
		onFocus = function() DemoPadWindowHints:SetHidden(false) end,
		onBlur = function() DemoPadWindowHints:SetHidden(true) end,
		buttons = {
			up = function() return DemoPad.Scroll(-1) end,
			down = function() return DemoPad.Scroll(1) end,
			b = function() Close() return true end,
		},
	})
	SLASH_COMMANDS["/demopad"] = Open
end)
```

</details>

</details>

<details>
<summary><b>Context Menu</b> (<code>UI/ContextMenu.lua</code>, <code>UI/InventoryMenu.lua</code>)</summary>

- `ShowContextMenu(control, entries, opts)` / `CloseContextMenu()` / `CloseContextMenuLevel()`: opens/closes the multi-level menu; it opens beside `opts.window` (or `control`): on the side (below, above, left or right) where the whole menu fits and the screen is most open, else the roomier of below and above, then inside, with `opts.gap`, `opts.belowGap` and `opts.aboveGap` keeping room for hint bars
- `PlaceContextMenuBeside(window, opts)`: moves the open menu beside another window in the same order, with the same `opts`
- `IsContextMenuOpen()` / `GetContextMenuDepth()` / `GetContextMenuRowCount(level)` / `GetContextMenuPlacement(level)`: menu-state queries
- `GetContextMenuTooltipText()`: text of tooltip shown beside open menu row, or nil
- `RefreshContextMenu()`: rebuilds the currently open menu in place
- `ContextMenuRowClicked(row)` / `ContextMenuRowEntered(row)` / `MoveContextMenuFocus(direction)` / `ActivateContextMenuFocus()`: row interaction and console focus movement
- `UseContextMenuForCombo(container, build, opts)`: adapts a combo box to open through this context menu
- `GroupedChoiceEntries(groups, opts)` / `ShowGroupedChoiceMenu(control, groups, opts)`: a long list of choices split into one scrollable submenu per group (e.g. Default Categories / User Categories), with the current choice ticked and its group colored
- `RegisterInventoryMenu(name, build)`: adds entries to the game's right-click menu on inventory items; `build(inventorySlot, add)` runs while the game builds that menu, and `add(text, callback)` puts an entry in it through the game's own slot actions, so the menu is laid out once. Registering the same name again replaces its builder. (PC only)
- `RegisterItemTooltipLine(name, keyboard, pad)`: adds lines to item tooltips; `keyboard(tooltip, bag, slot)` and `pad(tooltip, bag, slot)` run for keyboard and gamepad tooltips, and registering same name again replaces both

</details>

<details>
<summary><b>Search Bar & Key Hints</b> (<code>UI/SearchBar.lua</code>, <code>UI/KeyHints.lua</code>)</summary>

- `CreateSearchBar(opts)`: a movable search bar that expands into a match palette, with a console route. `opts.emptyHint(text, scope)` returns a tooltip for a search that finds nothing. With a controller, Y in the search box opens Options: recent searches, `opts.menuExtras`, Active scope and a tick for every `opts.scopeToggles` scope, grouped like the keyboard menu
- `CreateKeyHints(parent, name, hints)`: shows the game's key icons, drawn key caps, or controller button hints
- `GetKeyIconPath(key, gamepad)`: game's icon path for key code, gamepad icon when `gamepad` is true, else keyboard or mouse icon
- `CreatePadHintBar(name, opts)`: a controller hint bar under a window (above it when there's no room), one line per hint so the button icons never overlap, drawn just above the add-on's own windows (`opts.parent`, the owner and any `opts.above` controls or functions) on their tier and layer, and hidden while `opts.parent` is hidden; `:Show(owner, parts)` returns the room it takes below and above, `:Hide()`, `:GetText()`, `:IsShown()`

</details>

<details>
<summary><b>Status Icons</b> (<code>UI/StatusIcons.lua</code>)</summary>

- `CreateStatusIconStrip(parentControl, selfHandled, slots, size)`: builds a colored status-icon strip for a row
- `UpdateStatusIconStrip(icons, anchorControl, statusIcons, growLeftward, offsetX, relativePoint)`: repositions/refreshes an icon strip
- `SetStatusIconFocused(icon, focused, focusScale)`: highlights an icon on console focus

</details>

<details>
<summary><b>Module Manager</b> (<code>MODULES/ModuleManager.lua</code>)</summary>

- `ToggleModuleDisabled(store, moduleFileFuncs, modKey, notifyFn, silent)`: soft-disables/re-enables one module
- `ApplyModuleDisableOverrides(store, moduleFileFuncs, modulesTable, nilOutFn, getFn)`: nils out a disabled module's functions at load
- `RegisterModuleLifecycle(modKey, hooks)` / `HasModuleLifecycle(modKey)` / `SyncModuleLifecycle(modulesTable, modKey, isDisabled)`: onLoad/onUnload hooks for modules that can apply live
- `StashFunc(modKey, fname, fn)` / `GetStashedFunc(modKey, fname)`: keeps a disabled module's function retrievable without re-enabling it
- `CallOptional(warnedTable, tag, unavailableNote, fn, label, ...)`: calls a possibly-nil (module-disabled) function, warning once if it's missing
- `BuildModuleFileList(moduleOrder, moduleFiles, getState, labels, sep)` / `FormatModuleFileLine(filename, state, labels)`: builds the Client Info "Files" list
- `BuildModuleLoadButton(opts)`: builds the settings-menu unload/reload button for one module

</details>

<details>
<summary><b>Wizard</b> (<code>MODULES/Wizard.lua</code>)</summary>

- `ScheduleWizardIfNeeded(isCompleted, runFn, delayMs)`: runs the first-time setup wizard once, after a short delay
- `AutoUnloadWizardModule(settings, toggleFn)`: soft-disables the wizard module once it's been completed

</details>

<details>
<summary><b>Menu State</b> (<code>MENU/MenuState.lua</code>, <code>MENU/MenuRefresh.lua</code>)</summary>

- `TrackSubmenuOpenState(savedTable, reference)` / `RestoreSubmenuOpenState(savedTable, reference)` / `PersistSubmenuOpenState(savedTable, reference)`: remembers LAM2 submenu's open/closed state. (PC only)
- `CreateMenuLabelRefresher(addonPrefix, panelGetter)`: forces a settings panel's labels to redraw on language change

</details>

<details>
<summary><b>Messaging & Dialogs</b> (<code>HELPERS/Messaging.lua</code>)</summary>

- `ShowDialogChained(dialogId, title, body, buttons, delayMs, onClosed, onShown)`: shows one dialog after another in sequence; `onShown(dialog, isGamepad)` runs once it is on screen
- `ShowDialogHidingWindows(windows, dialogId, title, body, buttons, delayMs, onClosed)`: hides given windows while a dialog is up, restores them after, ref-counted across chained steps
- `SafeCSA(enabled, title, body, lifespanMs)`: shows a center-screen announcement only if the setting allows it
- `CreateChatLogger(shortTag, colorHex)`: builds a tagged, colored chat print function
- `SendRawChatLine(msg)`: prints a raw line to chat, working on console where `CHAT_SYSTEM:AddMessage` doesn't
- `SetSlashCommandsShown(names, shown)`: adds or removes slash commands and clears the chat autocomplete, so a command only exists while it can act
- `IsSafeToReloadUI()` / `ReloadUIWhenSafe(namespace, opts)`: defers a `ReloadUI()` until it's safe to do (not mid-combat, etc.)

</details>

<details>
<summary><b>Player State</b> (<code>HELPERS/PlayerState.lua</code>)</summary>

- `IsPlayerCrafting()` / `IsPlayerInteracting()` / `IsPlayerInMenu()`: quick busy-state checks
- `CheckBusyReason(checks)`: runs a list of busy checks and returns which one (if any) is true
- `CreateMovementTracker(opts)` / `CreateTeleportTracker(opts)`: tracks player movement/teleport state over time
- `RunWhenPlayerActivated(namespace, fn)`: defers a function until `EVENT_PLAYER_ACTIVATED`
- `GetClientStartTime()` / `IsSameClientSession(recordedStart, toleranceSec)`: detects whether the client has restarted since a saved timestamp

</details>

<details>
<summary><b>SavedVariables</b> (<code>HELPERS/SavedVariables.lua</code>)</summary>

- `IsPrioritySaveSupported()` / `RequestPrioritySave(addonName)` / `RequestPrioritySaveForRunningAddons(onSaved)`: forces an early SavedVariables write
- `RequestThrottledPrioritySave(namespace, addonName, throttleMs, force)` / `RequestThrottledPrioritySaveSweep(namespace, throttleMs, force, onSaved)`: same as above but rate-limited
- `GetSavedVariablesDiskCapacityMB()` / `GetSavedVariablesDiskUsageMB(addonIndex)` / `GetTotalSavedVariablesDiskUsageMB()` / `GetUnusedSavedVariablesDiskUsageMB()`: disk-usage reporting
- `ClearUnusedSavedVariables()` / `DeleteSavedVariablesForAddon(addonIndex)`: frees disk space from disabled/removed add-ons

</details>

<details>
<summary><b>Library & Self Version Checks</b> (<code>UTILS/LibraryVersion.lua</code>, <code>UTILS/SelfVersion.lua</code>)</summary>

- `CheckLibraryVersion(addonName)`: returns an optional library's installed version and whether it's enabled
- `GetLibraryDriftColor(installedVer, tableVer)` / `FormatLibraryVersion(ver, enabled, requiredVer, formatters)`: colors/formats a version for display
- `BuildLibraryWarning(templates, fullName, shortName, ver, enabled, requiredVer, consequence)` / `BuildLibraryWarningFromData(...)`: builds the missing/disabled/outdated-library warning text (dialog + CSA + chat)
- `CheckSettingsLibraries(opts)` / `WarnOnceAboutLibraries(saved, alerts, print_alert)` / `ShowMissingLibraryWarning(opts)`: builds the alerts for LibAddonMenu-2.0 and LibHarvensAddonSettings, prints them once per saved table, or shows them in one dialog
- `CheckSelfVersion(store, currentVersion, opts)`: detects if this add-on's own AddOnVersion changed since last load
- `VERSION`: LibAPH's own version as `YYYY.MM.DD.HH.mm` string
- `CheckAddonVersions(knownVersions, warnedTable, onMismatch)`: compares known dependent add-ons' versions against a reference table

</details>

<details>
<summary><b>Bug Reporting</b> (<code>UTILS/BugReport.lua</code>)</summary>

- `SetAddonMetadataProvider(provider)`: registers how to fetch an add-on's own metadata for reports
- `CreateAddonBugReporter(opts)`: builds a ready-to-use `/xxxbugreport` popup for one add-on
- `CreatePanelBugReporter(opts)`: builds bug report for add-on's settings panel. Takes `addonName`, `title`, `version`, `boxName`, `links` (panel header), `controls` (table or function) and optional `settingsLabel`; the controls fill the report's Settings part
- `BUG_REPORT_MAX_CHARS` / `BUG_REPORT_TITLE` / `PASTEBIN_MESSAGE`: bug report text cap (50,000 characters), box title and pastebin hint, both localized
- `BugReportButton(reporter)`: full-width red BUG REPORT button for LAM panel; put it first
- `ConsoleBugReportSetting(lhas, reporter)`: same button as LibHarvensAddonSettings setting
- `OpenBugReport(reporter)`: opens that reporter's bug report
- `SettingsLinesFromControls(controls)`: one line per setting with its current value, slider values and dropdown choices included, headers and submenus indented
- `/libaphbugreport`: opens LibAPH's own bug report popup
- `GetLiveApiLine()`: the current live API version, formatted
- `BuildEnabledAddonsReport()` / `BuildEnvironmentReport()`: lists every enabled add-on/library, one line each: `- Name / Version <version> / AddOnVersion <number> / API <API versions> (current) / Build <first 16 hash characters>`; Version and the API numbers come from `GetManifest` or the metadata provider and are left out when neither has them
- `DefaultBugReportSections(hasErrors, sectionsOn)` / `BuildBugReportSections(opts)` / `BuildBugReportText(opts)` / `RenderBugReport(sections, enabled)`: assembles the final report text
- `BUG_REPORT_SECTIONS`: every bug report section as `{ key, label, defaultOff }`, in report order; keys are what `sectionsOn` takes
- `BuildMemoryReport()`: the Memory Usage section (Lua and add-on pool memory, plus the add-on memory limit where the game has one); it starts off in the section dropdown unless the copy box gets `sectionsOn = { memory = true }`
- `FitBugReportText(text)`: trims a report to fit the SavedVariables character limit

</details>

<details>
<summary><b>Build Hashes</b> (<code>UTILS/Builds.lua</code>)</summary>

- `/libaphhash`: lists every add-on that reported a build, with its AddOnVersion and build hash; `/libaphhash <add-on>` adds the SHA-256 of each of its files
- `SetBuild(addon, hash, files)`: called once by an add-on's `BuildHash.lua`, which the release workflow writes into the zip; `hash` is the SHA-256 of `files`, the `sha256sum`-style list of every file the zip ships; a call without `hash` marks a development copy, and a second call for the same add-on is ignored
- `GetBuild(addon)`: returns the hash and the file list, `false` for a development copy, or nil when the add-on never called `SetBuild`
- `SetManifest(addon, version, api)`: called once by `BuildHash.lua` with the manifest's `## Version` and `## APIVersion`, which the game never hands Lua; a second call for the same add-on is ignored
- `GetManifest(addon)`: returns `{ displayVersion, apiVersion }` from `SetManifest`, or nil when the add-on never called it
- `ShortBuild(addon)`: the first 16 characters of the hash, or the development copy text; bug reports add it to each add-on's line and to their first line
- `BuildHashReport(filter)` / `ShowBuildHashes(filter)`: the `/libaphhash` text, and the copy box that shows it

</details>

<details>
<summary><b>Links</b> (<code>UTILS/Links.lua</code>)</summary>

- `OpenURL(url)`: opens a link through the game's confirm dialog, on PC and console
- `OpenLinkHidingWindows(windows, url)`: opens link through the game's confirm dialog; in keyboard UI it hides given windows until the confirm is answered (click, focus back, browser closed, or 20 s at most), so it never opens behind them. Gamepad UI leaves windows as they are
- `ConsoleLinkControls(header)`: builds Links header and one button for each website, feedback, translation and donation link in a LAM panel header. (console only, empty elsewhere)
- `AppendConsoleLinks(controls, header)`: adds those buttons to the end of a controls table and returns the table
- `FoldConsoleNotes(controls, title)` / `FoldConsoleLabels(lhas, settings, title)`: on console, moves LibAddonMenu-2.0 description notes or LibHarvensAddonSettings labels into tooltip of setting after them; notes with no setting after them become one label that holds them. Returns list unchanged on PC
- `ConsoleLinkSettings(lhas, header)`: Links section and one button for each link in LAM panel header, as LibHarvensAddonSettings settings. (console only, empty elsewhere)
- `LINK_KINDS`: link keys those buttons read from `header`, in button order: `website`, `feedback`, `translation`, `donation`
- `ESOUI_BUG_REPORT_URL`: ESOUI bug report page
- `ESOUI_BUG_LIST_URL`: ESOUI bug list

</details>

<details>
<summary><b>Dependency Registration</b> (<code>UTILS/DependencyRegistry.lua</code>)</summary>

- `RegisterAddonDependencies(addonName, requiredLibs, optionalLibs)`: declares an add-on's dependencies for the Client Info panel

</details>

<details>
<summary><b>Activity Triggers</b> (<code>HELPERS/ActivityTriggers.lua</code>)</summary>

- `GetActivityTriggers()` / `GetActivityTriggerGroups()` / `GetActivityTriggersInGroup(group_id)` / `GetActivityTrigger(id)`: reads the trigger table
- `RegisterActivityTrigger(definition)`: adds a new "is the player doing X" trigger
- `IsActivityTriggerActive(id, context)` / `CountActiveActivityTriggers(ids, context)`: evaluates triggers
- `RegisterActivityTriggerWatcher(namespace, callback, delayMs)` / `UnregisterActivityTriggerWatcher(namespace)`: watches for trigger state changes
- `GetPlayerStatusIcon(playerStatus)` / `GetFriendList()` / `GetIgnoredList()` / `GetGroupDisplayNames()` / `GetLootWindowSeconds()`: related player/social lookups

</details>

<details>
<summary><b>Add-on Manager Helpers</b> (<code>HELPERS/AddonManager.lua</code>, <code>UTILS/Platform.lua</code>)</summary>

- `EnableRequiredDependencies(index, setEnabled, onEnabled)` / `EnableAddonWithDependencies(index, setEnabled, onEnabled)`: enables an add-on along with its dependencies
- `BuildAddonIndexByName()`: returns `{ [name] = index }` for every add-on in game's add-on list
- `GetPlatformString()` / `GetPlatformServiceName()`: platform and storefront detection
- `GetKeybindMarkup(action)`: the bound key for an action as inline icon markup, or an empty string when nothing is bound
- `IsGamepadUI()`: true on console and on PC in gamepad mode. It answers whether the game shows its gamepad screens, and IsConsoleUI answers what platform it is
- `ByInputMode(keyboard, gamepad)`: returns the first value with a mouse and keyboard and the second with gamepad screens. Ask when you draw, because a player can switch at any time with "Automatic Settings"
- `GetBoldFontFace() / GetMediumFontFace()`: the font face for the current mode, to build a face|size|effect string
- `IsGameScreenShown()`: true only while the base game scene is fully shown (no menu, no transition)
- `IsDialogOnScreen()`: true only while a dialog is on screen, so keys don't give way to one that already closed
- `ShowMenuScene(scene)`: opens a main-menu scene through the keyboard main menu when it knows the scene, otherwise through `SCENE_MANAGER`
- `AfterSceneShown(scene, fn, retries)`: runs `fn` once `scene` is shown, checking every 100 ms, 10 tries unless `retries` says otherwise
- `SelectGamepadInventoryTab(text)`: picks the gamepad inventory tab with that text; false when there's none
- `IsAddonActiveAndRunning(addonName)` / `IsLibraryAddonByName(am, addonName)`: add-on state queries
- `IsAddOnRunningState(isEnabled, state)`: true when `GetAddOnInfo`'s enabled flag and state mean add-on runs; out of date counts as running

</details>

<details>
<summary><b>Calls</b> (<code>CORE/Calls.lua</code>)</summary>

- `CallUntilError(key, fn, ...)`: calls `fn` and returns `true` plus its results; after a call for that key throws, later frames get `false` without calling it, and the error itself reaches the game's error handler
- `HasCallFailed(key)` / `ClearCallFailure(key)`: tells whether that key's call threw; lets it run again
- `CallEach(fns, count, a, b)` / `CallEachNextFrame(fns, count, a, b)`: calls `fns[1]` to `fns[count]` with `(a, b)` in order, now or from the next frame; when one throws, the error reaches the game's error handler and the rest run next frame

</details>

<details>
<summary><b>Error Capture</b> (<code>HELPERS/ErrorCapture.lua</code>)</summary>

- `HookErrorCapture(addonName, onCaptured)`: hooks Lua errors for one add-on
- `RecordCapturedBug(bugList, text, maxTracked)`: records a captured error, capped
- `ErrorKey(text)`: error text without its `<Locals>` block, so same error with different locals counts once
- `FormatCapturedBugBlocks(title, bugs)` / `FormatCapturedBugsSection(bugLines, promptText, noneCapturedText, describeInsteadText)`: formats captured errors for a bug report
- `BUG_REPORT_ERRORS_HEADER`: format string for captured errors heading, `title` then count

</details>

<details>
<summary><b>Format Helpers</b> (<code>UTILS/Format.lua</code>)</summary>

- `FormatVersionParen(version)` / `FormatVersionBare(version)` / `FormatVersionHistory(history, currentVersion, sep)`: version-string formatting
- `PickTickStep(span, steps, target)`: the first step in the list that leaves at most target ticks across span
- `StripColors(text, fallback)`: strips color markup from a string
- `NoteName(text)`: first six words of text without color codes, with "..." when longer
- `DecodeEntities(text)`: turns `&#39;` and `&#x27;` style entities into UTF-8 characters
- `NO_LIMIT_SIGN`: infinity sign (∞) shown where there is no limit
- `UnescapeName(name)`: removes backslash game puts before apostrophes in character names
- `ColorToHex(color)` / `Colorize(text, color)`: turns an `{r, g, b}` table into `RRGGBB`, or wraps text in that color
- `PickDiskUnit(usageMB)` / `FormatSizeMB(sizeMB, decimals, subMegabyteUnit)` / `FormatDiskUsageMB(usageMB, short)` / `FormatDiskUsageRangeMB(usedMB, capacityMB)` / `FormatMemoryMB(sizeMB)`: disk/memory-size formatting
- `FormatInstallDateLine(installedDate, todayStr)` / `GetTodayDateString()`: install-date formatting

</details>

<details>
<summary><b>Profile Store</b> (<code>UTILS/ProfileStore.lua</code>)</summary>

- `CreateProfileStore(opts)`: a saved-profile manager (create/switch/delete named settings profiles); opts.perCharacter keeps a separate active profile for each character while the profiles stay account-wide
- `DeepCopy(value)`: copies a table and every table inside it
- `CopyMap(source)` / `CopyList(source)`: shallow-copy helpers for saved tables
- `CaptureAddonEnabledState()`: snapshots which add-ons are currently enabled

</details>

<details>
<summary><b>Packed Tables</b> (<code>DATA/PackedTable.lua</code>)</summary>

- `CreatePackedTable(rows, parseRow)` / `CreatePackedConsoleTable(rows)` / `CreatePackedListTable(rows)` / `CreatePackedValueTable(rows)`: unpacks a compact static data table into a lookup table
- `GetPackedTableNames(packed)`: lists the keys of a packed table

</details>

<details>
<summary><b>Saved Records</b> (<code>UTILS/SavedRecords.lua</code>)</summary>

- `PackNumbers(list, scale)` / `UnpackNumbers(packed, scale)`: packs a list of numbers (or `false` gaps) into short text, several times smaller than the list, split into chunks under the 2,000 character SavedVariables limit; `scale` sets the decimals kept (10 keeps one)
- `RoundNumbers(t, decimals)`: rounds every number in a table and its subtables (default 2 decimals)
- `SplitSavedText(text, piece_bytes)` / `JoinSavedText(text)`: splits text into pieces short enough for SavedVariables without cutting a letter, and joins them back
- `HashText(text)`: returns 32-character hex hash of `text`, the one seals use; nil when `text` isn't a string
- `CreateSeal(opts)`: returns a sealer for finished results, or nil when `opts.salt` is missing or already taken; each salt can be claimed once per session, so create it while your add-on loads and keep it in a local
  - `opts.addon`: the add-on folder name; `Seal` then writes the add-on's build hash (or `"dev"` for a copy without one) to `record.seal_build` and seals it with the record, so a record keeps which release made it
  - `opts.skip`: top-level keys left out of the seal, such as a name the player may change; `opts.decimals` (default 2): `Seal` rounds every number to this many decimals first, and any number that is not exactly one of those values counts as edited, so even a change far smaller than the last decimal shows; `opts.verify(record)`: your own check that the numbers agree with each other, `false` means edited
  - `sealer.Seal(record)`: writes `record.seal`, 128-bit checksum of the record keyed by the salt, the add-on's build hash, the account and the server, plus `record.seal_v = 2`, `record.seal_account` and `record.seal_world`; it never replaces a seal that is already there. Records sealed before version 2 (64-bit `record.seal`, no `seal_v`) still check
  - `sealer.Check(record)`: returns `"sealed"`, `"changed"`, `"not_sealed"`, or `"other_player"` / `"other_server"` when the record is intact but was sealed by another account or on another server (named in `record.seal_account` and `record.seal_world`); records saved before seals existed return `"not_sealed"`, never `"changed"`
  - `sealer.PackText(text)` / `sealer.UnpackText(box)`: packs text, or `PackNumbers` chunks, into scrambled box `{ m, h, p }` safe for SavedVariables, compressed with LibCompression when it is loaded; seal the record holding the box and any edit inside it shows. `UnpackText` returns the text, or nil and `"needs_libcompression"`, `"damaged"` or `"not_packed"`
  - `IsPackedText(value)`: true for box made by `PackText`, false for plain text and `PackNumbers` chunks
  - The seal shows edits made to the saved file and the scrambling keeps packed numbers from being read or changed by hand; anyone who reads your code can still make a matching seal, so it is not proof

</details>

<details>
<summary><b>Kept Key Bindings</b> (<code>UTILS/KeptBinds.lua</code>)</summary>

- `GetSavedBindCounts()`: returns how many changed key bindings the game saves and the most it will save
- `KeepChangedBinds(store, filter)`: turns each changed binding on a rebindable action with no default key into a default made with `CreateDefaultActionBind`, records it in `store` and returns the kept and missed counts; the game stops saving a kept binding, so it no longer counts toward its limit. `filter(name, layer, category)` can limit the actions
- `ApplyKeptBinds(store)`: makes every binding in `store` a default again; call it at `EVENT_ADD_ON_LOADED`, then at `EVENT_PLAYER_ACTIVATED` for actions from add-ons that load later. A key another action now uses is dropped, never taken. Returns the applied and dropped counts
- `CountKeptBinds(store)`: returns how many bindings `store` keeps and how many of them are bound now
- `ForgetKeptBinds(store)`: empties `store` and returns how many it held; the keys stay bound until a reload
- `WatchKeptBinds(owner, get_store)` / `UnwatchKeptBinds(owner)`: follows Controls: a kept key rebound there is stored with its new key, and one unbound there is forgotten
- `RestoreKeptBinds(owner, get_store)`: binds every kept key again and returns how many; in combat it returns 0 and waits for combat to end
- `AllowBindsPastLimit(owner, is_on, note)`: lets Bind Key dialog in Controls accept key past saved-bindings cap while `is_on()` is true, and shows `note()` there; returns false where keyboard UI isn't supported
- PC keyboard bindings

</details>

<details>
<summary><b>Text Fitting</b> (<code>UI/FitText.lua</code>)</summary>

- `FitButtonText(button, opts)`: steps a button's font down until its text fits the button
- `FitButtonRow(container, buttons, opts)`: shrinks a row of buttons to fit its container, keybind labels together, and refits when the container resizes
- `FIT_FONTS` / `FIT_FONTS_GAMEPAD`: fonts fitting steps through, largest first, for keyboard and gamepad
- `WrapText(label, text, width, opts)`: returns the text broken into lines that fit `width` at the label's font, the line count, and whether a single word is still too wide; lists break between items (at `", "`) before words; colour codes don't count toward the width
- `FitLabelText(label, text, opts)`: sets a one-line label's text and steps its font down (`opts.font`, a `face|size|effect` string or a named font, down to `opts.minSize`, default 8) until it fits `opts.width` or the label's width; returns false when even the smallest size can't fit it
- `MeasureWrappedText(measure, text, room, box)` / `GetWidestLine(measure, text)`: the width and height text takes in a measuring label, wrapping only past room, and the width of its widest line
- `RaiseLabel(label, opts)`: draws a label above graph lines and markers (`opts.level`, default 20) and, unless `opts.backdrop` is false, puts a backing (`opts.color`) just under it; the label keeps its own draw layer unless `opts.layer` is given

</details>

<details>
<summary><b>Status Line</b> (<code>UI/StatusLine.lua</code>)</summary>

- `SettingsMenuEntries(controls, opts)`: turns LibAddonMenu-2.0 options table into context menu entries, so the same settings can sit in an add-on's own menu: checkboxes stay checkboxes, dropdowns open their choices with the current one green, multi-select dropdowns give `pick_many` entries with `options()`, `selectAll()` and `clearAll()`, sliders ask for a number (`opts.askText(spec)`, `opts.rangeText`) snapped to their step and range, buttons run, dangerous ones through `opts.confirm(id, title, body, onConfirm)`, submenus nest, greyed-out controls stay greyed out, color pickers open through `opts.pickColor(control, title)`, each entry carries its plain `name`, a setting with a default and a setter gets `reset()`, which returns true when it needs a reload, a control's `warning` and a reload note join its tooltip, `helpUrl` comes back as `help`, dropdown choices keep their `choicesTooltips` and follow `sort`, sliders show `decimals`, `opts.icons` turns icon pickers into a list of their icons, and descriptions are left out
- `CreateStatusLine(name, opts)`: a one-line text overlay at the top right of the screen (lower in gamepad mode, clear of the game's memory display); `line:Set(text)`, `line:Hide()`, `line:GetText()` (nil while hidden); `opts.font`, `opts.width`, `opts.padFont`, `opts.padWidth`, `opts.align`, `opts.offsetX` / `opts.offsetY`, `opts.consoleOffsetX` / `opts.consoleOffsetY`, `opts.point`, and `opts.relativeTo` (a control or its global name) with `opts.relativePoint` to place it under another control, such as `ZO_CompassFrame`; `opts.stack` (a group name, such as `"compass"`) with `opts.order` stacks lines from several add-ons one under another in that order instead of overlapping, and a hidden one gives its place to the next
- `CreateCompassLine(name, order)`: a centered status line under the compass, stacked by order
- `SetTextIfChanged(label, text)`: sets a label's text only when it differs from what this function last set, so text redrawn every frame or second makes no work when nothing changed

</details>

<details>
<summary><b>Memory Display</b> (<code>UI/MemoryDisplay.lua</code>)</summary>

- `SetMemoryDisplay(owner, on)`: shows Lua and add-on pool memory at the top right while any add-on asks for it ("Lua N MB Pool N MB"). On PC it is LibAPH's own label, updated every second; on console it turns on the game's add-on memory display, moves it to the top right and adds Lua, and puts it back as the player had it once no add-on wants it. Returns whether it is shown
- `IsMemoryDisplayShown()` / `GetMemoryDisplayText()`: whether it is shown, and its text right now

</details>

<details>
<summary><b>Game Settings</b> (<code>UTILS/GameSettings.lua</code>, <code>UTILS/Platform.lua</code>)</summary>

- `GetFpsCap()` / `SetFpsCap(fps)`: the frame-rate cap (nil when uncapped). SetFpsCap takes FPS_CAP_MIN to FPS_CAP_MAX (10 to 1000), or nil / "uncapped" to remove the cap, and returns false, "range" or false, "console" when it can't (PC only)
- `HoldGameSettings()` / `ReholdGameSettings(held)` / `ReleaseGameSettings(held)` / `GetHeldGameSettingNames(held)`: switches Limit Background FPS and Idle Power Reduction off for a measurement without saving the change, again after a reload, back afterwards, and names what was held (PC only)
- `CanChangeGameSettings()`: true when `SetSetting` isn't private, so game settings can be changed; false on console
- `CountRunningAddOns()`: { on, total, libs_on, libs_total }, counting enabled add-ons that are out of date as running

</details>

<details>
<summary><b>House Travel</b> (<code>UTILS/HouseTravel.lua</code>)</summary>

- `GetHouseDestinations()`: every house collectible as { house, outside, owned, zone, text }: inside and outside for houses you own, a preview for the others
- `PickHouseDestination(opts)`: a random destination, skipping opts.skipZones (a set of zone ids), opts.avoidZone and opts.avoidHouse; nil when none is left
- `RequestHouseJump(house, outside, opts)`: jumps after opts.delayMs (1000) and calls opts.onFailed() once when the jump fails, can't start from here, or no loading screen begins within opts.timeoutMs (20000); opts.isLive() lets the caller drop it quietly. Returns a handle with Cancel() and IsLive()
- `GetCurrentPlace()` / `IsInOwnedHouse()`: { zone, house } where you are, and whether it is a house you own

</details>

<details>
<summary><b>Map Marks</b> (<code>UTILS/MapMarks.lua</code>)</summary>

- `CreateMapMark(opts)`: returns a mark. opts.name is required and must be unique. opts.settings returns the saved table that holds map_mark_shape, map_mark_color and map_mark_pulse. opts.radius, opts.level and opts.min_size are optional
- `mark:ShowSpots(spots)`: draws around { x, z } spots on the current map, sets the waypoint on the nearest one and pans to it; false with no map or no spots
- `mark:ShowWaypoint(x, z)`: sets the waypoint and pans, with no shape
- `mark:Clear()` / `mark:IsShown()` / `mark:RestartPulse()`: removes the shape, says whether one is up, and restarts the animation after a setting changes
- `BuildMapMarkSettings(opts)`: LibAddonMenu-2.0 controls for Map mark, Map mark color and Animate the map mark, already translated. opts.settings and opts.mark are required, opts.defaults is optional
- `GetRainbowColor(now)`: r, g, b moving through the colors, from a time in milliseconds
- `PickMapMarkColor(name)`: the { r, g, b } for a color name, a random one for MAP_MARK_RANDOM or an unknown name, and nil for MAP_MARK_RAINBOW
- `MapSpotDistance(first_x, first_z, second_x, second_z)` / `FindNearestMapSpot(spots)`: distance between two map spots, and the spot nearest the player, or the first spot when the player isn't on this map
- `SetMapWaypoint(x, z)`: sets player waypoint at map spot `{ x, z }`, falling back to map ping when world spot is off; returns false only without `x` or `z`
- `MAP_MARK_COLORS` / `MAP_MARK_COLOR_NAMES` / `MAP_MARK_RANDOM` / `MAP_MARK_RAINBOW`: the 9 colors, their names in menu order, and the two special color values

</details>

<details>
<summary><b>Fast Travel</b> (<code>UTILS/FastTravel.lua</code>)</summary>

- `GetParentZone(zone)` / `IsSameZoneArea(first, second)`: a zone's parent, or itself, and whether two zones are the same, parent and child, or share a parent
- `ZoneLeadsTo(from_zone, to_zone)`: true for the same zone, parent and child, or when one zone's map sits inside the other's
- `GetFastTravelNodeZone(node)` / `IsFastTravelNodeUsable(node)` / `GetFastTravelNodeSpot(node)`: a node's zone id, whether you know it and can travel to it, and its map spot
- `FindNearestWayshrine(zone, x, z)`: the usable wayshrine in that zone area nearest the spot, and its squared distance
- `GetRecallBlock()`: nil when a recall can start, otherwise dead, campaign, cannot_leave or cooldown
- `OfferFastTravel(node, opts)`: opens the game's own house, wayshrine or recall dialog. opts.outside picks outside a house, opts.on_unusable(name) and opts.on_blocked(name, reason) report why nothing opened
- `FindWayIntoZone(zone, x, z, skip_players)`: the best way in: a wayshrine, then a friend, group member or guild member there (left out with skip_players), then a house or instance. Nodes return { kind, node, outside } and players { kind, who, name, guild }
- `GetMapPinIconName(path)` / `FindMapPins(wanted, unless_station)`: a pin icon's lower case file name, and the { x, z } spots of visible pins on the current map whose icon or tooltip line is in the wanted set, skipping pins with a line in unless_station; nil when none
- `GetMapIdForTile(tile)`: the map id whose art uses that tile name, cached after the first look
- `GetMapIdForZone(zone)`: the zone's map id, scanned from the map list when the game has none for it, such as The Scholarium; cached after the first look

</details>

<details>
<summary><b>Flash</b> (<code>UI/Flash.lua</code>)</summary>

- `FlashControl(control, label)`: puts a green backdrop behind the control and blinks the label for 4 seconds, in gold or label.aph_flash_color
- `StopFlash()` / `GetFlashingControl()` / `GetFlashingLabel()`: ends the flash and reports what's flashing
- `FlashAndFollow(find, label_of)`: flashes what find returns and moves the flash if the row is rebuilt while a list scrolls
- `SetFlashGuard(check)`: ends the flash as soon as check returns false, such as when its screen closes
- `WhenSettled(find, fn, retries, give_up)`: calls fn with the control once it's shown and has stopped moving, 40 tries by default
- `WaitUntil(ready, fn, retries)`: calls fn as soon as ready returns true, checking every 100 ms
- `GetRowLabel(control)`: a list row's label, by the names the game's rows use
- `FindListIndex(list, matches)` / `SelectInList(list, matches, label_of)`: finds an entry in a parametric list, and selects and flashes it
- `FlashListTarget(list, matches, label_of)`: flashes the selected row once the list settles
- `GetDataSource(data)`: the data behind a list entry, or the entry itself
- `FindScrollEntry(list, matches) / FindScrollControl(list, matches)`: the entry of a ZO_ScrollList that matches, and the row control showing it, nil when it isn't on screen
- `FlashScrollRow(list, matches, label_of)`: flashes a ZO_ScrollList row once it settles
- `SelectScrollRow(list, matches, label_of, retries, no_flash)`: waits for the entry to be listed, selects it, scrolls to it and flashes it unless no_flash, 30 tries by default
- `SelectWhenListed(list_of, matches, label_of, missing)`: the same for a list still filling up, calling missing if the entry never comes

</details>

<details>
<summary><b>Skill Jump</b> (<code>UTILS/SkillJump.lua</code>)</summary>

- `ShowSkill(skill_data, opts)` / `ShowSkillByAbility(ability, opts)`: opens the Skills screen on a skill and blinks it, on keyboard and controller. opts.check(line) can stop at the skill line
- `FindSkillRow(skill_data)` / `GetSkillRowLabel(control)` / `FlashSkillRow(skill_data)`: the pieces for the keyboard Skills window
- `SelectGamepadSkillLine(line)`: selects a skill line on the gamepad Skills screen
- `AimChampionCursor(star, done, tries_most)`: moves the gamepad Champion cursor onto a star and calls done

</details>

<details>
<summary><b>Quest Givers</b> (<code>UTILS/QuestGivers.lua</code>)</summary>

- `HasQuestGiverData()`: true when LibQuestData is installed and its tables are what this reads
- `FindQuestGivers(quest_ids, opts)`: reads LibQuestData when called and returns maps with the most quests first, each { tile, spots, quests }. opts.near joins close spots and opts.most caps spots per map, 4 by default. nil without LibQuestData or a match
- `PickQuestGiverMap(found, map_id)`: the entry for that map, or the first one

</details>

<details>
<summary><b>Crash Copy</b> (<code>UTILS/CrashCopy.lua</code>)</summary>

- `CreateCrashCopy(opts)`: keeps a copy of unfinished work in your SavedVariables so it survives a crash, a disconnect or the game disabling add-ons. opts.addonName, opts.store() returning the saved table, and opts.key naming the field ("crash_copy" by default); opts.active() says whether work is running, opts.expectedReload() marks your own planned reloads, opts.onCause(cause) runs when a logout, quit or reload is noted. copy:Keep(data), copy:Update() (stamps the time and add-on memory, and near the memory limit asks the game to save, once per 10 s), copy:SaveNow(), copy:Get(), copy:Reset(), copy:Clear(), and on the next load copy:Take() returns the data and why it was cut off
- `GetCrashReason(data, opts)`: { cause, short }: cause is logout, quit, reload, out_of_memory (opts.lowMemory: after the game's Low Add-On memory warning), likely_out_of_memory (the add-on pool was near its limit) or unknown; short is the few words to show ("logged out", "game closed", "reloaded", "out of memory", "cut off")

</details>

<details>
<summary><b>Graphs</b> (<code>UI/Graph.lua</code>)</summary>

- `CreateGraphCanvas(area, opts)`: pooled rectangles and text on a control, for graphs that redraw often: canvas:Begin(), canvas:Rect(kind, x, y, w, h, color), canvas:Text(kind, text, color), canvas:Line(plot, values, low, high, colorOf, thickness) (a stepped line with risers and a gap where a value is false), and canvas:Finish() hides whatever the redraw did not use. opts.levels sets the draw level per kind (text above everything), with opts.font() and opts.textColor
- `NiceGraphStep(range)` / `GraphTickStep(span, target, steps)` / `FormatClock(seconds)`: round axis steps, time-tick spacing for about target labels, and m:ss times

</details>

<details>
<summary><b>Scheduler</b> (<code>UTILS/Scheduler.lua</code>)</summary>

- `Schedule(name, step, opts)` / `RunOrSchedule(name, step, opts)`: spreads a function's work across frames within a time budget; jobs take turns, and each frame starts with the job after the last one that ran
- `opts`: `oncePerFrame`, `adaptive`, `background`, `join`, `resumeAfterError`, `onDone(job)`, `onError(err, job)`, `onCancel(job)`; callbacks run at the start of the next frame, and an error in a step or a callback reaches the game's error handler with its stack traceback, while the other jobs carry on next frame
- `join = true`: when a job with that name is already running, hands it back instead of restarting it, and its callbacks run when that job ends; a join without `oncePerFrame` or `background` lifts them from the running job
- `background = true`: runs only in budget the other jobs leave over, and still takes one step every 250 ms so it never stalls
- `resumeAfterError = true`: carries on next frame after an error in a step; the 4th error in a row ends the job, and `onError` gets the game's error text, traceback included
- `adaptive = true`: grows the frame budget 1 ms per smooth frame up to 12 ms, halves it on a dropped frame, steps it down while frames stay slower, and goes back to the normal budget when the last adaptive job ends (10 ms on console)
- `ScheduleLoop(name, items, body, opts)`: runs `body(i, value, job)` per item across frames, `opts.batch` items per step (1 by default)
- `SchedulePairs(name, map, body, opts)`: walks a hash table's keys across frames; takes the key list when it starts and skips keys removed since
- `ScheduleFor(name, first, last, body, opts)` / `ScheduleEach(name, list, body, opts)`: numeric loop and list loop across frames, as many items per step as the budget allows; `body(i, job)` or `body(i, value, job)`, `opts.by` sets the step, and returning `LibAPH.STOP` ends the loop
- `ScheduleWhile(name, condition, body, opts)`: runs `body(job)` across frames while `condition(job)` holds; `LibAPH.STOP` ends it
- `ScheduleSort(name, list, less, opts)`: stable merge sort across frames with one extra table the size of the list; the list is sorted in place once `onDone` runs, and mixed before then
- Loop clock: For, Each, While and Sort read the clock every few items, doubling the gap up to 64 while items stay quick and halving it when they slow; `opts.checkEvery` sets the first gap
- `ScheduleSequence(name, stages, opts)` / `job:Then(step or ms)`: runs stages one after another, each until it returns true; a number waits that many ms
- `job:Delay(ms)` / `job:Pause()` / `job:Resume()` / `job:IsPaused()` / `job:IsSleeping()`: holds a job without taking it out of the queue; held jobs keep no driver running
- `job:GetStats()`: steps, total ms, longest step ms, frames run, frames alive, age in ms
- `GetSchedulerStats()` / `ForEachScheduledJob(fn)`: last frame's budget, ms used, steps, job count, whether the adaptive budget is on, whether 32 or more jobs are queued, and the highest job count since load; visits every job
- `ScheduleWait(name, condition, onDone, opts)`: waits for a condition across frames before continuing
- `RunInitStages(name, stages)`: runs a list of init functions one per frame (staged add-on load)
- `InitOnFirstShow(sceneObject, fn)`: defers init until a scene is first shown
- `GetScheduledJob(name)` / `IsScheduled(name)` / `GetScheduledCount()`: scheduler-state queries
- `GetSchedulerBudgetMs()` / `SetSchedulerBudgetMs(ms)`: reads/sets the per-frame time budget; with Adaptive off, the player's Background work per frame value wins over it and over adaptive growth; it shrinks to what is left of the game's per-frame add-on CPU limit (1000 ms on console) and drops to 1 ms while the add-on memory pool is above 95% of its cap
- `StepTimeLeftMs()`: inside a scheduled step, how many ms the step may still use this frame; check it in data-sized loops and return `false` to carry on next frame
- `StepCleanup(passes, onDone, opts)` / `IsStepCleanupRunning()`: stepped garbage-collection job every add-on's cleanup routes through; `{ gentle = true }` takes one slice per frame, and any plain request joins it at full speed

</details>

<details>
<summary><b>Memory Cleanup</b> (<code>UTILS/MemoryCleanup.lua</code>)</summary>

- `RunCleanup(opts)`: runs one garbage collection with the Auto Lua Memory Cleaner methods: `opts.method` is `"automatic"` (default), `"background"`, `"aggressive"`, `"deep"` or `"vanilla"` (runs only with `opts.force`), `opts.source` names your add-on and `opts.onDone(result)` gets the result. A call while another add-on's cleanup is running joins it instead of cleaning twice. Returns `true, method` or `false, reason`
- `GetCleanupMethods()` / `PickCleanupMethod(force, reason)`: the method names, and what Automatic would pick right now
- `RegisterCleanupListener(name, fn)` / `UnregisterCleanupListener(name)`: calls `fn(result)` after every cleanup from any add-on; `result` has `source`, `method`, `picked`, `reason` (what the caller passed, such as `"lowmem"`) and `beforeLua`/`afterLua`/`freedLua`, `beforePool`/`afterPool`/`freedPool` in MB
- `IsCleanupRunning()` / `GetLastCleanup()` / `GetMemoryUsageMB()`: state queries; the last returns Lua and add-on pool MB
- `RegisterLowMemoryCallback(name, fn)` / `UnregisterLowMemoryCallback(name)`: console only (returns `false` on PC). Calls `fn(used, limit)` when the game shows its "Low Add-On memory: 70 MB/100 MB" warning, so your add-on can drop caches or call `StartLowMemoryRescue({ source = name })` before the game disables every add-on. LibAPH listens once for all add-ons
- `GetAddOnMemoryLimitMB()` / `IsAddOnMemoryLow(share)`: the add-on memory in use and its limit in MB (`nil` on PC, which has no limit), and whether it is at or above `share` of the limit (0.7 by default, where the game warns)
- `StartLowMemoryRescue(opts)` / `StopLowMemoryRescue(source)` / `IsLowMemoryRescueRunning(source)`: console only (returns `false, "no limit"` on PC). Your add-on starts it, usually from `RegisterLowMemoryCallback`; LibAPH never starts it by itself. It cleans in small steps every frame within the add-on CPU time the game leaves free (about 2 ms, up to 6 ms near the limit) until add-on memory is back under 65% of the limit, adds a Deep Clean at most every 5 seconds above 80% when the steps fall behind, and keeps going in combat. `opts.source` names your add-on, `opts.canRun()` returning `false` takes your add-on out of it, `opts.onPass(result)` gets each pass (the cleanup result fields, with `method` `"rescue"` or `"deep"` and `reason` `"lowmem"`) and `opts.onDone(reached, totals)` gets whether memory got back under 65% and `freedLua`, `freedPool`, `passes`, `deepCleans`, `tookMs`. A second add-on joins the running rescue instead of starting another. Returns `true, "started"`, `"joined"` or `"running"`, or `false, reason`
- `GetLowMemoryRescueLines(limit)`: where the game turns add-ons off (90%), where the rescue starts (70%), stops (65%) and adds Deep Cleans (80%), in MB
- `ReadLowAddOnMemoryWarning(message)`: `used, limit` when a UI error message is that warning, in any game language; `nil` for anything else

When Auto Lua Memory Cleaner is installed, every cleanup run through `RunCleanup` shows in its window, chat logs and announcements.

<details>
<summary>Show a full Memory Cleanup example</summary>

`/democlean` shows the status; `/democlean automatic`, `background`, `aggressive`, `deep` or `vanilla` runs that method. Every other add-on's cleanup shows in chat too.

```lua
local DemoCleanup = { name = "DemoCleanup" }
local LUA_LIMIT_MB = 300
local CHECK_EVERY_MS = 2000
local chat = LibAPH.CreateChatLogger("DemoCleanup", "00FFFF")

local function Describe(result)
	local how = result.picked and ("automatic, picked " .. result.picked) or result.method
	return string.format("%s by %s: Lua %.1f MB (-%.1f), pool %.1f MB (-%.1f)",
		how, result.source, result.afterLua, result.freedLua, result.afterPool, result.freedPool)
end

local function BusyChecks()
	return {
		{ reasonKey = "in combat", delayMs = 5000, check = function() return IsUnitInCombat("player") end },
		{ reasonKey = "dead", delayMs = 5000, check = function() return IsUnitDead("player") end },
		{ reasonKey = "crafting", delayMs = 3000, check = LibAPH.IsPlayerCrafting },
		{ reasonKey = "talking to an NPC", delayMs = 3000, check = LibAPH.IsPlayerInteracting },
		{ reasonKey = "travelling", delayMs = 3000, check = function() return DemoCleanup.teleport:IsTeleporting() end },
	}
end

function DemoCleanup.PickMethod(lua_mb)
	if LibAPH.IsPlayerInMenu() then return "deep" end
	if DemoCleanup.movement:IsMoving() then return "background" end
	if lua_mb >= LUA_LIMIT_MB * 1.5 then return "aggressive" end
	return "automatic"
end

function DemoCleanup.Run(method, force)
	local started, how = LibAPH.RunCleanup({
		method = method,
		source = DemoCleanup.name,
		force = force,
		onDone = function(result)
			DemoCleanup.saved.freedMB = DemoCleanup.saved.freedMB + result.freedLua
		end,
	})
	if not started and how == "vanilla" then
		chat:Print("Vanilla: nothing to clean yet, the game handles it.")
	elseif not started then
		chat:Print("Unknown method. Use one of: " .. table.concat(LibAPH.GetCleanupMethods(), ", "))
	elseif how == "joined" then
		chat:Print("Another add-on is already cleaning; joined it.")
	end
	return started
end

function DemoCleanup.Check()
	DemoCleanup.movement:Update()
	if GetGameTimeMilliseconds() < DemoCleanup.waitUntil or LibAPH.IsCleanupRunning() then return end
	local lua_mb = LibAPH.GetMemoryUsageMB()
	if lua_mb < LUA_LIMIT_MB then return end
	local busy, reason, delay_ms = LibAPH.CheckBusyReason(DemoCleanup.busy)
	if busy then
		DemoCleanup.waitReason = reason
		DemoCleanup.waitUntil = GetGameTimeMilliseconds() + delay_ms
		return
	end
	DemoCleanup.waitReason = nil
	DemoCleanup.Run(DemoCleanup.PickMethod(lua_mb))
end

function DemoCleanup.Status()
	local lua_mb, pool_mb = LibAPH.GetMemoryUsageMB()
	chat:Print(string.format("Lua %.1f MB, pool %.1f MB, freed this game session %.1f MB", lua_mb, pool_mb, DemoCleanup.saved.freedMB))
	chat:Print("Automatic would pick: " .. LibAPH.PickCleanupMethod(true))
	if DemoCleanup.waitReason then chat:Print("Waiting: " .. DemoCleanup.waitReason) end
	local last = LibAPH.GetLastCleanup()
	if last then chat:Print("Last cleanup: " .. Describe(last)) end
end

local function Init()
	DemoCleanup.saved = ZO_SavedVars:NewAccountWide("DemoCleanupSaved", 1, GetWorldName() or "Default", { freedMB = 0, clientStart = 0 })
	if not LibAPH.IsSameClientSession(DemoCleanup.saved.clientStart) then
		DemoCleanup.saved.freedMB = 0
		DemoCleanup.saved.clientStart = LibAPH.GetClientStartTime()
	end
	DemoCleanup.movement = LibAPH.CreateMovementTracker({ throttleMs = 500, threshold = 0.5 })
	DemoCleanup.teleport = LibAPH.CreateTeleportTracker({ staleMs = 5000 })
	DemoCleanup.busy = BusyChecks()
	DemoCleanup.waitUntil = 0

	LibAPH.RegisterCleanupListener(DemoCleanup.name, function(result)
		chat:Print(Describe(result))
	end)

	SLASH_COMMANDS["/democlean"] = function(args)
		local method = zo_strlower(zo_strtrim(args or ""))
		if method == "" then return DemoCleanup.Status() end
		DemoCleanup.Run(method, true)
	end

	LibAPH.RunWhenPlayerActivated(DemoCleanup.name .. "_Start", function()
		EVENT_MANAGER:RegisterForUpdate(DemoCleanup.name .. "_Watch", CHECK_EVERY_MS, DemoCleanup.Check)
	end)
end

EVENT_MANAGER:RegisterForEvent(DemoCleanup.name, EVENT_ADD_ON_LOADED, function(_, addon_name)
	if addon_name ~= DemoCleanup.name then return end
	EVENT_MANAGER:UnregisterForEvent(DemoCleanup.name, EVENT_ADD_ON_LOADED)
	Init()
end)
```

</details>

<details>
<summary>For add-on authors: the low-memory rescue on console</summary>

On console the game disables every add-on when add-on memory reaches about 90% of its limit. Register one callback at load. When the game warns, drop what your add-on can rebuild and start the shared rescue. Don't call `collectgarbage("collect")` yourself: when several add-ons each run a full collect on the same warning, their freezes stack. If another add-on (such as Auto Lua Memory Cleaner) already started the rescue, your call joins it, so there is still one rescue with one CPU budget.

Declare `## OptionalDependsOn: LibAPH` and keep the `LibAPH.RegisterLowMemoryCallback` check, so your add-on still loads without LibAPH or with an older version. On PC nothing happens, since PC has no add-on memory limit.

```lua
local DemoRescue = { name = "DemoRescue", cache = {} }

local function OnLowMemory(used, limit)
	ZO_ClearTable(DemoRescue.cache)
	LibAPH.StartLowMemoryRescue({
		source = DemoRescue.name,
		used = used,
		cap = limit,
		onDone = function(reached, totals)
			DemoRescue.chat:Print(string.format("Freed %.1f MB of add-on memory in %d passes", totals.freedPool, totals.passes))
		end,
	})
end

EVENT_MANAGER:RegisterForEvent(DemoRescue.name, EVENT_ADD_ON_LOADED, function(_, addon_name)
	if addon_name ~= DemoRescue.name then return end
	EVENT_MANAGER:UnregisterForEvent(DemoRescue.name, EVENT_ADD_ON_LOADED)
	if LibAPH and LibAPH.RegisterLowMemoryCallback then
		DemoRescue.chat = LibAPH.CreateChatLogger(DemoRescue.name, "00FFFF")
		LibAPH.RegisterLowMemoryCallback(DemoRescue.name, OnLowMemory)
	end
end)
```

Only clear data you can rebuild later, such as lookup tables, search indexes or tooltip caches, never saved variables. Clearing a table turns its contents into garbage, and the rescue frees it. Pass `canRun` to step out of the rescue while your add-on is busy; the rescue keeps going for the other add-ons.

</details>

</details>

<details>
<summary><b>Settings Helpers</b> (<code>HELPERS/Settings.lua</code>)</summary>

- `FormatSettingsSnapshot(settings, fields, onLabel, offLabel)`: formats a settings table for display (Client Info, etc.)
- `ResetToDefaults(settings, defaults, excludeKeys, postFn)`: the reset-to-defaults loop the Reset button calls
- `TintSettings(controls, sections)`: colours LAM controls in place and returns them: headers and submenus green, or `sections[title]`; buttons cyan, red when they warn first; description titles 9CD04C. Text that already has a colour stays as it is
- `TintConsoleSettings(lhas, settings, sections)`: same colours for LibHarvensAddonSettings settings: sections green, or `sections[label]`; buttons red when they carry a tooltip (warn-first buttons keep their warning there), cyan otherwise

</details>

> [!WARNING]
> **Console Testing Notes:** This addon was developed and tested on **PC / Steam Deck** *(using Force Console Flow for console testing)*.

## License

Copyright © 2026 @APHONlC. All rights reserved. See LICENSE.md

> [!NOTE]
> This add-on is not created by, affiliated with, or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.

For permissions or inquiries, contact @APHONlC on ESOUI.

## Credits

I would like to thank the following, for providing resources and their awesome projects:

- [ESOUI Wiki](https://wiki.esoui.com/Main_Page)
- [ESO Forums](https://forums.elderscrollsonline.com/en/discussion/689370/libharvensaddonsettings-to-libvotan-change-guide)
- [@sirinsidiator](https://github.com/esoui/esoui)
- [@Flat-Badger-1971](https://www.esoui.com/downloads/info4074-ESOluaAPIintellisenseforVisualStudioCode.html)
- [@sirinsidiator & @Seerah](https://www.esoui.com/downloads/info7.html) <sub>*(LibAddonMenu-2.0)*</sub>
- [@Harven & @votan](https://www.esoui.com/downloads/info584.html) <sub>*(LibHarvensAddonSettings)*</sub>
- [@SinusPi, @merlight, @Rhyono, @Dolgubon](https://www.esoui.com/downloads/info1624.html) <sub>*(Zgoo High Isle)*</sub>
- [@Baertram](https://www.esoui.com/downloads/info2601.html) <sub>*(Mer Torchbug - Fixed and Improved "Variable inspector/Scripts/Events/and more")*</sub>
- [@Baertram, @IceHeart, @Masteroshi430](https://www.esoui.com/downloads/info970-CirconiansTextureIt.html) <sub>*(Circonians TextureIt)*</sub>
- [@Sharlikran](https://www.esoui.com/downloads/info2625-LibQuestData.html) <sub>*(LibQuestData)*</sub> <sub>*(for its quest data)*</sub>

**Testers & Suggestions:**

<!-- TESTERS:START -->
- @phlupp89
- @Drakius192
- @AHB182
- @HeyIt'sAmber
<!-- TESTERS:END -->

**Check out my other addons/projects:**

- [Auto Lua Memory Cleaner](https://www.esoui.com/downloads/fileinfo.php?id=4388#info)
- [Permanent Memento](https://www.esoui.com/downloads/fileinfo.php?id=4116#info)
- [Tamriel Trade Center, HarvestMap, ESO-Hub, ESOUI Auto-Updater](https://www.esoui.com/downloads/fileinfo.php?id=3249#info) <sub>*(Linux, macOS, SteamDeck, & Windows)*</sub>
- [APH Search](https://www.esoui.com/downloads/fileinfo.php?id=4965#info)
- [APH-On Manager](https://www.esoui.com/downloads/fileinfo.php?id=4964#info)
- [APH Profiler](https://www.esoui.com/downloads/fileinfo.php?id=4963#info)
- [APH FPS Graph](https://www.esoui.com/downloads/fileinfo.php?id=4962#info)
- [APH CodeRunner](https://www.esoui.com/downloads/fileinfo.php?id=4961#info)
- [Character Bound Item Hider](https://www.esoui.com/downloads/fileinfo.php?id=4922#info)
- [One APH a Time](https://www.esoui.com/downloads/fileinfo.php?id=4923#info)
- [ALC Benchmark](https://www.esoui.com/downloads/fileinfo.php?id=4960#info)
- [LibAPH](https://www.esoui.com/downloads/fileinfo.php?id=4917#info)

If you like the addon and are considering donating, here's a link. Thank you!

[![Buy Me A Coffee](https://img.shields.io/badge/Support-Buy%20Me%20A%20Coffee-FFDD00?style=flat&logo=buy-me-a-coffee&logoColor=black)](https://buymeacoffee.com/aph0nlc)

### Bug Reports

If you encounter any issues, please submit a report [here](https://www.esoui.com/portal.php?id=360&a=listbugs)

For feature requests, please submit them [here](https://www.esoui.com/portal.php?id=360&a=listfeatures)
