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
[*] [b]Scheduler[/b] - spreads work across frames within a time budget, loops and sorting across frames, staged add-on init
[*] [b]Memory Cleanup[/b] - the Auto Lua Memory Cleaner cleanup methods for any add-on, shown in Auto Lua Memory Cleaner when it is installed, plus a console hook for the game's Low Add-On memory warning so any add-on can free memory before the game disables add-ons
[*] [b]Saved Records[/b] - packs long number lists for SavedVariables, rounds results and seals them so edits show
[*] [b]Build Hashes[/b] - /libaphhash shows the release build hash of every add-on that reports one, and the SHA-256 of each of its files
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

[SIZE="3"][COLOR="DarkOrchid"]API Reference[/COLOR][/SIZE]

[b]Window & Theme[/b] [COLOR="Gray"][i](UI/Window.lua, UI/Theme.lua, UI/Position.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]MakeWindowResizable(control, opts)[/color]: adds corner-drag resizing to a window
[*] [color=#00FFFF]CreateStatusWindow(opts)[/color]: builds a movable, resizable status window with the shared theme; [color=#00FFFF]win.libaph_gamepad_resizer[/color] resizes it with the left stick; [color=#00FFFF]win.libaph_set_background_opacity(alpha)[/color] fades its background from 0 to 1 and hides borders at 0
[*] [color=#00FFFF]CreateRowList(parent, opts)[/color]: builds a themed scroll list of rows
[*] [color=#00FFFF]CreateScrollListWindow(opts)[/color]: builds a full window wrapping a themed scroll list; controller support in gamepad mode and on console
[*] [color=#00FFFF]CreateCopyTextBox(opts)[/color]: builds a read-only, selectable copy-text box; esouiBugReport adds a Report Bug button to its footer.
[*] [color=#00FFFF]CreateCopyTextBox(opts)[/color] on console and in gamepad mode: button hints, sticks move and resize the box, Y opens Options; esouiBugReport and links add Report Bug and the add-on's links there. [COLOR="Gray"][i](Select All and Pastebin PC only)[/i][/COLOR]
[*] [color=#00FFFF]CreateCopyTextBox(opts)[/color]: esouiBugReport or qrCode adds QR Code button [COLOR="Gray"][i](Options entry with controller)[/i][/COLOR] that shows box's text as QR code and redraws it when text changes
[*] [color=#00FFFF]OpenPastebin(win)[/color] / [color=#00FFFF]ConfirmOpenPastebin(win)[/color]: opens [COLOR="Gray"][i](or confirms opening)[/i][/COLOR] external pastebin link; [color=#00FFFF]win[/color] steps aside in keyboard UI until the game's link confirm is answered
[*] [color=#00FFFF]OpenBugList(win)[/color] / [color=#00FFFF]ConfirmOpenBugList(win)[/color]: opens [COLOR="Gray"][i](or confirms opening)[/i][/COLOR] ESOUI bug list; [color=#00FFFF]win[/color] steps aside in keyboard UI until the game's link confirm is answered
[*] [color=#00FFFF]StepActiveSearch(direction)[/color]: cycles a search box's matches forward/backward
[*] [color=#00FFFF]AddButtonHoverEffects(control, baseColor)[/color]: adds the hover/press color states to a button
[*] [color=#00FFFF]AddGhostText(editBox, ghostText)[/color]: shows greyed-out placeholder text in an empty edit box
[*] [color=#00FFFF]HandleKeybindButtonKey(keybind)[/color] / [color=#00FFFF]RegisterKeybindDefaults(namespace, store, defaults, modifiers)[/color] / [color=#00FFFF]CreateKeybindLabelButton(parent, opts)[/color]: keybind-button handling and default-binding registration
[*] [color=#00FFFF]SetWindowActive(window, label, isActive, opts)[/color]: shows/hides a window based on whether it has anything to display
[*] [color=#00FFFF]AddFragmentToScenes(fragment, sceneNames)[/color] / [color=#00FFFF]RemoveFragmentFromScenes(fragment, sceneNames)[/color]: batch scene-fragment registration
[*] [color=#00FFFF]CreateCogwheelButton(parent, name, onClicked, tooltipText)[/color]: builds the settings-cogwheel button
[*] [color=#00FFFF]IsScrollableMenuAvailable()[/color] / [color=#00FFFF]ShowScrollableMenu(control, entries, opts)[/color] / [color=#00FFFF]CloseScrollableMenu()[/color] / [color=#00FFFF]RefreshScrollableMenu()[/color]: older names for context menu ([color=#00FFFF]ShowContextMenu[/color] / [color=#00FFFF]CloseContextMenu[/color] / [color=#00FFFF]RefreshContextMenu[/color])
[*] [color=#00FFFF]CreateToggleArrowButton(parent, name, onToggle, tooltipText)[/color] / [color=#00FFFF]SetToggleArrowOpen(button, open)[/color]: expand/collapse arrow control
[*] [color=#00FFFF]DockWindowBeside(win, other, gap, prefer)[/color]: anchors one window beside another
[*] [color=#00FFFF]PixelSize()[/color]: returns the current UI pixel scale
[*] [color=#00FFFF]AddPixelBorder(control, name, color)[/color]: adds one-pixel border
[*] [color=#00FFFF]ApplyPanelBackdrop(win, name, fill)[/color]: applies flat panel background
[*] [color=#00FFFF]CreateHeaderStrip(win, name, height)[/color]: builds the header strip
[*] [color=#00FFFF]CreateThemedCloseButton(win, name, onClick, right, top)[/color]: builds the close button
[*] [color=#00FFFF]StyleRowBackground(texture, index, is_section)[/color] / [color=#00FFFF]StyleScrollList(list, name)[/color]: row striping and scrollbar styling
[*] [color=#00FFFF]UseGreenSelection(combo)[/color]: colors a dropdown's selected entry green
[*] [color=#00FFFF]UseTextSelection(combo)[/color]: shows a dropdown's selected entries as colored text with no background.
[*] [color=#00FFFF]CreateStickyFragment(control, scenes)[/color]: keeps a window's own close state sticky across scene changes
[*] [color=#00FFFF]OpenGamepadSettings()[/color]: opens the Add-On Settings list on PC in gamepad mode.
[*] [color=#00FFFF]Add-On Settings list[/color]: Search all settings finds settings and panels by name across every panel and submenu, and results work in place; Y resets a setting to its LibAddonMenu-2.0 or LibHarvensAddonSettings default; multi-select dropdowns open a page with All, None and every choice, up to the most allowed; Recently changed lists the last ten settings you changed this week, kept per server, and changes them in place; Reset all to defaults resets the whole panel after a confirm and runs the panel's own reset; sliders take a typed number and show the add-on's decimals, format and unit; icon pickers list their icons; dropdown choices show their choicesTooltips and follow sort; warnings and reload notes sit in tooltips; About shows author, version and links, and X opens a setting's helpUrl; links ask first and show the address they open, as the keyboard menu does; panels registered before LibAPH loaded show their settings at once when LibAddonMenu-2.0 has GetOptionsTable, otherwise once opened in the keyboard menu; the left and right triggers jump 10 rows or to the next header, a D-pad tap moves one row and holding it keeps moving either way
[*] [color=#00FFFF]gamepadPreview(holder, width, pending)[/color]: a custom control's drawing for the Add-On Settings tooltip panel while its row is selected; it returns the height it used. LibAPH hides the holder's children before each call; pending is the highlighted, unsaved value in a slider or dropdown list, and nil on a tick. A custom control with gamepadPreview doesn't count as keyboard-only
[*] [color=#00FFFF]GetRecentSettings()[/color]: returns the last ten settings changed this week as { panel, name }, newest first, kept per server; changes in every add-on menu count.
[*] [color=#00FFFF]RememberSetting(panel, name)[/color]: adds a setting to that list, for an add-on menu of its own.
[*] [color=#00FFFF]SkipRecentSettingsPanel(name)[/color]: keeps panel's settings out of that list.
[*] [color=#00FFFF]GetSettingsSpot(kind, name)[/color] / [color=#00FFFF]SetSettingsSpot(kind, name, value)[/color]: reads and saves settings page's scroll spot, kept per server. kind is "keyboard", "pad" or "console"; nil clears it.
[*] [color=#00FFFF]GetLamSettingsPanels(retry)[/color]: returns LibAddonMenu-2.0 panels with options as { id, name, options, settings }, sorted by name; each setting is { control, name, path }. A panel that errors while it is read is left out, and retry runs next frame to build the list again; PC only.
[*] [color=#00FFFF]SkipLamSettingsPanel(id)[/color]: keeps LibAddonMenu-2.0 panel out of that list and out of Add-On Settings.
[*] [color=#00FFFF]CloseGamepadSettings()[/color]: closes Add-On Settings if it is open.
[*] [color=#00FFFF]RegisterLamOptions(lam, id, controls)[/color]: registers panel's options with LibAddonMenu-2.0 without gamepadOnly rows; Add-On Settings gets the full list.
[*] [color=#00FFFF]KeyboardControls(controls)[/color]: returns the list without gamepadOnly rows, submenus included; the same table when nothing is left out.
[*] [color=#00FFFF]gamepadOnly = true[/color] on an option: shows the row only in Add-On Settings. [COLOR="Gray"][i](needs RegisterLamOptions)[/i][/COLOR]
[*] [color=#00FFFF]noControlNeeded = true[/color] on an option: keeps setting with reference in Add-On Settings and Search all settings before LibAddonMenu-2.0 builds its control. Without it, such settings stay out until the panel has been opened in the keyboard menu; set it only when the setting's functions don't read that control.
[*] [color=#00FFFF]CreateWindowPosition(win, opts)[/color]: saves and restores a movable window's spot, resets it to a default, and runs the console right-stick move
[*] [color=#00FFFF]opts.resizer[/color]: optional; [color=#00FFFF]CreateGamepadResizer[/color] that resizes the window with the left stick while the right stick moves it
[*] [color=#00FFFF]opts.onMoving(win)[/color] / [color=#00FFFF]opts.watchMs[/color]: optional; runs every watchMs [COLOR="Gray"][i](default 50 ms)[/i][/COLOR] while the window is dragged with the mouse or moved with the right stick
[*] [color=#00FFFF]opts.onMoveStop(win)[/color] / [color=#00FFFF]opts.onMoveEnd(win)[/color]: optional; onMoveStop runs after the new spot is saved, onMoveEnd runs whenever a right-stick move ends, moved or not
[*] [color=#00FFFF]pos:WatchMove()[/color] / [color=#00FFFF]pos:StopWatch()[/color]: start or stop the onMoving loop by hand [COLOR="Gray"][i](WatchMove returns false without onMoving)[/i][/COLOR]
[*] [color=#00FFFF]GetScreenThirdAlign(control)[/color] / [color=#00FFFF]GetScreenThirdAlignAt(centerX, screenWidth)[/color]: returns TEXT_ALIGN_LEFT, TEXT_ALIGN_CENTER or TEXT_ALIGN_RIGHT for whichever third of the screen a control's center sits in, so text can hug the nearest edge
[*] [color=#00FFFF]IsPcGamepadUi()[/color]: true on PC in gamepad mode, false on keyboard and on console.
[*] [color=#00FFFF]UiModeStore(store, seed)[/color]: returns the table holding the current mode's settings: store on keyboard and console, store.gamepad_ui on PC in gamepad mode. seed lists keys copied from store the first time gamepad mode is used.
[*] [color=#00FFFF]UiModeValue(store, defaults, key, seed)[/color]: reads key for the current mode, falling back to defaults[key].
[*] [color=#00FFFF]CreateUiModeLayout(getStore, getDefaults, keys, seed)[/color]: returns table whose keys read and write per mode, other keys go to the store as before; seed = true starts gamepad mode from the keyboard values.
[*] [color=#00FFFF]WatchUiMode(fn)[/color]: runs fn(gamepad) when PC switches between keyboard and gamepad mode. [COLOR="Gray"][i](PC only)[/i][/COLOR]
[*] [color=#00FFFF]EnableUndoRedo(edit, opts)[/color]: keeps undo history for edit box, with typing grouped into steps; call :Undo() from your own button
[/LIST]
[/spoiler]

[b]QR Codes[/b] [COLOR="Gray"][i](UTILS/QRCode.lua, UI/QRWindow.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]ShowQRCode(opts)[/color] / [color=#00FFFF]UpdateQRCode(owner, text)[/color] / [color=#00FFFF]HideQRCode()[/color] / [color=#00FFFF]IsQRCodeShown()[/color]: shows opts.text as QR code in its own window under opts.title; opts.owner closes it with that window; long text splits into parts that Previous and Next, D-pad or LB and RB turn; B closes it
[*] [color=#00FFFF]NewQRCode(text, opts)[/color]: QR encoder [COLOR="Gray"][i](byte mode, level L, versions 1 to 40)[/i][/COLOR] that builds one step per code:Step() until code:IsDone(), then code:IsDark(x, y) reads modules; returns nil, "too long" when text doesn't fit opts.maxVersion
[*] [color=#00FFFF]EncodeQRCode(text, opts)[/color]: same code, built at once
[*] [color=#00FFFF]SplitQRCodeText(text, maxBytes)[/color]: splits text into equal parts that fit, at line break where it can, never inside character
[*] [color=#00FFFF]QRCodeCapacity(version)[/color] / [color=#00FFFF]QRCodeSize(version)[/color]: bytes that fit and modules per side
[/LIST]
[/spoiler]

[b]Console[/b] [COLOR="Gray"][i](UI/Gamepad.lua, UI/GamepadDialogs.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]CreateGamepadMover(target)[/color]: right-analog-stick window dragging
[*] [color=#00FFFF]CreateGamepadResizer(target, opts)[/color]: stick window resizing; opts take minWidth, minHeight, maxWidth, maxHeight, onResizing and onResizeStop, and [color=#00FFFF]onStick(x, y, speed, target)[/color] to use the stick for something else, such as text size. [color=#00FFFF]ToggleGamepadResize(enable, timeoutMs)[/color] sets how long it waits without input
[*] [color=#00FFFF]ForceControllerKeybindIcons()[/color]: forces controller-button icons instead of keyboard keys
[*] [color=#00FFFF]AskText(spec)[/color]: asks for text with the gamepad entry in gamepad mode and a keyboard dialog otherwise. spec takes id, title, body, prompt, initial, maxChars, onConfirm and onClosed
[*] [color=#00FFFF]ShowGamepadTextEntry(opts)[/color] / [color=#00FFFF]ShowGamepadPicker(opts)[/color]: console text entry and picker dialogs; allowEmpty = true lets A accept empty text entry
[*] [color=#00FFFF]opts.textType[/color]: optional; edit box text type, such as TEXT_TYPE_NUMERIC [COLOR="Gray"][i](default TEXT_TYPE_ALL)[/i][/COLOR]
[*] [color=#00FFFF]opts.onOptions(text)[/color]: optional; adds Y, which closes the box and passes on the typed text; [color=#00FFFF]opts.optionsText[/color] names the button [COLOR="Gray"][i](default Options)[/i][/COLOR]
[*] [color=#00FFFF]ShowGamepadOptions(opts)[/color]: gamepad list of ticks and choices under headers. Rows take header, text, hint and either checkbox with checked() and onToggle(now), or callback(index); a tick flips in place and the list keeps its row. Takes opts.title, opts.rows, opts.selected and opts.onCancel
[*] [color=#00FFFF]AttachGamepadListKeys(dialog)[/color] / [color=#00FFFF]DetachGamepadListKeys()[/color]: gives gamepad dialog's entryList left and right trigger jumps of 10 rows, stopping at headers, and held D-pad repeat both ways. Attach in OnShownCallback, detach in onHidingCallback; ShowGamepadOptions, ShowGamepadPicker and Add-On Settings already do
[*] [color=#00FFFF]GamepadListPress(key)[/color] / [color=#00FFFF]GamepadListRelease(key)[/color]: key handlers bound in UI/Bindings.xml for up, down, page_up and page_down. Return true only for trigger keys, so D-pad presses still reach the game's list
[/LIST]
[/spoiler]

[b]Controller Focus[/b] [COLOR="Gray"][i](UI/PadFocus.lua, UI/Bindings.xml)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]RegisterPadFocus(name, spec)[/color]: one shared controller layer for every add-on window. Returns a handle with [color=#00FFFF]:Request(auto)[/color], [color=#00FFFF]:Release(passOn)[/color], [color=#00FFFF]:IsFocused()[/color] and [color=#00FFFF]:Unregister()[/color]. [color=#00FFFF]spec.canFocus(auto)[/color] says whether the window can act, [color=#00FFFF]spec.onFocus()[/color] and [color=#00FFFF]spec.onBlur(reason)[/color] run when it gets or loses the buttons [COLOR="Gray"][i](reason is "taken" or "released")[/i][/COLOR], [color=#00FFFF]spec.buttons[button]()[/color] handles a press and returns true when it used it, and [color=#00FFFF]spec.release[button]()[/color] runs when that button comes up
[*] [color=#00FFFF]GetPadFocusOwner()[/color]: the name of the window that has the controller, or nil
[/LIST]

For add-on authors: the shared controller layer
[spoiler]
LibAPH has one controller layer that every add-on window can share. Only the window with focus gets the buttons: opening another add-on's window takes focus from yours, closing it hands focus back to the window used before, and a button the focused window doesn't use goes to the game. Dialogs always get their buttons, and a window that is hidden behind a menu lets the menu have them.

Register once with a name and a handler for each button your window uses: [color=#00FFFF]up[/color], [color=#00FFFF]down[/color], [color=#00FFFF]left[/color], [color=#00FFFF]right[/color], [color=#00FFFF]lb[/color], [color=#00FFFF]rb[/color], [color=#00FFFF]lt[/color], [color=#00FFFF]rt[/color], [color=#00FFFF]a[/color], [color=#00FFFF]x[/color], [color=#00FFFF]y[/color], [color=#00FFFF]ls[/color], [color=#00FFFF]rs[/color] or [color=#00FFFF]b[/color]. A handler returns true when it used the press. [color=#00FFFF]release[/color] handlers run when the button comes up, or at once if your window loses focus while it is held, so a hold never keeps running.

[color=#00FFFF]Request(false)[/color] takes focus, for when the player opens your window. [color=#00FFFF]Request(true)[/color] takes it only when no other window has it, for a window that takes control on its own [COLOR="Gray"][i](on console, for example)[/i][/COLOR]. [color=#00FFFF]Release(true)[/color] hands focus back to the window used before; call it when your window closes. [color=#00FFFF]canFocus[/color] must say false while your window can't act. Keep the [color=#00FFFF]LibAPH.RegisterPadFocus[/color] check [COLOR="Gray"][i](or your own layer as a fallback)[/i][/COLOR], so your add-on still works with an older version of LibAPH. [COLOR="Gray"][i](not recommended so please update to latest version)[/i][/COLOR]
[code]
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
[/code]
[/spoiler]
[/spoiler]

[b]Context Menu[/b] [COLOR="Gray"][i](UI/ContextMenu.lua, UI/InventoryMenu.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]ShowContextMenu(control, entries, opts)[/color] / [color=#00FFFF]CloseContextMenu()[/color] / [color=#00FFFF]CloseContextMenuLevel()[/color]: opens/closes the multi-level menu; it opens beside opts.window [COLOR="Gray"][i](or control)[/i][/COLOR]: on the side [COLOR="Gray"][i](below, above, left or right)[/i][/COLOR] where the whole menu fits and the screen is most open, else the roomier of below and above, then inside, with opts.gap, opts.belowGap and opts.aboveGap keeping room for hint bars
[*] [color=#00FFFF]PlaceContextMenuBeside(window, opts)[/color]: moves the open menu beside another window in the same order, with the same opts
[*] [color=#00FFFF]IsContextMenuOpen()[/color] / [color=#00FFFF]GetContextMenuDepth()[/color] / [color=#00FFFF]GetContextMenuRowCount(level)[/color] / [color=#00FFFF]GetContextMenuPlacement(level)[/color]: menu-state queries
[*] [color=#00FFFF]RefreshContextMenu()[/color]: rebuilds the currently open menu in place
[*] [color=#00FFFF]ContextMenuRowClicked(row)[/color] / [color=#00FFFF]ContextMenuRowEntered(row)[/color] / [color=#00FFFF]MoveContextMenuFocus(direction)[/color] / [color=#00FFFF]ActivateContextMenuFocus()[/color]: row interaction and console focus movement
[*] [color=#00FFFF]UseContextMenuForCombo(container, build, opts)[/color]: adapts a combo box to open through this context menu
[*] [color=#00FFFF]GroupedChoiceEntries(groups, opts)[/color] / [color=#00FFFF]ShowGroupedChoiceMenu(control, groups, opts)[/color]: a long list of choices split into one scrollable submenu per group [COLOR="Gray"][i](e.g. Default Categories / User Categories)[/i][/COLOR], with the current choice ticked and its group colored
[*] [color=#00FFFF]RegisterInventoryMenu(name, build)[/color]: adds entries to the game's right-click menu on inventory items; build(inventorySlot, add) runs while the game builds that menu, and add(text, callback) puts an entry in it through the game's own slot actions, so the menu is laid out once. Registering the same name again replaces its builder. [COLOR="Gray"][i](PC only)[/i][/COLOR]
[/LIST]
[/spoiler]

[b]Search Bar & Key Hints[/b] [COLOR="Gray"][i](UI/SearchBar.lua, UI/KeyHints.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]CreateSearchBar(opts)[/color]: a movable search bar that expands into a match palette, with a console route. [color=#00FFFF]opts.emptyHint(text, scope)[/color] returns a tooltip for a search that finds nothing. With a controller, Y in the search box opens Options: recent searches, [color=#00FFFF]opts.menuExtras[/color], Active scope and a tick for every [color=#00FFFF]opts.scopeToggles[/color] scope, grouped like the keyboard menu
[*] [color=#00FFFF]CreateKeyHints(parent, name, hints)[/color]: shows the game's key icons, drawn key caps, or controller button hints
[*] [color=#00FFFF]CreatePadHintBar(name, opts)[/color]: a controller hint bar under a window [COLOR="Gray"][i](above it when there's no room)[/i][/COLOR], one line per hint so the button icons never overlap, drawn just above the add-on's own windows [COLOR="Gray"][i](opts.parent, the owner and any opts.above controls or functions)[/i][/COLOR] on their tier and layer, and hidden while opts.parent is hidden; :Show(owner, parts) returns the room it takes below and above, :Hide(), :GetText(), :IsShown()
[/LIST]
[/spoiler]

[b]Status Icons[/b] [COLOR="Gray"][i](UI/StatusIcons.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]CreateStatusIconStrip(parentControl, selfHandled, slots, size)[/color]: builds a colored status-icon strip for a row
[*] [color=#00FFFF]UpdateStatusIconStrip(icons, anchorControl, statusIcons, growLeftward, offsetX, relativePoint)[/color]: repositions/refreshes an icon strip
[*] [color=#00FFFF]SetStatusIconFocused(icon, focused, focusScale)[/color]: highlights an icon on console focus
[/LIST]
[/spoiler]

[b]Module Manager[/b] [COLOR="Gray"][i](MODULES/ModuleManager.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]ToggleModuleDisabled(store, moduleFileFuncs, modKey, notifyFn, silent)[/color]: soft-disables/re-enables one module
[*] [color=#00FFFF]ApplyModuleDisableOverrides(store, moduleFileFuncs, modulesTable, nilOutFn, getFn)[/color]: nils out a disabled module's functions at load
[*] [color=#00FFFF]RegisterModuleLifecycle(modKey, hooks)[/color] / [color=#00FFFF]HasModuleLifecycle(modKey)[/color] / [color=#00FFFF]SyncModuleLifecycle(modulesTable, modKey, isDisabled)[/color]: onLoad/onUnload hooks for modules that can apply live
[*] [color=#00FFFF]StashFunc(modKey, fname, fn)[/color] / [color=#00FFFF]GetStashedFunc(modKey, fname)[/color]: keeps a disabled module's function retrievable without re-enabling it
[*] [color=#00FFFF]CallOptional(warnedTable, tag, unavailableNote, fn, label, ...)[/color]: calls a possibly-nil [COLOR="Gray"][i](module-disabled)[/i][/COLOR] function, warning once if it's missing
[*] [color=#00FFFF]BuildModuleFileList(moduleOrder, moduleFiles, getState, labels, sep)[/color] / [color=#00FFFF]FormatModuleFileLine(filename, state, labels)[/color]: builds the Client Info "Files" list
[*] [color=#00FFFF]BuildModuleLoadButton(opts)[/color]: builds the settings-menu unload/reload button for one module
[/LIST]
[/spoiler]

[b]Wizard[/b] [COLOR="Gray"][i](MODULES/Wizard.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]ScheduleWizardIfNeeded(isCompleted, runFn, delayMs)[/color]: runs the first-time setup wizard once, after a short delay
[*] [color=#00FFFF]AutoUnloadWizardModule(settings, toggleFn)[/color]: soft-disables the wizard module once it's been completed
[/LIST]
[/spoiler]

[b]Menu State[/b] [COLOR="Gray"][i](MENU/MenuState.lua, MENU/MenuRefresh.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]TrackSubmenuOpenState(savedTable, reference)[/color] / [color=#00FFFF]RestoreSubmenuOpenState(savedTable, reference)[/color] / [color=#00FFFF]PersistSubmenuOpenState(savedTable, reference)[/color]: remembers LAM2 submenu's open/closed state. [COLOR="Gray"][i](PC only)[/i][/COLOR]
[*] [color=#00FFFF]CreateMenuLabelRefresher(addonPrefix, panelGetter)[/color]: forces a settings panel's labels to redraw on language change
[/LIST]
[/spoiler]

[b]Messaging & Dialogs[/b] [COLOR="Gray"][i](HELPERS/Messaging.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]ShowDialogChained(dialogId, title, body, buttons, delayMs, onClosed, onShown)[/color]: shows one dialog after another in sequence; onShown(dialog, isGamepad) runs once it is on screen
[*] [color=#00FFFF]ShowDialogHidingWindows(windows, dialogId, title, body, buttons, delayMs, onClosed)[/color]: hides given windows while a dialog is up, restores them after, ref-counted across chained steps
[*] [color=#00FFFF]SafeCSA(enabled, title, body, lifespanMs)[/color]: shows a center-screen announcement only if the setting allows it
[*] [color=#00FFFF]CreateChatLogger(shortTag, colorHex)[/color]: builds a tagged, colored chat print function
[*] [color=#00FFFF]SendRawChatLine(msg)[/color]: prints a raw line to chat, working on console where CHAT_SYSTEM:AddMessage doesn't
[*] [color=#00FFFF]SetSlashCommandsShown(names, shown)[/color]: adds or removes slash commands and clears the chat autocomplete, so a command only exists while it can act
[*] [color=#00FFFF]IsSafeToReloadUI()[/color] / [color=#00FFFF]ReloadUIWhenSafe(namespace, opts)[/color]: defers a ReloadUI() until it's safe to do [COLOR="Gray"][i](not mid-combat, etc.)[/i][/COLOR]
[/LIST]
[/spoiler]

[b]Player State[/b] [COLOR="Gray"][i](HELPERS/PlayerState.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]IsPlayerCrafting()[/color] / [color=#00FFFF]IsPlayerInteracting()[/color] / [color=#00FFFF]IsPlayerInMenu()[/color]: quick busy-state checks
[*] [color=#00FFFF]CheckBusyReason(checks)[/color]: runs a list of busy checks and returns which one [COLOR="Gray"][i](if any)[/i][/COLOR] is true
[*] [color=#00FFFF]CreateMovementTracker(opts)[/color] / [color=#00FFFF]CreateTeleportTracker(opts)[/color]: tracks player movement/teleport state over time
[*] [color=#00FFFF]RunWhenPlayerActivated(namespace, fn)[/color]: defers a function until EVENT_PLAYER_ACTIVATED
[*] [color=#00FFFF]GetClientStartTime()[/color] / [color=#00FFFF]IsSameClientSession(recordedStart, toleranceSec)[/color]: detects whether the client has restarted since a saved timestamp
[/LIST]
[/spoiler]

[b]SavedVariables[/b] [COLOR="Gray"][i](HELPERS/SavedVariables.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]IsPrioritySaveSupported()[/color] / [color=#00FFFF]RequestPrioritySave(addonName)[/color] / [color=#00FFFF]RequestPrioritySaveForRunningAddons(onSaved)[/color]: forces an early SavedVariables write
[*] [color=#00FFFF]RequestThrottledPrioritySave(namespace, addonName, throttleMs, force)[/color] / [color=#00FFFF]RequestThrottledPrioritySaveSweep(namespace, throttleMs, force, onSaved)[/color]: same as above but rate-limited
[*] [color=#00FFFF]GetSavedVariablesDiskCapacityMB()[/color] / [color=#00FFFF]GetSavedVariablesDiskUsageMB(addonIndex)[/color] / [color=#00FFFF]GetTotalSavedVariablesDiskUsageMB()[/color] / [color=#00FFFF]GetUnusedSavedVariablesDiskUsageMB()[/color]: disk-usage reporting
[*] [color=#00FFFF]ClearUnusedSavedVariables()[/color] / [color=#00FFFF]DeleteSavedVariablesForAddon(addonIndex)[/color]: frees disk space from disabled/removed add-ons
[/LIST]
[/spoiler]

[b]Library & Self Version Checks[/b] [COLOR="Gray"][i](UTILS/LibraryVersion.lua, UTILS/SelfVersion.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]CheckLibraryVersion(addonName)[/color]: returns an optional library's installed version and whether it's enabled
[*] [color=#00FFFF]GetLibraryDriftColor(installedVer, tableVer)[/color] / [color=#00FFFF]FormatLibraryVersion(ver, enabled, requiredVer, formatters)[/color]: colors/formats a version for display
[*] [color=#00FFFF]BuildLibraryWarning(templates, fullName, shortName, ver, enabled, requiredVer, consequence)[/color] / [color=#00FFFF]BuildLibraryWarningFromData(...)[/color]: builds the missing/disabled/outdated-library warning text [COLOR="Gray"][i](dialog + CSA + chat)[/i][/COLOR]
[*] [color=#00FFFF]CheckSettingsLibraries(opts) / WarnOnceAboutLibraries(saved, alerts, print_alert) / ShowMissingLibraryWarning(opts)[/color]: builds the alerts for LibAddonMenu-2.0 and LibHarvensAddonSettings, prints them once per saved table, or shows them in one dialog
[*] [color=#00FFFF]CheckSelfVersion(store, currentVersion, opts)[/color]: detects if this add-on's own AddOnVersion changed since last load
[*] [color=#00FFFF]CheckAddonVersions(knownVersions, warnedTable, onMismatch)[/color]: compares known dependent add-ons' versions against a reference table
[/LIST]
[/spoiler]

[b]Bug Reporting[/b] [COLOR="Gray"][i](UTILS/BugReport.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]SetAddonMetadataProvider(provider)[/color]: registers how to fetch an add-on's own metadata for reports
[*] [color=#00FFFF]CreateAddonBugReporter(opts)[/color]: builds a ready-to-use /xxxbugreport popup for one add-on
[*] [color=#00FFFF]/libaphbugreport[/color]: opens LibAPH's own bug report popup
[*] [color=#00FFFF]GetLiveApiLine()[/color]: the current live API version, formatted
[*] [color=#00FFFF]BuildEnabledAddonsReport()[/color] / [color=#00FFFF]BuildEnvironmentReport()[/color]: lists every enabled add-on/library, one line each: - Name / Version <version> / AddOnVersion <number> / API <API versions> [COLOR="Gray"][i](current)[/i][/COLOR] / Build <first 16 hash characters>; Version and the API numbers come from GetManifest or the metadata provider and are left out when neither has them
[*] [color=#00FFFF]DefaultBugReportSections(hasErrors, sectionsOn)[/color] / [color=#00FFFF]BuildBugReportSections(opts)[/color] / [color=#00FFFF]BuildBugReportText(opts)[/color] / [color=#00FFFF]RenderBugReport(sections, enabled)[/color]: assembles the final report text
[*] [color=#00FFFF]BuildMemoryReport()[/color]: the Memory Usage section [COLOR="Gray"][i](Lua and add-on pool memory, plus the add-on memory limit where the game has one)[/i][/COLOR]; it starts off in the section dropdown unless the copy box gets sectionsOn = { memory = true }
[*] [color=#00FFFF]FitBugReportText(text)[/color]: trims a report to fit the SavedVariables character limit
[/LIST]
[/spoiler]

[b]Build Hashes[/b] [COLOR="Gray"][i](UTILS/Builds.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]/libaphhash[/color]: lists every add-on that reported a build, with its AddOnVersion and build hash; /libaphhash <add-on> adds the SHA-256 of each of its files
[*] [color=#00FFFF]SetBuild(addon, hash, files)[/color]: called once by an add-on's BuildHash.lua, which the release workflow writes into the zip; hash is the SHA-256 of files, the sha256sum-style list of every file the zip ships; a call without hash marks a development copy, and a second call for the same add-on is ignored
[*] [color=#00FFFF]GetBuild(addon)[/color]: returns the hash and the file list, false for a development copy, or nil when the add-on never called SetBuild
[*] [color=#00FFFF]SetManifest(addon, version, api)[/color]: called once by BuildHash.lua with the manifest's ## Version and ## APIVersion, which the game never hands Lua; a second call for the same add-on is ignored
[*] [color=#00FFFF]GetManifest(addon)[/color]: returns { displayVersion, apiVersion } from SetManifest, or nil when the add-on never called it
[*] [color=#00FFFF]ShortBuild(addon)[/color]: the first 16 characters of the hash, or the development copy text; bug reports add it to each add-on's line and to their first line
[*] [color=#00FFFF]BuildHashReport(filter)[/color] / [color=#00FFFF]ShowBuildHashes(filter)[/color]: the /libaphhash text, and the copy box that shows it
[/LIST]
[/spoiler]

[b]Links[/b] [COLOR="Gray"][i](UTILS/Links.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]OpenURL(url)[/color]: opens a link through the game's confirm dialog, on PC and console
[*] [color=#00FFFF]OpenLinkHidingWindows(windows, url)[/color]: opens link through the game's confirm dialog; in keyboard UI it hides given windows until the confirm is answered [COLOR="Gray"][i](click, focus back, browser closed, or 20 s at most)[/i][/COLOR], so it never opens behind them. Gamepad UI leaves windows as they are
[*] [color=#00FFFF]ConsoleLinkControls(header)[/color]: builds Links header and one button for each website, feedback, translation and donation link in a LAM panel header. [COLOR="Gray"][i](console only, empty elsewhere)[/i][/COLOR]
[*] [color=#00FFFF]AppendConsoleLinks(controls, header)[/color]: adds those buttons to the end of a controls table and returns the table
[*] [color=#00FFFF]ESOUI_BUG_REPORT_URL[/color]: ESOUI bug report page
[*] [color=#00FFFF]ESOUI_BUG_LIST_URL[/color]: ESOUI bug list
[/LIST]
[/spoiler]

[b]Dependency Registration[/b] [COLOR="Gray"][i](UTILS/DependencyRegistry.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]RegisterAddonDependencies(addonName, requiredLibs, optionalLibs)[/color]: declares an add-on's dependencies for the Client Info panel
[/LIST]
[/spoiler]

[b]Activity Triggers[/b] [COLOR="Gray"][i](HELPERS/ActivityTriggers.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]GetActivityTriggers()[/color] / [color=#00FFFF]GetActivityTriggerGroups()[/color] / [color=#00FFFF]GetActivityTriggersInGroup(group_id)[/color] / [color=#00FFFF]GetActivityTrigger(id)[/color]: reads the trigger table
[*] [color=#00FFFF]RegisterActivityTrigger(definition)[/color]: adds a new "is the player doing X" trigger
[*] [color=#00FFFF]IsActivityTriggerActive(id, context)[/color] / [color=#00FFFF]CountActiveActivityTriggers(ids, context)[/color]: evaluates triggers
[*] [color=#00FFFF]RegisterActivityTriggerWatcher(namespace, callback, delayMs)[/color] / [color=#00FFFF]UnregisterActivityTriggerWatcher(namespace)[/color]: watches for trigger state changes
[*] [color=#00FFFF]GetPlayerStatusIcon(playerStatus)[/color] / [color=#00FFFF]GetFriendList()[/color] / [color=#00FFFF]GetIgnoredList()[/color] / [color=#00FFFF]GetGroupDisplayNames()[/color] / [color=#00FFFF]GetLootWindowSeconds()[/color]: related player/social lookups
[/LIST]
[/spoiler]

[b]Add-on Manager Helpers[/b] [COLOR="Gray"][i](HELPERS/AddonManager.lua, UTILS/Platform.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]EnableRequiredDependencies(index, setEnabled, onEnabled)[/color] / [color=#00FFFF]EnableAddonWithDependencies(index, setEnabled, onEnabled)[/color]: enables an add-on along with its dependencies
[*] [color=#00FFFF]GetPlatformString()[/color] / [color=#00FFFF]GetPlatformServiceName()[/color]: platform and storefront detection
[*] [color=#00FFFF]GetKeybindMarkup(action)[/color]: the bound key for an action as inline icon markup, or an empty string when nothing is bound
[*] [color=#00FFFF]IsGamepadUI()[/color]: true on console and on PC in gamepad mode. It answers whether the game shows its gamepad screens, and IsConsoleUI answers what platform it is
[*] [color=#00FFFF]ByInputMode(keyboard, gamepad)[/color]: returns the first value with a mouse and keyboard and the second with gamepad screens. Ask when you draw, because a player can switch at any time with "Automatic Settings"
[*] [color=#00FFFF]GetBoldFontFace() / GetMediumFontFace()[/color]: the font face for the current mode, to build a face|size|effect string
[*] [color=#00FFFF]IsGameScreenShown()[/color]: true only while the base game scene is fully shown [COLOR="Gray"][i](no menu, no transition)[/i][/COLOR]
[*] [color=#00FFFF]IsDialogOnScreen()[/color]: true only while a dialog is on screen, so keys don't give way to one that already closed
[*] [color=#00FFFF]ShowMenuScene(scene)[/color]: opens a main-menu scene through the keyboard main menu when it knows the scene, otherwise through SCENE_MANAGER
[*] [color=#00FFFF]AfterSceneShown(scene, fn, retries)[/color]: runs fn once scene is shown, checking every 100 ms, 10 tries unless retries says otherwise
[*] [color=#00FFFF]SelectGamepadInventoryTab(text)[/color]: picks the gamepad inventory tab with that text; false when there's none
[*] [color=#00FFFF]IsAddonActiveAndRunning(addonName)[/color] / [color=#00FFFF]IsLibraryAddonByName(am, addonName)[/color]: add-on state queries
[/LIST]
[/spoiler]

[b]Calls[/b] [COLOR="Gray"][i](CORE/Calls.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]CallUntilError(key, fn, ...)[/color]: calls [color=#00FFFF]fn[/color] and returns [color=#00FFFF]true[/color] plus its results; after a call for that key throws, later frames get [color=#00FFFF]false[/color] without calling it, and the error itself reaches the game's error handler
[*] [color=#00FFFF]HasCallFailed(key)[/color] / [color=#00FFFF]ClearCallFailure(key)[/color]: tells whether that key's call threw; lets it run again
[*] [color=#00FFFF]CallEach(fns, count, a, b)[/color] / [color=#00FFFF]CallEachNextFrame(fns, count, a, b)[/color]: calls [color=#00FFFF]fns[1][/color] to [color=#00FFFF]fns[count][/color] with [color=#00FFFF](a, b)[/color] in order, now or from the next frame; when one throws, the error reaches the game's error handler and the rest run next frame
[/LIST]
[/spoiler]

[b]Error Capture[/b] [COLOR="Gray"][i](HELPERS/ErrorCapture.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]HookErrorCapture(addonName, onCaptured)[/color]: hooks Lua errors for one add-on
[*] [color=#00FFFF]RecordCapturedBug(bugList, text, maxTracked)[/color]: records a captured error, capped
[*] [color=#00FFFF]FormatCapturedBugBlocks(title, bugs)[/color] / [color=#00FFFF]FormatCapturedBugsSection(bugLines, promptText, noneCapturedText, describeInsteadText)[/color]: formats captured errors for a bug report
[/LIST]
[/spoiler]

[b]Format Helpers[/b] [COLOR="Gray"][i](UTILS/Format.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]FormatVersionParen(version)[/color] / [color=#00FFFF]FormatVersionBare(version)[/color] / [color=#00FFFF]FormatVersionHistory(history, currentVersion, sep)[/color]: version-string formatting
[*] [color=#00FFFF]PickTickStep(span, steps, target)[/color]: the first step in the list that leaves at most target ticks across span
[*] [color=#00FFFF]StripColors(text, fallback)[/color]: strips color markup from a string
[*] [color=#00FFFF]ColorToHex(color)[/color] / [color=#00FFFF]Colorize(text, color)[/color]: turns an {r, g, b} table into RRGGBB, or wraps text in that color
[*] [color=#00FFFF]PickDiskUnit(usageMB)[/color] / [color=#00FFFF]FormatSizeMB(sizeMB, decimals, subMegabyteUnit)[/color] / [color=#00FFFF]FormatDiskUsageMB(usageMB, short)[/color] / [color=#00FFFF]FormatDiskUsageRangeMB(usedMB, capacityMB)[/color] / [color=#00FFFF]FormatMemoryMB(sizeMB)[/color]: disk/memory-size formatting
[*] [color=#00FFFF]FormatInstallDateLine(installedDate, todayStr)[/color] / [color=#00FFFF]GetTodayDateString()[/color]: install-date formatting
[/LIST]
[/spoiler]

[b]Profile Store[/b] [COLOR="Gray"][i](UTILS/ProfileStore.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]CreateProfileStore(opts)[/color]: a saved-profile manager [COLOR="Gray"][i](create/switch/delete named settings profiles)[/i][/COLOR]; opts.perCharacter keeps a separate active profile for each character while the profiles stay account-wide
[*] [color=#00FFFF]DeepCopy(value)[/color]: copies a table and every table inside it
[*] [color=#00FFFF]CopyMap(source)[/color] / [color=#00FFFF]CopyList(source)[/color]: shallow-copy helpers for saved tables
[*] [color=#00FFFF]CaptureAddonEnabledState()[/color]: snapshots which add-ons are currently enabled
[/LIST]
[/spoiler]

[b]Packed Tables[/b] [COLOR="Gray"][i](DATA/PackedTable.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]CreatePackedTable(rows, parseRow)[/color] / [color=#00FFFF]CreatePackedConsoleTable(rows)[/color] / [color=#00FFFF]CreatePackedListTable(rows)[/color] / [color=#00FFFF]CreatePackedValueTable(rows)[/color]: unpacks a compact static data table into a lookup table
[*] [color=#00FFFF]GetPackedTableNames(packed)[/color]: lists the keys of a packed table
[/LIST]
[/spoiler]

[b]Saved Records[/b] [COLOR="Gray"][i](UTILS/SavedRecords.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]PackNumbers(list, scale)[/color] / [color=#00FFFF]UnpackNumbers(packed, scale)[/color]: packs a list of numbers [COLOR="Gray"][i](or false gaps)[/i][/COLOR] into short text, several times smaller than the list, split into chunks under the 2,000 character SavedVariables limit; scale sets the decimals kept [COLOR="Gray"][i](10 keeps one)[/i][/COLOR]
[*] [color=#00FFFF]RoundNumbers(t, decimals)[/color]: rounds every number in a table and its subtables [COLOR="Gray"][i](default 2 decimals)[/i][/COLOR]
[*] [color=#00FFFF]SplitSavedText(text, piece_bytes) / JoinSavedText(text)[/color]: splits text into pieces short enough for SavedVariables without cutting a letter, and joins them back
[*] [color=#00FFFF]HashText(text)[/color]: returns 32-character hex hash of text, the one seals use; nil when text isn't a string
[*] [color=#00FFFF]CreateSeal(opts)[/color]: returns a sealer for finished results, or nil when opts.salt is missing or already taken; each salt can be claimed once per session, so create it while your add-on loads and keep it in a local. opts.addon: the add-on folder name; Seal then writes the add-on's build hash [COLOR="Gray"][i](or "dev" for a copy without one)[/i][/COLOR] to record.seal_build and seals it with the record, so a record keeps which release made it; opts.skip: top-level keys left out of the seal, such as a name the player may change; opts.decimals [COLOR="Gray"][i](default 2)[/i][/COLOR]: Seal rounds every number to this many decimals first, and any number that is not exactly one of those values counts as edited, so even a change far smaller than the last decimal shows; opts.verify(record): your own check that the numbers agree with each other, false means edited
[*] [color=#00FFFF]sealer.Seal(record)[/color]: writes record.seal, 128-bit checksum of the record keyed by the salt, the add-on's build hash, the account and the server, plus record.seal_v = 2, record.seal_account and record.seal_world; it never replaces a seal that is already there. Records sealed before version 2 [COLOR="Gray"][i](64-bit record.seal, no seal_v)[/i][/COLOR] still check
[*] [color=#00FFFF]sealer.Check(record)[/color]: returns "sealed", "changed", "not_sealed", or "other_player" / "other_server" when the record is intact but was sealed by another account or on another server [COLOR="Gray"][i](named in record.seal_account and record.seal_world)[/i][/COLOR]; records saved before seals existed return "not_sealed", never "changed"
[*] [color=#00FFFF]sealer.PackText(text)[/color] / [color=#00FFFF]sealer.UnpackText(box)[/color]: packs text, or PackNumbers chunks, into scrambled box { m, h, p } safe for SavedVariables, compressed with LibCompression when it is loaded; seal the record holding the box and any edit inside it shows. UnpackText returns the text, or nil and "needs_libcompression", "damaged" or "not_packed"
[*] [color=#00FFFF]IsPackedText(value)[/color]: true for box made by PackText, false for plain text and PackNumbers chunks
[*] The seal shows edits made to the saved file and the scrambling keeps packed numbers from being read or changed by hand; anyone who reads your code can still make a matching seal, so it is not proof
[/LIST]
[/spoiler]

[b]Kept Key Bindings[/b] [COLOR="Gray"][i](UTILS/KeptBinds.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]GetSavedBindCounts()[/color]: returns how many changed key bindings the game saves and the most it will save
[*] [color=#00FFFF]KeepChangedBinds(store, filter)[/color]: turns each changed binding on a rebindable action with no default key into a default made with CreateDefaultActionBind, records it in store and returns the kept and missed counts; the game stops saving a kept binding, so it no longer counts toward its limit. filter(name, layer, category) can limit the actions
[*] [color=#00FFFF]ApplyKeptBinds(store)[/color]: makes every binding in store a default again; call it at EVENT_ADD_ON_LOADED, then at EVENT_PLAYER_ACTIVATED for actions from add-ons that load later. A key another action now uses is dropped, never taken. Returns the applied and dropped counts
[*] [color=#00FFFF]CountKeptBinds(store)[/color]: returns how many bindings store keeps and how many of them are bound now
[*] [color=#00FFFF]ForgetKeptBinds(store)[/color]: empties store and returns how many it held; the keys stay bound until a reload
[*] [color=#00FFFF]WatchKeptBinds(owner, get_store)[/color] / [color=#00FFFF]UnwatchKeptBinds(owner)[/color]: follows Controls: a kept key rebound there is stored with its new key, and one unbound there is forgotten
[*] PC keyboard bindings
[/LIST]
[/spoiler]

[b]Text Fitting[/b] [COLOR="Gray"][i](UI/FitText.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]FitButtonText(button, opts)[/color]: steps a button's font down until its text fits the button
[*] [color=#00FFFF]FitButtonRow(container, buttons, opts)[/color]: shrinks a row of buttons to fit its container, keybind labels together, and refits when the container resizes
[*] [color=#00FFFF]WrapText(label, text, width, opts)[/color]: returns the text broken into lines that fit width at the label's font, the line count, and whether a single word is still too wide; lists break between items [COLOR="Gray"][i](at ", ")[/i][/COLOR] before words; colour codes don't count toward the width
[*] [color=#00FFFF]FitLabelText(label, text, opts)[/color]: sets a one-line label's text and steps its font down [COLOR="Gray"][i](opts.font, a face|size|effect string or a named font, down to opts.minSize, default 8)[/i][/COLOR] until it fits opts.width or the label's width; returns false when even the smallest size can't fit it
[*] [color=#00FFFF]MeasureWrappedText(measure, text, room, box) / GetWidestLine(measure, text)[/color]: the width and height text takes in a measuring label, wrapping only past room, and the width of its widest line
[*] [color=#00FFFF]RaiseLabel(label, opts)[/color]: draws a label above graph lines and markers [COLOR="Gray"][i](opts.level, default 20)[/i][/COLOR] and, unless opts.backdrop is false, puts a backing [COLOR="Gray"][i](opts.color)[/i][/COLOR] just under it; the label keeps its own draw layer unless opts.layer is given
[/LIST]
[/spoiler]

[b]Status Line[/b] [COLOR="Gray"][i](UI/StatusLine.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]SettingsMenuEntries(controls, opts)[/color]: turns LibAddonMenu-2.0 options table into context menu entries, so the same settings can sit in an add-on's own menu: checkboxes stay checkboxes, dropdowns open their choices with the current one green, multi-select dropdowns give pick_many entries with options(), selectAll() and clearAll(), sliders ask for a number (opts.askText(spec), opts.rangeText) snapped to their step and range, buttons run, dangerous ones through opts.confirm(id, title, body, onConfirm), submenus nest, greyed-out controls stay greyed out, color pickers open through opts.pickColor(control, title), each entry carries its plain name, a setting with a default and a setter gets reset(), which returns true when it needs a reload, a control's warning and a reload note join its tooltip, helpUrl comes back as help, dropdown choices keep their choicesTooltips and follow sort, sliders show decimals, opts.icons turns icon pickers into a list of their icons, and descriptions are left out
[*] [color=#00FFFF]CreateStatusLine(name, opts)[/color]: a one-line text overlay at the top right of the screen [COLOR="Gray"][i](lower in gamepad mode, clear of the game's memory display)[/i][/COLOR]; line:Set(text), line:Hide(), line:GetText() [COLOR="Gray"][i](nil while hidden)[/i][/COLOR]; opts.font, opts.width, opts.padFont, opts.padWidth, opts.align, opts.offsetX / opts.offsetY, opts.consoleOffsetX / opts.consoleOffsetY, opts.point, and opts.relativeTo [COLOR="Gray"][i](a control or its global name)[/i][/COLOR] with opts.relativePoint to place it under another control, such as ZO_CompassFrame; opts.stack [COLOR="Gray"][i](a group name, such as "compass")[/i][/COLOR] with opts.order stacks lines from several add-ons one under another in that order instead of overlapping, and a hidden one gives its place to the next
[*] [color=#00FFFF]CreateCompassLine(name, order)[/color]: a centered status line under the compass, stacked by order
[*] [color=#00FFFF]SetTextIfChanged(label, text)[/color]: sets a label's text only when it differs from what this function last set, so text redrawn every frame or second makes no work when nothing changed
[/LIST]
[/spoiler]

[b]Memory Display[/b] [COLOR="Gray"][i](UI/MemoryDisplay.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]SetMemoryDisplay(owner, on)[/color]: shows Lua and add-on pool memory at the top right while any add-on asks for it [COLOR="Gray"][i]("Lua N MB Pool N MB")[/i][/COLOR]. On PC it is LibAPH's own label, updated every second; on console it turns on the game's add-on memory display, moves it to the top right and adds Lua, and puts it back as the player had it once no add-on wants it. Returns whether it is shown
[*] [color=#00FFFF]IsMemoryDisplayShown()[/color] / [color=#00FFFF]GetMemoryDisplayText()[/color]: whether it is shown, and its text right now
[/LIST]
[/spoiler]

[b]Game Settings[/b] [COLOR="Gray"][i](UTILS/GameSettings.lua, UTILS/Platform.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]GetFpsCap()[/color] / [color=#00FFFF]SetFpsCap(fps)[/color]: the frame-rate cap [COLOR="Gray"][i](nil when uncapped)[/i][/COLOR]. SetFpsCap takes FPS_CAP_MIN to FPS_CAP_MAX [COLOR="Gray"][i](10 to 1000)[/i][/COLOR], or nil / "uncapped" to remove the cap, and returns false, "range" or false, "console" when it can't [COLOR="Gray"][i](PC only)[/i][/COLOR]
[*] [color=#00FFFF]HoldGameSettings()[/color] / [color=#00FFFF]ReholdGameSettings(held)[/color] / [color=#00FFFF]ReleaseGameSettings(held)[/color] / [color=#00FFFF]GetHeldGameSettingNames(held)[/color]: switches Limit Background FPS and Idle Power Reduction off for a measurement without saving the change, again after a reload, back afterwards, and names what was held [COLOR="Gray"][i](PC only)[/i][/COLOR]
[*] [color=#00FFFF]CountRunningAddOns()[/color]: { on, total, libs_on, libs_total }, counting enabled add-ons that are out of date as running
[/LIST]
[/spoiler]

[b]House Travel[/b] [COLOR="Gray"][i](UTILS/HouseTravel.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]GetHouseDestinations()[/color]: every house collectible as { house, outside, owned, zone, text }: inside and outside for houses you own, a preview for the others
[*] [color=#00FFFF]PickHouseDestination(opts)[/color]: a random destination, skipping opts.skipZones [COLOR="Gray"][i](a set of zone ids)[/i][/COLOR], opts.avoidZone and opts.avoidHouse; nil when none is left
[*] [color=#00FFFF]RequestHouseJump(house, outside, opts)[/color]: jumps after opts.delayMs [COLOR="Gray"][i](1000)[/i][/COLOR] and calls opts.onFailed() once when the jump fails, can't start from here, or no loading screen begins within opts.timeoutMs [COLOR="Gray"][i](20000)[/i][/COLOR]; opts.isLive() lets the caller drop it quietly. Returns a handle with Cancel() and IsLive()
[*] [color=#00FFFF]GetCurrentPlace()[/color] / [color=#00FFFF]IsInOwnedHouse()[/color]: { zone, house } where you are, and whether it is a house you own
[/LIST]
[/spoiler]

[b]Map Marks[/b] [COLOR="Gray"][i](UTILS/MapMarks.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]CreateMapMark(opts)[/color]: returns a mark. opts.name is required and must be unique. opts.settings returns the saved table that holds map_mark_shape, map_mark_color and map_mark_pulse. opts.radius, opts.level and opts.min_size are optional
[*] [color=#00FFFF]mark:ShowSpots(spots)[/color]: draws around { x, z } spots on the current map, sets the waypoint on the nearest one and pans to it; false with no map or no spots
[*] [color=#00FFFF]mark:ShowWaypoint(x, z)[/color]: sets the waypoint and pans, with no shape
[*] [color=#00FFFF]mark:Clear() / mark:IsShown() / mark:RestartPulse()[/color]: removes the shape, says whether one is up, and restarts the animation after a setting changes
[*] [color=#00FFFF]BuildMapMarkSettings(opts)[/color]: LibAddonMenu-2.0 controls for Map mark, Map mark color and Animate the map mark, already translated. opts.settings and opts.mark are required, opts.defaults is optional
[*] [color=#00FFFF]GetRainbowColor(now)[/color]: r, g, b moving through the colors, from a time in milliseconds
[*] [color=#00FFFF]PickMapMarkColor(name)[/color]: the { r, g, b } for a color name, a random one for MAP_MARK_RANDOM or an unknown name, and nil for MAP_MARK_RAINBOW
[*] [color=#00FFFF]MapSpotDistance(first_x, first_z, second_x, second_z) / FindNearestMapSpot(spots)[/color]: distance between two map spots, and the spot nearest the player, or the first spot when the player isn't on this map
[*] [color=#00FFFF]MAP_MARK_COLORS / MAP_MARK_COLOR_NAMES / MAP_MARK_RANDOM / MAP_MARK_RAINBOW[/color]: the 9 colors, their names in menu order, and the two special color values
[/LIST]
[/spoiler]

[b]Fast Travel[/b] [COLOR="Gray"][i](UTILS/FastTravel.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]GetParentZone(zone) / IsSameZoneArea(first, second)[/color]: a zone's parent, or itself, and whether two zones are the same, parent and child, or share a parent
[*] [color=#00FFFF]ZoneLeadsTo(from_zone, to_zone)[/color]: true for the same zone, parent and child, or when one zone's map sits inside the other's
[*] [color=#00FFFF]GetFastTravelNodeZone(node) / IsFastTravelNodeUsable(node) / GetFastTravelNodeSpot(node)[/color]: a node's zone id, whether you know it and can travel to it, and its map spot
[*] [color=#00FFFF]FindNearestWayshrine(zone, x, z)[/color]: the usable wayshrine in that zone area nearest the spot, and its squared distance
[*] [color=#00FFFF]GetRecallBlock()[/color]: nil when a recall can start, otherwise dead, campaign, cannot_leave or cooldown
[*] [color=#00FFFF]OfferFastTravel(node, opts)[/color]: opens the game's own house, wayshrine or recall dialog. opts.outside picks outside a house, opts.on_unusable(name) and opts.on_blocked(name, reason) report why nothing opened
[*] [color=#00FFFF]FindWayIntoZone(zone, x, z, skip_players)[/color]: the best way in: a wayshrine, then a friend, group member or guild member there [COLOR="Gray"][i](left out with skip_players)[/i][/COLOR], then a house or instance. Nodes return { kind, node, outside } and players { kind, who, name, guild }
[*] [color=#00FFFF]GetMapPinIconName(path) / FindMapPins(wanted, unless_station)[/color]: a pin icon's lower case file name, and the { x, z } spots of visible pins on the current map whose icon or tooltip line is in the wanted set, skipping pins with a line in unless_station; nil when none
[*] [color=#00FFFF]GetMapIdForTile(tile)[/color]: the map id whose art uses that tile name, cached after the first look
[*] [color=#00FFFF]GetMapIdForZone(zone)[/color]: the zone's map id, scanned from the map list when the game has none for it, such as The Scholarium; cached after the first look
[/LIST]
[/spoiler]

[b]Flash[/b] [COLOR="Gray"][i](UI/Flash.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]FlashControl(control, label)[/color]: puts a green backdrop behind the control and blinks the label for 4 seconds, in gold or label.aph_flash_color
[*] [color=#00FFFF]StopFlash() / GetFlashingControl() / GetFlashingLabel()[/color]: ends the flash and reports what's flashing
[*] [color=#00FFFF]FlashAndFollow(find, label_of)[/color]: flashes what find returns and moves the flash if the row is rebuilt while a list scrolls
[*] [color=#00FFFF]SetFlashGuard(check)[/color]: ends the flash as soon as check returns false, such as when its screen closes
[*] [color=#00FFFF]WhenSettled(find, fn, retries, give_up)[/color]: calls fn with the control once it's shown and has stopped moving, 40 tries by default
[*] [color=#00FFFF]WaitUntil(ready, fn, retries)[/color]: calls fn as soon as ready returns true, checking every 100 ms
[*] [color=#00FFFF]GetRowLabel(control)[/color]: a list row's label, by the names the game's rows use
[*] [color=#00FFFF]FindListIndex(list, matches) / SelectInList(list, matches, label_of)[/color]: finds an entry in a parametric list, and selects and flashes it
[*] [color=#00FFFF]FlashListTarget(list, matches, label_of)[/color]: flashes the selected row once the list settles
[*] [color=#00FFFF]GetDataSource(data)[/color]: the data behind a list entry, or the entry itself
[*] [color=#00FFFF]FindScrollEntry(list, matches) / FindScrollControl(list, matches)[/color]: the entry of a ZO_ScrollList that matches, and the row control showing it, nil when it isn't on screen
[*] [color=#00FFFF]FlashScrollRow(list, matches, label_of)[/color]: flashes a ZO_ScrollList row once it settles
[*] [color=#00FFFF]SelectScrollRow(list, matches, label_of, retries, no_flash)[/color]: waits for the entry to be listed, selects it, scrolls to it and flashes it unless no_flash, 30 tries by default
[*] [color=#00FFFF]SelectWhenListed(list_of, matches, label_of, missing)[/color]: the same for a list still filling up, calling missing if the entry never comes
[/LIST]
[/spoiler]

[b]Skill Jump[/b] [COLOR="Gray"][i](UTILS/SkillJump.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]ShowSkill(skill_data, opts) / ShowSkillByAbility(ability, opts)[/color]: opens the Skills screen on a skill and blinks it, on keyboard and controller. opts.check(line) can stop at the skill line
[*] [color=#00FFFF]FindSkillRow(skill_data) / GetSkillRowLabel(control) / FlashSkillRow(skill_data)[/color]: the pieces for the keyboard Skills window
[*] [color=#00FFFF]SelectGamepadSkillLine(line)[/color]: selects a skill line on the gamepad Skills screen
[*] [color=#00FFFF]AimChampionCursor(star, done, tries_most)[/color]: moves the gamepad Champion cursor onto a star and calls done
[/LIST]
[/spoiler]

[b]Quest Givers[/b] [COLOR="Gray"][i](UTILS/QuestGivers.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]HasQuestGiverData()[/color]: true when LibQuestData is installed and its tables are what this reads
[*] [color=#00FFFF]FindQuestGivers(quest_ids, opts)[/color]: reads LibQuestData when called and returns maps with the most quests first, each { tile, spots, quests }. opts.near joins close spots and opts.most caps spots per map, 4 by default. nil without LibQuestData or a match
[*] [color=#00FFFF]PickQuestGiverMap(found, map_id)[/color]: the entry for that map, or the first one
[/LIST]
[/spoiler]

[b]Crash Copy[/b] [COLOR="Gray"][i](UTILS/CrashCopy.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]CreateCrashCopy(opts)[/color]: keeps a copy of unfinished work in your SavedVariables so it survives a crash, a disconnect or the game disabling add-ons. opts.addonName, opts.store() returning the saved table, and opts.key naming the field [COLOR="Gray"][i]("crash_copy" by default)[/i][/COLOR]; opts.active() says whether work is running, opts.expectedReload() marks your own planned reloads, opts.onCause(cause) runs when a logout, quit or reload is noted. copy:Keep(data), copy:Update() [COLOR="Gray"][i](stamps the time and add-on memory, and near the memory limit asks the game to save, once per 10 s)[/i][/COLOR], copy:SaveNow(), copy:Get(), copy:Reset(), copy:Clear(), and on the next load copy:Take() returns the data and why it was cut off
[*] [color=#00FFFF]GetCrashReason(data, opts)[/color]: { cause, short }: cause is logout, quit, reload, out_of_memory [COLOR="Gray"][i](opts.lowMemory: after the game's Low Add-On memory warning)[/i][/COLOR], likely_out_of_memory [COLOR="Gray"][i](the add-on pool was near its limit)[/i][/COLOR] or unknown; short is the few words to show [COLOR="Gray"][i]("logged out", "game closed", "reloaded", "out of memory", "cut off")[/i][/COLOR]
[/LIST]
[/spoiler]

[b]Graphs[/b] [COLOR="Gray"][i](UI/Graph.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]CreateGraphCanvas(area, opts)[/color]: pooled rectangles and text on a control, for graphs that redraw often: canvas:Begin(), canvas:Rect(kind, x, y, w, h, color), canvas:Text(kind, text, color), canvas:Line(plot, values, low, high, colorOf, thickness) [COLOR="Gray"][i](a stepped line with risers and a gap where a value is false)[/i][/COLOR], and canvas:Finish() hides whatever the redraw did not use. opts.levels sets the draw level per kind [COLOR="Gray"][i](text above everything)[/i][/COLOR], with opts.font() and opts.textColor
[*] [color=#00FFFF]NiceGraphStep(range)[/color] / [color=#00FFFF]GraphTickStep(span, target, steps)[/color] / [color=#00FFFF]FormatClock(seconds)[/color]: round axis steps, time-tick spacing for about target labels, and m:ss times
[/LIST]
[/spoiler]

[b]Scheduler[/b] [COLOR="Gray"][i](UTILS/Scheduler.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]Schedule(name, step, opts)[/color] / [color=#00FFFF]RunOrSchedule(name, step, opts)[/color]: spreads a function's work across frames within a time budget; jobs take turns, and each frame starts with the job after the last one that ran
[*] [color=#00FFFF]opts[/color]: [color=#00FFFF]oncePerFrame[/color], [color=#00FFFF]adaptive[/color], [color=#00FFFF]background[/color], [color=#00FFFF]join[/color], [color=#00FFFF]resumeAfterError[/color], [color=#00FFFF]onDone(job)[/color], [color=#00FFFF]onError(err, job)[/color], [color=#00FFFF]onCancel(job)[/color]; callbacks run at the start of the next frame, and an error in a step or a callback reaches the game's error handler with its stack traceback, while the other jobs carry on next frame
[*] [color=#00FFFF]join = true[/color]: when a job with that name is already running, hands it back instead of restarting it, and its callbacks run when that job ends; a join without [color=#00FFFF]oncePerFrame[/color] or [color=#00FFFF]background[/color] lifts them from the running job
[*] [color=#00FFFF]background = true[/color]: runs only in budget the other jobs leave over, and still takes one step every 250 ms so it never stalls
[*] [color=#00FFFF]resumeAfterError = true[/color]: carries on next frame after an error in a step; the 4th error in a row ends the job, and [color=#00FFFF]onError[/color] gets the game's error text, traceback included
[*] [color=#00FFFF]adaptive = true[/color]: grows the frame budget 1 ms per smooth frame up to 12 ms, halves it on a dropped frame, steps it down while frames stay slower, and goes back to the normal budget when the last adaptive job ends [COLOR="Gray"][i](10 ms on console)[/i][/COLOR]
[*] [color=#00FFFF]ScheduleLoop(name, items, body, opts)[/color]: runs [color=#00FFFF]body(i, value, job)[/color] per item across frames, [color=#00FFFF]opts.batch[/color] items per step [COLOR="Gray"][i](1 by default)[/i][/COLOR]
[*] [color=#00FFFF]SchedulePairs(name, map, body, opts)[/color]: walks a hash table's keys across frames; takes the key list when it starts and skips keys removed since
[*] [color=#00FFFF]ScheduleFor(name, first, last, body, opts)[/color] / [color=#00FFFF]ScheduleEach(name, list, body, opts)[/color]: numeric loop and list loop across frames, as many items per step as the budget allows; [color=#00FFFF]body(i, job)[/color] or [color=#00FFFF]body(i, value, job)[/color], [color=#00FFFF]opts.by[/color] sets the step, and returning [color=#00FFFF]LibAPH.STOP[/color] ends the loop
[*] [color=#00FFFF]ScheduleWhile(name, condition, body, opts)[/color]: runs [color=#00FFFF]body(job)[/color] across frames while [color=#00FFFF]condition(job)[/color] holds; [color=#00FFFF]LibAPH.STOP[/color] ends it
[*] [color=#00FFFF]ScheduleSort(name, list, less, opts)[/color]: stable merge sort across frames with one extra table the size of the list; the list is sorted in place once [color=#00FFFF]onDone[/color] runs, and mixed before then
[*] Loop clock: For, Each, While and Sort read the clock every few items, doubling the gap up to 64 while items stay quick and halving it when they slow; [color=#00FFFF]opts.checkEvery[/color] sets the first gap
[*] [color=#00FFFF]ScheduleSequence(name, stages, opts)[/color] / [color=#00FFFF]job:Then(step or ms)[/color]: runs stages one after another, each until it returns true; a number waits that many ms
[*] [color=#00FFFF]job:Delay(ms)[/color] / [color=#00FFFF]job:Pause()[/color] / [color=#00FFFF]job:Resume()[/color] / [color=#00FFFF]job:IsPaused()[/color] / [color=#00FFFF]job:IsSleeping()[/color]: holds a job without taking it out of the queue; held jobs keep no driver running
[*] [color=#00FFFF]job:GetStats()[/color]: steps, total ms, longest step ms, frames run, frames alive, age in ms
[*] [color=#00FFFF]GetSchedulerStats()[/color] / [color=#00FFFF]ForEachScheduledJob(fn)[/color]: last frame's budget, ms used, steps, job count, whether the adaptive budget is on, whether 32 or more jobs are queued, and the highest job count since load; visits every job
[*] [color=#00FFFF]ScheduleWait(name, condition, onDone, opts)[/color]: waits for a condition across frames before continuing
[*] [color=#00FFFF]RunInitStages(name, stages)[/color]: runs a list of init functions one per frame [COLOR="Gray"][i](staged add-on load)[/i][/COLOR]
[*] [color=#00FFFF]InitOnFirstShow(sceneObject, fn)[/color]: defers init until a scene is first shown
[*] [color=#00FFFF]GetScheduledJob(name)[/color] / [color=#00FFFF]IsScheduled(name)[/color] / [color=#00FFFF]GetScheduledCount()[/color]: scheduler-state queries
[*] [color=#00FFFF]GetSchedulerBudgetMs()[/color] / [color=#00FFFF]SetSchedulerBudgetMs(ms)[/color]: reads/sets the per-frame time budget; with Adaptive off, the player's Background work per frame value wins over it and over adaptive growth; it shrinks to what is left of the game's per-frame add-on CPU limit [COLOR="Gray"][i](1000 ms on console)[/i][/COLOR] and drops to 1 ms while the add-on memory pool is above 95% of its cap
[*] [color=#00FFFF]StepTimeLeftMs()[/color]: inside a scheduled step, how many ms the step may still use this frame; check it in data-sized loops and return false to carry on next frame
[*] [color=#00FFFF]StepCleanup(passes, onDone, opts)[/color] / [color=#00FFFF]IsStepCleanupRunning()[/color]: stepped garbage-collection job every add-on's cleanup routes through; [color=#00FFFF]{ gentle = true }[/color] takes one slice per frame, and any plain request joins it at full speed
[/LIST]
[/spoiler]

[b]Memory Cleanup[/b] [COLOR="Gray"][i](UTILS/MemoryCleanup.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]RunCleanup(opts)[/color]: runs one garbage collection with the Auto Lua Memory Cleaner methods: opts.method is "automatic" [COLOR="Gray"][i](default)[/i][/COLOR], "background", "aggressive", "deep" or "vanilla" [COLOR="Gray"][i](runs only with opts.force)[/i][/COLOR], opts.source names your add-on and [color=#00FFFF]opts.onDone(result)[/color] gets the result. A call while another add-on's cleanup is running joins it instead of cleaning twice. Returns true, method or false, reason
[*] [color=#00FFFF]GetCleanupMethods()[/color] / [color=#00FFFF]PickCleanupMethod(force, reason)[/color]: the method names, and what Automatic would pick right now
[*] [color=#00FFFF]RegisterCleanupListener(name, fn)[/color] / [color=#00FFFF]UnregisterCleanupListener(name)[/color]: calls [color=#00FFFF]fn(result)[/color] after every cleanup from any add-on; result has source, method, picked, reason [COLOR="Gray"][i](what the caller passed, such as "lowmem")[/i][/COLOR] and beforeLua/afterLua/freedLua, beforePool/afterPool/freedPool in MB
[*] [color=#00FFFF]IsCleanupRunning()[/color] / [color=#00FFFF]GetLastCleanup()[/color] / [color=#00FFFF]GetMemoryUsageMB()[/color]: state queries; the last returns Lua and add-on pool MB
[*] [color=#00FFFF]RegisterLowMemoryCallback(name, fn)[/color] / [color=#00FFFF]UnregisterLowMemoryCallback(name)[/color]: console only [COLOR="Gray"][i](returns false on PC)[/i][/COLOR]. Calls [color=#00FFFF]fn(used, limit)[/color] when the game shows its "Low Add-On memory: 70 MB/100 MB" warning, so your add-on can drop caches or call [color=#00FFFF]StartLowMemoryRescue({ source = name })[/color] before the game disables every add-on. LibAPH listens once for all add-ons
[*] [color=#00FFFF]GetAddOnMemoryLimitMB()[/color] / [color=#00FFFF]IsAddOnMemoryLow(share)[/color]: the add-on memory in use and its limit in MB [COLOR="Gray"][i](nil on PC, which has no limit)[/i][/COLOR], and whether it is at or above share of the limit [COLOR="Gray"][i](0.7 by default, where the game warns)[/i][/COLOR]
[*] [color=#00FFFF]StartLowMemoryRescue(opts)[/color] / [color=#00FFFF]StopLowMemoryRescue(source)[/color] / [color=#00FFFF]IsLowMemoryRescueRunning(source)[/color]: console only [COLOR="Gray"][i](returns false, "no limit" on PC)[/i][/COLOR]. Your add-on starts it, usually from [color=#00FFFF]RegisterLowMemoryCallback[/color]; LibAPH never starts it by itself. It cleans in small steps every frame within the add-on CPU time the game leaves free [COLOR="Gray"][i](about 2 ms, up to 6 ms near the limit)[/i][/COLOR] until add-on memory is back under 65% of the limit, adds a Deep Clean at most every 5 seconds above 80% when the steps fall behind, and keeps going in combat. opts.source names your add-on, [color=#00FFFF]opts.canRun()[/color] returning false takes your add-on out of it, [color=#00FFFF]opts.onPass(result)[/color] gets each pass [COLOR="Gray"][i](the cleanup result fields, with method "rescue" or "deep" and reason "lowmem")[/i][/COLOR] and [color=#00FFFF]opts.onDone(reached, totals)[/color] gets whether memory got back under 65% and freedLua, freedPool, passes, deepCleans, tookMs. A second add-on joins the running rescue instead of starting another. Returns true, "started", "joined" or "running", or false, reason
[*] [color=#00FFFF]GetLowMemoryRescueLines(limit)[/color]: where the game turns add-ons off [COLOR="Gray"][i](90%)[/i][/COLOR], where the rescue starts [COLOR="Gray"][i](70%)[/i][/COLOR], stops [COLOR="Gray"][i](65%)[/i][/COLOR] and adds Deep Cleans [COLOR="Gray"][i](80%)[/i][/COLOR], in MB
[*] [color=#00FFFF]ReadLowAddOnMemoryWarning(message)[/color]: used, limit when a UI error message is that warning, in any game language; nil for anything else
[/LIST]
When Auto Lua Memory Cleaner is installed, every cleanup run through [color=#00FFFF]RunCleanup[/color] shows in its window, chat logs and announcements.

For add-on authors: the low-memory rescue on console
[spoiler]
On console the game disables every add-on when add-on memory reaches about 90% of its limit. Register one callback at load. When the game warns, drop what your add-on can rebuild and start the shared rescue. Don't call [color=#00FFFF]collectgarbage("collect")[/color] yourself: when several add-ons each run a full collect on the same warning, their freezes stack. If another add-on [COLOR="Gray"][i](such as Auto Lua Memory Cleaner)[/i][/COLOR] already started the rescue, your call joins it, so there is still one rescue with one CPU budget.

Declare [color=#00FFFF]## OptionalDependsOn: LibAPH[/color] and keep the [color=#00FFFF]LibAPH.RegisterLowMemoryCallback[/color] check, so your add-on still loads without LibAPH or with an older version. On PC nothing happens, since PC has no add-on memory limit.
[code]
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
[/code]
Only clear data you can rebuild later, such as lookup tables, search indexes or tooltip caches, never saved variables. Clearing a table turns its contents into garbage, and the rescue frees it. Pass [color=#00FFFF]canRun[/color] to step out of the rescue while your add-on is busy; the rescue keeps going for the other add-ons.
[/spoiler]
[/spoiler]

[b]Settings Helpers[/b] [COLOR="Gray"][i](HELPERS/Settings.lua)[/i][/COLOR]
[spoiler]
[LIST]
[*] [color=#00FFFF]FormatSettingsSnapshot(settings, fields, onLabel, offLabel)[/color]: formats a settings table for display [COLOR="Gray"][i](Client Info, etc.)[/i][/COLOR]
[*] [color=#00FFFF]ResetToDefaults(settings, defaults, excludeKeys, postFn)[/color]: the reset-to-defaults loop the Reset button calls
[/LIST]
[/spoiler]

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
