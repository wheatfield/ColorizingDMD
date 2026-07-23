# ColorizingDMD — Toolbar Icons & Keyboard Shortcuts Reference

This document traces every toolbar icon button and every keyboard shortcut in ColorizingDMD back to the exact function each one calls in `ColorizingDMD.cpp`, based on direct reading of the click/key handler code — not inferred from icon filenames or control names.

## How input is actually wired up (architecture notes)

This matters for understanding the tables below, and for anyone extending the app later:

- **There is no real Win32 accelerator table.** The code calls `LoadAccelerators(hInstance, MAKEINTRESOURCE(IDR_ACCEL))` and later `TranslateAccelerator(...)`, but `IDR_ACCEL` (resource ID 133) has no matching `ACCELERATORS` block anywhere in `ColorizingDMD.rc`. `LoadAccelerators` silently returns `NULL`, so `TranslateAccelerator` is a permanent no-op. Every keyboard shortcut in the app is therefore custom-coded, not table-driven.
- **Each of the four windows (Main, Sprites, Backgrounds, Images) has its own toolbar, implemented as a modeless dialog**, not a classic Win32 toolbar/menu resource. Icon buttons are ordinary `BUTTON` controls placed in a dialog template (`IDD_ORGDLG`/`IDD_COLDLG` for Main, and similar per-window dialog templates for the others); each button's picture is assigned at runtime via `SetIcon(GetDlgItem(hwTBn, IDC_xxx), IDI_yyy)`. The actual `IDI_yyy` → `.ico` filename mapping lives in `ColorizingDMD.rc`.
- **Icon clicks are dispatched by each toolbar's own dialog procedure**: `Toolbar_Proc` (Main), `Toolbar_Proc2` (Sprites), `Toolbar_Proc3` (Images), `Toolbar_Proc4` (Backgrounds) — these receive `WM_COMMAND` for their dialog's child buttons and switch on the control ID.
- **Every toolbar button is also subclassed** with `ButtonSubclassProc` / `ButtonSubclassProc2` / `ButtonSubclassProc3` / `ButtonSubclassProc4`. In all four windows, the `WM_KEYDOWN` case in these subclass procedures does nothing but `return TRUE` — it exists purely to swallow the keystroke so a focused button doesn't beep or trigger default button behavior (Space/Enter). **None of them implement per-key shortcut logic.**
- **All real keyboard shortcuts for Main, Sprites, and Images come from one shared, globally-polled function: `CheckAccelerators()`.** It's called once per iteration of the main message loop (not event-driven), uses `GetKeyState`/`SCKeyState` to poll which keys are currently held, and internally branches on `GetForegroundWindow()` to scope its behavior to whichever of the three windows currently has focus.
- **The Backgrounds window has no keyboard shortcuts at all.** `CheckAccelerators()` has no branch for `hBG`, and neither `BGProc` nor `ButtonSubclassProc4` implement any key handling beyond swallowing the keystroke. Every Backgrounds action must be triggered with the mouse.
- A handful of toolbar buttons are wired up with an icon and hover-tracking but have **no click handler and no tooltip text anywhere in the source** — they appear to be unfinished or abandoned UI. These are called out explicitly in the Main Window section below rather than silently omitted.
- **Mouse clicks and drags on each window's OpenGL canvas are handled by GLFW callbacks**, not by the toolbar dialogs: `mouse_button_callback`/`mouse_move_callback`/`mouse_scroll_callback` (Main), the `2`-suffixed versions (Sprites), `3`-suffixed (Images), and `4`-suffixed (Backgrounds). GLFW hands these a `mods` bitmask (`GLFW_MOD_SHIFT`/`GLFW_MOD_CONTROL`/`GLFW_MOD_ALT`) at the moment a button is pressed or the wheel is scrolled; a few spots additionally poll `GetKeyState(VK_SHIFT)` directly. Each window's new **Mouse Actions & Modifier Keys** subsection below traces every one of these checks found by reading all nine callbacks in full — where a modifier has no effect, that's stated as a confirmed absence (the code was read and no check exists), not a guess.

---

## Main Window

*(Win32 handle `hWnd`, toolbar handle `hwTB`. Has two toolbar layouts depending on `Edit_Mode`: **Comparison mode** [`IDD_ORGDLG`, `Edit_Mode == 0`] for finding/deleting duplicate frames, and **Colorization mode** [`IDD_COLDLG`, `Edit_Mode == 1`] for actually painting colors. Toggled with Tab or Ctrl+M.)*

### Toolbar Icons

| Icon file | Control ID | Toolbar mode | Function called | Description |
|---|---|---|---|---|
| icons\colorizedmode.ico | IDC_COLMODE | comparison | inline in `Toolbar_Proc` (sets `Edit_Mode=1`, `Predraw_Frame_For_Rotations`, `Predraw_BG_For_Rotations`) | Switches the Main window from Comparison mode to Colorization mode and rebuilds the toolbar for color editing. |
| icons\new.ico | IDC_NEW | both | `Load_TXT_File`, `InitVariables` | Starts a brand-new project by loading a raw monochrome DMD ROM dump (TXT file), replacing any project state. |
| icons\add.ico | IDC_ADDTXT | both | `Add_TXT_File` | Adds an additional ROM dump (TXT file) into the currently open project, appending any new frames it contains. |
| icons\openproj.ico | IDC_OPEN | both | `Load_cRom`, `Load_cRP` | Opens an existing Serum project (its .cROM and .cRP files) from disk, after confirming you want to close the current one. |
| icons\saveproj.ico | IDC_SAVE | both | `Save_cRom`, `Save_cRP` | Saves the current project's colorization work to its .cROM and .cRP files. |
| icons\undo.ico | IDC_UNDO | both | `RecoverAction(true)` | Undoes the last edit. |
| icons\redo.ico | IDC_REDO | both | `RecoverAction(false)` | Redoes the last undone edit. |
| icons\point.ico | IDC_POINTMASK | comparison | inline (`Mask_Sel_Mode=0`) | Selects the point tool for hand-drawing the comparison mask (used to detect duplicate frames). |
| icons\rectangle.ico | IDC_RECTMASK | comparison | inline (`Mask_Sel_Mode=1`) | Selects the filled-rectangle tool for drawing the comparison mask. |
| icons\magicwand.cur | IDC_ZONEMASK | comparison | inline (`Mask_Sel_Mode=2`) | Selects the magic-wand tool: click a pixel to select all contiguous matching pixels for the comparison mask. |
| icons\s2.ico | IDC_CHECKFRAMES | comparison | **none — dead button** | No `WM_COMMAND` case and no tooltip text exist anywhere in the source. Clicking it does nothing. |
| icons\addtab.ico | IDC_ADDSECTION | both | inline (`Duplicate_Section_Name`, writes `MycRP.Section_Firsts`) | Creates a new named section starting at the current frame (or renames it if the frame is already a section start), using the name typed in the box beside it. |
| icons\deltab.ico | IDC_DELSECTION | both | `Delete_Section` | Deletes the section the current frame belongs to, after a confirmation prompt. |
| icons\invertsel.ico | IDC_INVERTSEL | comparison | inline (flips `MycRom.CompMasks` bits) | Inverts the current comparison mask, swapping which pixels are included/excluded. |
| icons\delallsamefr.ico | IDC_DELALLSAMEFR | comparison | `CheckSameFrames`, `Delete_Frame` (looped over all frames) | Scans the entire ROM dump and deletes every frame that duplicates another one, based on the comparison masks/shape mode. |
| icons\delselsamefr.ico | IDC_DELSELSAMEFR | comparison | `CheckSameFrames`, `Delete_Frame` (looped over selected frames) | Deletes frames that duplicate any of the currently selected frames. |
| icons\delframe.ico | IDC_DELFRAME | comparison | `Delete_Frame` (looped over `SelFrames`) | Permanently deletes the currently selected frame(s). |
| icons\delsamefr.ico | IDC_DELSAMEFR | comparison | `Delete_Frame` (looped over `SameFrames`) | Deletes the frames already detected as duplicates of the frame currently on screen. |
| icons\MoveSection.ico | IDC_MOVESECTION | both | opens `MovSection` popup window | Opens a small window that lets you reorder the project's sections. |
| icons\nightday.ico | IDC_NIGHTDAY | both | inline (swaps background brushes on all 4 app windows) | Toggles dark mode on/off across the whole program (Main, Sprites, Images, Backgrounds windows). |
| icons\delframems.ico | IDC_DELDURFRAME | comparison | `Delete_Frame` (filtered by `MycRP.FrameDuration`) | Deletes any selected frame whose stored display duration is shorter than the threshold value typed in the box beside it. |
| icons\originalmode.ico | IDC_ORGMODE | colorization | inline (sets `Edit_Mode=0`, closes color popups) | Switches the Main window back from Colorization mode to Comparison mode. |
| icons\ColSet.ico | IDC_COLSET | colorization | opens `ColSet_Proc` dialog | Opens the Color Set manager window, used to manage the palette(s) of colors available for drawing. |
| icons\point.ico | IDC_DRAWPOINT | colorization | inline (`Draw_Mode=0`) | Selects the point (single-pixel) tool for painting colors or for selecting pixels to copy. |
| icons\trait.ico | IDC_DRAWLINE | colorization | inline (`Draw_Mode=1`) | Selects the line tool for drawing or selecting. |
| icons\rectangle.ico | IDC_DRAWRECT | colorization | inline (`Draw_Mode=2`) | Selects the rectangle tool for drawing or selecting. |
| icons\cercle.ico | IDC_DRAWCIRC | colorization | inline (`Draw_Mode=3`) | Selects the circle tool for drawing or selecting. |
| icons\magicwand.cur | IDC_FILL | colorization | inline (`Draw_Mode=4`) | Selects the magic-wand/fill tool to draw or select a contiguous area of matching pixels. |
| icons\ellipse.ico | IDC_ELLIPSE | colorization | inline (`Draw_Mode=5`) | Selects the ellipse tool for drawing or selecting. |
| icons\4colcopy.ico | IDC_COPYCOLS | colorization | **none — dead button** | No `WM_COMMAND` case and no tooltip text exist for this control. Clicking it does nothing; the icon suggests it was meant to copy the drawing color set, mirroring IDC_COPYCOLS2 below, but that code path is missing. |
| icons\64colcopy.ico | IDC_COPYCOLS2 | colorization | inline (copies `MycRom.Dyna4Cols`/`Dyna4ColsX`) | Copies all of the current frame's dynamic color sets to every other currently selected frame. |
| icons\ColSet.ico | IDC_DYNACOLSET | colorization | **none — dead button** | No `WM_COMMAND` case and no tooltip text exist for this control. Clicking it does nothing. |
| icons\colpick.ico | IDC_COLPICK | colorization | inline (toggles `Color_Pipette`) | Turns on the color-picker (eyedropper): your next click on the displayed frame sets the active drawing color to that pixel's color. |
| icons\copy.ico | IDC_COPY | colorization | inline (fills `Copy_ColN`/`Copy_Colo`/`Copy_Dyna`/`Paste_*` buffers) | Copies the currently selected pixels of the frame (their colors and any dynamic-color data) to an internal clipboard so they can be pasted elsewhere. |
| icons\paste.ico | IDC_PASTE | colorization | inline (toggles `Paste_Mode`) | Turns on paste mode: the copied selection follows the mouse, and clicking (or pressing Enter) stamps it onto the frame. Holding K or L when clicking mirrors the pasted content horizontally or vertically. |
| icons\coltodyna.ico | IDC_COLTODYNA | colorization | inline (copies `MycRP.acEditColorsS` into `Dyna4Cols`/`Dyna4ColsX`) | Copies the colors currently loaded in the drawing palette into the active dynamic color set, for all selected frames. |
| icons\dynatocol.ico | IDC_DYNATOCOL | colorization | inline (copies `Dyna4Cols`/`Dyna4ColsX` into `MycRP.acEditColorsS`) | Loads the active dynamic color set of the current frame back into the drawing palette, so you can reuse or edit those colors. |
| icons\invertsel.ico | IDC_INVERTSEL2 | colorization | inline (flips `Copy_Mask`) | Inverts the current pixel selection used for copying (selected pixels become deselected and vice versa). |
| icons\addspr.ico | IDC_ADDSPRITE2 | colorization | inline (writes `MycRom.FrameSprites`/`FrameSpriteBB`) | Adds the sprite selected in the Sprites window to the list of sprites the game should detect on the selected frame(s); if you have an area selected on the frame, it becomes that sprite's detection bounding box. |
| icons\delspr.ico | IDC_DELSPRITE2 | colorization | inline (removes entry from `MycRom.FrameSprites`) | Removes the currently listed sprite from the frame's sprite-detection list. |
| icons\MoveSection.ico | IDC_MOVESECTION | colorization | opens `MovSection` popup window | Same control/handler as in comparison mode: opens the section-reorder window. |
| icons\nightday.ico | IDC_NIGHTDAY | colorization | (same as comparison mode) | Toggles dark mode, as above. |
| icons\delBG.ico | IDC_DELBG | colorization | `ModBackgroundMask(false)` or inline clear of `MycRom.BackgroundID` | Removes the animated background assigned to the selected frame(s); hold Shift while clicking to instead erase the clicked pixels from the frame's background mask. |
| icons\zoom2x.ico | IDC_ZOOM2X | colorization | `SetZoomButton` | Toggles a 2x zoomed view of the frame display (for 64-pixel-tall frames). |
| icons\setBG.ico | IDC_ADDBG | colorization | `SetBackground` or `ModBackgroundMask(true)` | Assigns the background currently shown in the Backgrounds window to the selected frame(s); hold Shift to instead add the clicked pixels to the frame's background mask. |
| icons\MoveSection.ico | IDC_MOVESPRITES | colorization | opens `MovSection` popup window (`ordWin=ORD_MOV_SPR`) | Opens a small window that lets you reorder the sprites attached to the current frame. |

### Keyboard Shortcuts

All from `CheckAccelerators()` — `ButtonSubclassProc`'s `WM_KEYDOWN` case only swallows the keystroke and contributes no shortcuts of its own.

| Shortcut | Function called | Description |
|---|---|---|
| Tab | inline (toggles `Edit_Mode`) | Switches between Comparison mode and Colorization mode. |
| Shift+Z | sends `IDC_ZOOM2X` to `hwTB` | Toggles the 2x zoomed display of the frame. |
| Ctrl+Numpad+ / Ctrl+Numpad− (colorization only) | sends `IDC_ZOOM2X` to `hwTB` | Switches to/from extra-resolution editing mode. |
| Numpad 2/4/6/8 | inline | Pans the paste-mask position (if Paste Mode is active) or pans the zoomed frame view (if zoom is active); hold Ctrl for a larger step. |
| Ctrl+S | `Save_cRom`, `Save_cRP` | Saves the project (same as the Save toolbar button). |
| Ctrl+X | sends `IDC_DISPEXTRA` to `hwTB` | Toggles between viewing the frame's original-resolution and extra-resolution content. |
| Ctrl+Z | `RecoverAction(true)` | Undo. |
| Ctrl+Y | `RecoverAction(false)` | Redo. |
| Ctrl+M | inline (toggles `Edit_Mode`) | Switches between Comparison and Colorization mode (same as Tab). |
| Ctrl+A | inline | Selects the whole comparison mask (comparison mode) or the whole copy-mask (colorization mode). |
| Ctrl+D | inline | Deselects everything. |
| Ctrl+F | inline | Makes the current frame the first frame of the visible frame strip. |
| Ctrl+B | inline | Selects all of the current frame's background mask. |
| Ctrl+O | inline | Resets colorized pixels back to black wherever the original (uncolorized) frame is black. |
| Ctrl+K (colorization only) | inline | Flips the current copy-mask selection horizontally. |
| Ctrl+L (colorization only) | inline | Flips the current copy-mask selection vertically. |
| Ctrl+C (colorization only) | sends `IDC_COPY` to `hwTB` | Copies the current selection (same as the Copy toolbar button). |
| Ctrl+V (colorization only) | sends `IDC_PASTE` to `hwTB` | Starts paste mode (same as the Paste toolbar button). |
| Ctrl+E (colorization only) | inline | Clears any dynamic-color mask on the selected frames, baking the current palette into them as static color. |
| Alt+D (colorization only) | inline | Same underlying effect as Ctrl+E, scoped slightly differently in the code. |
| Alt+A (colorization only) | inline | Assigns the current dynamic color set to all pixels of the selected frames. |
| Enter (Paste Mode active only) | inline | Acts as a left mouse click, stamping the pasted content onto the frame at its current position. |
| 1 / 2 / 3 / 4, and (16-color palette only) A / Z / E / R / Q / S / D / F / W / X / C / V — no modifier keys, scancode-based AZERTY layout | inline | Selects palette slot 0–15 as the active drawing color. |

### Mouse Actions & Modifier Keys

Traced from `mouse_button_callback`, `mouse_move_callback`, and `mouse_scroll_callback` (all registered on both `glfwframe` and `glfwframestrip`), plus `WndProc`'s `WM_MOUSEWHEEL` case. **A click's modifiers are read once at the moment the button goes down and drive the whole drag** — moving the mouse afterward doesn't re-check Shift/Ctrl/Alt.

**Comparison mode (frame canvas), mask tool active, left-click:**

| Modifier | Effect |
|---|---|
| *(none)* | Adds to the comparison mask with the active tool (point/rectangle/magic-wand). |
| Shift+click / drag | Erases from the comparison mask instead of adding. |
| Ctrl or Alt held | **No effect — confirmed.** The click handler explicitly requires neither Ctrl nor Alt to be held (`!(mods & (GLFW_MOD_ALT|GLFW_MOD_CONTROL))`) before it will touch the comparison mask; with either held, the click does nothing. There's no right-click handling in Comparison mode at all. |

**Colorization mode (frame canvas), left-click:**

| Modifier | Effect |
|---|---|
| *(none)* | Paints with the active drawing tool (point/line/rectangle/circle/ellipse). |
| Shift+click / drag | Erases (paints back to the original black-and-white content) instead of drawing. |
| **Ctrl+click** (Fill tool or not, Alt not held) | **Switches targets entirely: edits the copy/selection mask instead of drawing colors** — same point/line/rectangle behavior as a normal draw, but toggling pixels in/out of the current selection rather than painting them. |
| Ctrl+Shift+click | Same as Ctrl+click, but removes pixels from the selection instead of adding them. |
| Alt+click, **Fill tool only** | Recolors every pixel in the selected frame(s) matching the clicked color to the current drawing color (a whole-frame "replace this color" operation). Blocked with a message box if the clicked pixel is dynamically colored. |
| Ctrl+Alt+click, **Fill tool only** | Instead of recoloring, selects every matching-color pixel into the copy mask (Shift as well removes them from the selection instead). |

**Colorization mode (frame canvas), right-click:**

| Modifier | Effect |
|---|---|
| *(none)* | Paints the active dynamic color set onto the pixel(s) with the active tool. |
| Shift+click / drag | Clears the dynamic-color assignment at that pixel instead of setting it. |
| Alt+click, **Fill tool only** | Assigns the active dynamic color set to every pixel in the selected frame(s) matching the clicked color. Ctrl held at the same time makes no difference here — the code doesn't check for it, unlike the left-click Fill+Ctrl case above. |

**Color picker (eyedropper) active, left-click on the frame:**

| Modifier | Effect |
|---|---|
| *(none)* | Sets the active drawing-palette slot to the clicked pixel's color. |
| Shift+click | Instead of overwriting the active slot, searches the palette for a slot that already matches the clicked color and selects that slot (no palette color is changed). |

**Paste Mode active, click to stamp:**

| Modifier | Effect |
|---|---|
| *(none)* | Stamps the full copied content (colors + dynamic-color data) onto the frame. |
| Alt+click | Pastes only the dynamic-color mask, leaving the underlying colors untouched. |
| Shift+click (Alt not held) | "Conditional paste" — only stamps onto pixels whose original (uncolorized) content matches the copied source's original content at that offset; mismatched pixels are skipped. |

**Frame strip (filmstrip at the bottom), clicking a frame:**

| Modifier | Effect |
|---|---|
| *(none)* | Selects just the clicked frame. |
| Shift+click | Selects a contiguous range from the last-selected frame to the clicked one. |
| Shift+Ctrl+click | Adds that range to the current selection instead of replacing it. |
| Shift+Alt+click | Removes that range from the current selection. |
| Ctrl+click (no Shift) | Toggles just the clicked frame in or out of the current selection. |

**Scroll wheel** (over the frame canvas or the strip; also duplicated by `WndProc`'s raw `WM_MOUSEWHEEL` handler using `MK_SHIFT`):

| Modifier | Effect |
|---|---|
| *(none)* | Scrolls the strip's visible window without changing which frame is selected. |
| Shift | Scrolls/steps by a full page (`NFrameToDraw` frames) instead of one. |
| Ctrl | Changes the actual current frame (`acFrame`) by the scroll amount, not just the strip's scroll position. |

---

## Sprites Window

*(Win32 handle `hSprites`, toolbar handle `hwTB2`.)*

### Toolbar Icons

| Icon file | Control ID | Function called | Description |
|---|---|---|---|
| icons\saveproj.ico | IDC_SAVE | `Save_cRom`, `Save_cRP` | Saves your whole colorization project (the .cROM color data and the .cRP settings file) to disk. |
| icons\paste.ico | IDC_PASTE | inline paste logic | Pastes whatever you last copied (from a sprite or from the frame) into the currently selected sprite, positioning and cropping it to fit; holding K or L while pasting mirrors it horizontally/vertically. |
| icons\copy.ico | IDC_COPY | inline copy logic | Copies the currently selected sprite's colored pixels (cropped tightly to its non-transparent area) onto the internal clipboard so it can be pasted elsewhere. |
| icons\addspr.ico | IDC_ADDSPRITE | inline creation logic | Creates a new, blank sprite using the name typed in the name box next to it (refuses if the name is blank or already used). |
| icons\delspr.ico | IDC_DELSPRITE | `Delete_Sprite` | Permanently deletes the currently selected sprite and all its associated data (colors, masks, detection zones). |
| icons\point.ico | IDC_DRAWPOINT | sets `Sprite_Mode` | Switches the drawing tool to the single-pixel "point" pen for drawing on the sprite or its detection area. |
| icons\trait.ico | IDC_DRAWLINE | sets `Sprite_Mode` | Switches the drawing tool to the straight-line tool. |
| icons\rectangle.ico | IDC_DRAWRECT | sets `Sprite_Mode` | Switches the drawing tool to the rectangle tool. |
| icons\cercle.ico | IDC_DRAWCIRC | sets `Sprite_Mode` | Switches the drawing tool to the circle/ellipse tool. |
| icons\magicwand.cur | IDC_FILL | sets `Sprite_Mode` | Switches the drawing tool to the magic-wand/fill tool. |
| icons\undo.ico | IDC_UNDO | `RecoverAction(true)` | Undoes the last edit you made to sprites/colors. |
| icons\redo.ico | IDC_REDO | `RecoverAction(false)` | Redoes the last edit you undid. |
| icons\addsprfr.ico | IDC_ADDTOFRAME | inline logic | Adds the selected sprite(s) to the "sprites to detect" list of the currently selected frame(s); if you'd made a selection box on the frame first, it's used as the sprite's detection bounding box. |
| icons\deldetspr.ico | IDC_DELDETSPR | inline logic | Clears (deactivates) the currently chosen detection zone (one of up to 4 areas per sprite used to auto-recognize it). |
| icons\sprtoframe.ico | IDC_TOFRAME | inline logic | Jumps the main Frame window to the original frame this sprite was extracted/colored from. |
| icons\zoom2x.ico / icons\zoom2xon.ico (active) | IDC_ZOOM2X | toggles `Zoom_Pushed_Sprite`, `SetZoomSpriteButton` | Toggles a 2x zoomed-in view of the sprite editing canvas; also enables Numpad panning (see shortcuts below). |
| icons\coltodyna.ico | IDC_COLTODYNA | inline logic | Copies the current drawing palette colors into the selected "dynamic color set" slot for the selected sprite(s) — used for sprites that flash/cycle between alternate color sets. |
| icons\dynatocol.ico | IDC_DYNATOCOL | inline logic | Copies the colors from the current dynamic color set back into the main drawing palette. |
| icons\SpotOn.ico (active) / icons\SpotOff.ico | IDC_IDENT | toggles `SIdent_Pushed`, `SetSSpotButton` | Toggles a colored highlight overlay on the sprite showing exactly which pixels belong to the currently selected dynamic color set. |
| owner-drawn swatches (no icon file) | IDC_COL1 – IDC_COL16 | `Choose_Color_Palette2` | The 16 palette color swatches for drawing; clicking one opens the color picker to change that palette slot's color (the active drawing color is outlined in red). |
| owner-drawn swatches (no icon file) | IDC_DYNACOL1 – IDC_DYNACOL16 | `Choose_Color_Palette2` | The 16 color swatches for the sprite's currently selected dynamic color set; clicking one opens the color picker to change that dynamic-set color. |

*(Excluded as non-icon controls: IDC_FILLED, IDC_EXTRARES, IDC_DISPEXTRA, IDC_ORGTOXTRA2/IDC_XTRATOORG2, IDC_SHAPEM are text checkboxes/buttons; IDC_MULTIF is a purely informational status indicator with no click handler.)*

### Keyboard Shortcuts

`ButtonSubclassProc2`'s `WM_KEYDOWN` case only swallows the keystroke (`return TRUE`) and implements no shortcuts of its own. Everything below is from `CheckAccelerators()`.

| Shortcut | Function called | Description |
|---|---|---|
| Numpad 2/4/6/8 (only while zoomed) | pans zoomed sprite view | Nudges the zoomed-in sprite editing view up/down/left/right; hold Ctrl for bigger steps. |
| Shift+Z | sends `IDC_ZOOM2X` to `hwTB2` | Toggles the 2x zoomed sprite editing view, same as clicking the zoom button. |
| Ctrl+Z | `RecoverAction(true)` | Undo, same as the Undo button. |
| Ctrl+Y | `RecoverAction(false)` | Redo, same as the Redo button. |
| Ctrl+S | `Save_cRom`, `Save_cRP` | Saves the whole project, same as the Save button. |
| Ctrl+V | sends `IDC_PASTE` to `hwTB2` (only if enabled) | Pastes the copied sprite/frame content into the selected sprite, same as the Paste button — only works if something has been copied first. |

### Mouse Actions & Modifier Keys

Traced from `mouse_button_callback2` (`glfwsprites` and `glfwspritestrip`) and `mouse_scroll_callback2`. Modifiers are read at click-down and apply for the whole drag, same as the Main window.

**Sprite canvas, left-click:**

| Modifier | Effect |
|---|---|
| *(none)* | Draws on the sprite with the active tool (point/line/rectangle/circle/fill). |
| Ctrl+click / drag | Instead of drawing, starts dragging a detection-area rectangle (one of the sprite's up-to-4 auto-recognition zones). Blocked with a message box if you're editing the sprite's extra-resolution version — detection areas must be drawn in original resolution. |

**Sprite canvas, right-click, point tool:**

| Modifier | Effect |
|---|---|
| *(none)* | Assigns the active dynamic color set to the pixel. |
| Shift+click | Clears the dynamic-color assignment at that pixel instead. |

No Alt-modifier behavior was found anywhere in the Sprites canvas handlers.

**Sprite strip, clicking a sprite** — identical scheme to the Main window's frame strip:

| Modifier | Effect |
|---|---|
| *(none)* | Selects just the clicked sprite. |
| Shift+click | Selects a contiguous range from the last-selected sprite to the clicked one. |
| Shift+Ctrl+click | Adds that range to the current selection. |
| Shift+Alt+click | Removes that range from the current selection. |
| Ctrl+click (no Shift) | Toggles just the clicked sprite in or out of the selection. |

**Scroll wheel** (over the sprite canvas or the strip):

| Modifier | Effect |
|---|---|
| *(none)* | Scrolls the strip's visible window without changing the selected sprite. |
| Shift | Scrolls/steps by a full page (`NSpriteToDraw` sprites) instead of one. |
| Ctrl | Changes the actual current sprite (`acSprite`), not just the strip's scroll position. |

---

## Images Window

*(Win32 handle `hImages`, toolbar handle `hwTB3`. Used to import a source image or video frame, then crop/pan/zoom it before copying the result into frames, sprites, or backgrounds.)*

Only 5 controls on this toolbar actually receive an icon bitmap in `CreateToolbar3()`; a sixth (`IDC_DELIMAGE`) has its `SetIcon` call commented out and is not live. Everything else on this dialog (mode radio buttons, duration fields, crop-zone controls, sliders, the AI-image-generation button, combo/edit boxes) is text-labeled or has no icon, and is excluded per scope.

### Toolbar Icons

| Icon file | Control ID | Function called | Description |
|---|---|---|---|
| icons\loadimage.ico | IDC_BROWSEIMAGE | `GetOpenFileNameA`, then `LoadImageOrVideo` | Opens a file-browse dialog filtered to image files (jpg/jpeg/png/bmp) or video files (avi/mpg/mpeg/mp4/mov). Whatever you pick becomes the new source picture (or video) you'll crop and pull frames from. |
| icons\clipimage.ico | IDC_CBPASTE | `CreateTextureFromClipboard`, then `GetSelectionSize`/`UpdateCropSize` | Pastes whatever picture is currently on the Windows clipboard in as the new source image, discarding any previous image/video, and re-centers the crop view to fit it. Also triggered by Ctrl+V. |
| icons\copy.ico | IDC_COPY | crops/resizes selection, then `CopyImageToSelection` / `CopyImageToBackground` / `CopyImageTo1Selection` | Copies the currently cropped/zoomed part of the source image into whichever destination is selected (a highlighted DMD frame or the current background). If the source is a video and multiple frames are selected, it automatically steps forward through the video, grabbing a new frame for each destination frame in the range, rather than pasting one still image everywhere. Also triggered by Ctrl+C. |
| icons\downscale.ico | IDC_ZOOMIN | `mouse_scroll_callback3(glfwimages, 0, -1)` | Zooms in on the source image (shrinks the crop rectangle) — same effect as scrolling the mouse wheel up over the picture. |
| icons\upscale.ico | IDC_ZOOMOUT | `mouse_scroll_callback3(glfwimages, 0, 1)` | Zooms out from the source image (grows the crop rectangle) — same effect as scrolling the mouse wheel down over the picture. |

Note: the `IDC_BROWSEIMAGE` hover tooltip text mentions "(CTRL+O)", but no such binding exists anywhere in the code for this window — that tooltip is stale and does not correspond to a working shortcut.

### Keyboard Shortcuts

`ButtonSubclassProc3`'s `WM_KEYDOWN` case only swallows the keystroke and implements no shortcuts of its own; there is also no GLFW key callback registered for this window's image surface. Only two shortcuts exist, both from `CheckAccelerators()`:

| Shortcut | Function called | Description |
|---|---|---|
| Ctrl+V | sends `IDC_CBPASTE` to `hwTB3` | Pastes an image from the clipboard in as the new source picture, same as the paste icon. |
| Ctrl+C | sends `IDC_COPY` to `hwTB3` | Copies the current crop selection into the chosen destination, same as the copy icon. |

### Mouse Actions & Modifier Keys

Traced from `mouse_button_callback3`, `mouse_move_callback3`, and `mouse_scroll_callback3` (all on `glfwimages`) — read in full, all 93 lines across the three functions.

| Action | Effect |
|---|---|
| Left-click / drag | Positions and resizes the crop rectangle's **initial** (source) position — one end of the pan-across-image animation used when copying a range of frames from a video. |
| Right-click / drag | Positions and resizes the crop rectangle's **final** (destination) position — the other end of that same pan. |
| Scroll wheel | Zooms the crop rectangle in/out. |
| Scroll wheel + Shift | Same zoom, at 10× the step size. |

**No Ctrl or Alt checks exist anywhere in this window's mouse handlers — confirmed** by reading `mouse_button_callback3`, `mouse_move_callback3`, and `mouse_scroll_callback3` in their entirety; neither `GetKeyState(VK_CONTROL)`/`GLFW_MOD_CONTROL` nor any Alt equivalent appears in any of the three functions.

---

## Backgrounds Window

*(Win32 handle `hBG`, created by `bg_CreateWindow()`, window proc `BGProc`.)*

Confirmed against the `IDD_BGDLG` dialog template in `ColorizingDMD.rc`: exactly seven controls are `PUSHBUTTON ... BS_ICON` — these are the only real icon buttons. (`IDC_ORGTOXTRA2`/`IDC_XTRATOORG2` are text pushbuttons, `IDC_EXTRARES` is a text checkbox, `IDC_DISPEXTRA` is an owner-drawn text button, `IDC_BGLIST`/`IDC_FILTERTYPE` are combo boxes, `IDC_UCOUNT`/`IDC_RCOUNT` are read-only edit fields — all excluded per scope.)

### Toolbar Icons

| Icon file | Control ID | Function called | Description |
|---|---|---|---|
| icons\import.ico | IDC_IMPORT | `AddBackground`, then `CheckPosBG` | Creates a brand-new background image using the frame, palette, and color-rotation settings currently shown in the main editor, and scrolls the background strip so it's visible. |
| icons\reimport.ico | IDC_REIMPORT | `ReimportBackground` | Overwrites the currently selected background with the frame/palette/rotation data from the currently displayed frame (prompts if extra-resolution needs to be enabled for that background first). |
| icons\export.ico | IDC_EXPORT | `CopyBackground` | Copies the currently selected background's image back onto the currently displayed frame, replacing that frame's dynamic (drawn) content and marking the whole frame as background. |
| icons\delBG.ico | IDC_DELBG | `DeleteBackground` (after a confirmation prompt) | Permanently removes the currently selected background from the ROM, shifting all later backgrounds down and clearing the background assignment on any frame that was using it. |
| icons\setBG.ico | IDC_SETBG | `SetBackground`, then `UpdateFrameBG` | Assigns the currently selected background to every frame in the current multi-frame selection (requires an existing selection on the Main window), and refreshes the "BG #" indicator. |
| icons\undo.ico | IDC_UNDO | `RecoverAction(true)` | Undoes the last edit made anywhere in the project — the same shared undo history used by the other editing windows, not specific to backgrounds alone. |
| icons\redo.ico | IDC_REDO | `RecoverAction(false)` | Re-applies the last edit that was undone. |

### Keyboard Shortcuts

**None.** This window has no keyboard shortcuts of any kind:

- `ButtonSubclassProc4`'s `WM_KEYDOWN` case does nothing but `return TRUE`, swallowing every keystroke without acting on it.
- `BGProc` itself has no `WM_KEYDOWN` case, and its `WM_COMMAND` handler is commented out entirely — it only handles `WM_MOUSEWHEEL` (scrolls the background filmstrip), `WM_GETMINMAXINFO`, `WM_SIZE`, `WM_CLOSE`, and `WM_DESTROY`.
- `CheckAccelerators()` has no `GetForegroundWindow() == hBG` branch at all.

Every Backgrounds-window action must be performed with the mouse.

### Mouse Actions & Modifier Keys

Traced from `mouse_button_callback4` and `mouse_scroll_callback4` (both on `glfwBGstrip` — there's no GLFW mouse callback registered for the main `glfwBG` canvas at all), plus `BGProc`'s raw `WM_MOUSEWHEEL` case.

| Action | Effect |
|---|---|
| Left-click on the background strip | Selects that background. No drag, no rectangle selection, no modifier behavior of any kind — single-click only. |
| Scroll wheel (strip; duplicated by `BGProc`'s `WM_MOUSEWHEEL` via `MK_SHIFT`) | Scrolls the strip's visible window. |
| Scroll wheel + Shift | Scrolls by a full page (`NBGToDraw` backgrounds) instead of one. |

**No Ctrl or Alt checks exist anywhere in this window's mouse handlers — confirmed** by reading `mouse_button_callback4`, `mouse_scroll_callback4`, and `BGProc` in their entirety. Unlike the Main and Sprites strips, there's also no Shift+Ctrl/Shift+Alt range-selection scheme here — background selection has no multi-select modifier logic at all.
