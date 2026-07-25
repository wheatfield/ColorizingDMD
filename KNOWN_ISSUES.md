# Known Issues / Investigation Log

Notes on bugs that were investigated but not fully root-caused, so the work isn't
lost if they resurface. Add new entries at the top.

---

## 2026-07-25 — Sprite canvas 30px horizontal offset on one corrupted save file (unresolved)

**Symptom:** In the Sprites window, one specific sprite's canvas rendered ~30px to the
right of where official CDMD renders it, for one specific (already-corrupted) save
file. No vertical offset for this sprite. Confirmed via direct pixel measurement
(Photoshop marquee), both builds at 1920x1080 / 100% Windows scaling.

**Context:** this file was the same corrupted save that originally crashed/hung the
app — see the `Set_Detection_Dwords`/`Draw_Sprite` bounds-check fixes (commit
`98122d8`, "Fix crash and hang from corrupted sprite detection-area data"). The offset
was only reachable at all because those fixes let the file load without crashing.

**Ruled out, with evidence** (in the order investigated):

1. **DPI/scaling timing.** Initially suspected as a side effect of the
   `Calc_Resize_Sprite`/`Calc_Resize_Image`/etc. `TOOLBAR_HEIGHT` → measured-toolbar-height
   fixes from the same session. Disproven: the offset reproduced at exactly 100%
   Windows scaling, where the old hardcoded `TOOLBAR_HEIGHT=100` and the new measured
   value differ by only 1px (confirmed live via `GetWindowRect`/`GetClientRect` on the
   toolbar dialog).
2. **`Calc_Resize_Sprite` / canvas window positioning in general.** Traced the full
   `offsx`/`offsy` formula by hand and confirmed live against the running app
   (`GLFW30 "Sprite"` window measured at `relToSpritesClient=(0,287)`, matching the
   hand-calculated prediction exactly). Ran the same formula with the old hardcoded
   `TOOLBAR_HEIGHT=100` substituted in and confirmed it *also* produces `offsx=0` for
   this window's aspect ratio (`twid` self-corrects back to `winrect.right` in the
   branch this window's proportions take, independent of which toolbar-height value
   feeds in). Diffed both `Calc_Resize_Sprite` and `Draw_Sprite` line-for-line against
   upstream (`SerumColor/ColorizingDMD`) — in both functions the *only* difference from
   upstream is the bounds-check fix itself, nothing else has drifted.
3. **Window-size mismatch between builds.** User directly confirmed both builds show
   an identical 1920x1080 Sprites window for this file.
4. **`Set_Detection_Dwords`'s output data.** Its only writes are
   `MycRom.SpriteDetDwords[...]` / `MycRom.SpriteDetDwordPos[...]`. Exhaustively grepped
   every read of both across the whole file — they are never read by any rendering or
   positioning code in the editor, only by save/load/undo-redo plumbing and by the
   separate runtime playback engine (`serum-decode.cpp`). Skipping a corrupted slot
   there cannot affect anything the Sprites-window drawing code depends on.
5. **`Draw_Sprite`'s bounds-check skipping the detection-zone outline.** The outline
   draw is a separate, independently-closed `glBegin(GL_LINES)/glEnd()` block that
   runs *after* the sprite image itself has already been fully drawn in its own
   `glBegin(GL_TRIANGLES)/glEnd()` block. No shared/carried state between the two —
   skipping the outline cannot move the sprite image.
6. **Stale zoom-pan state (`offset_sprite_x`/`offset_sprite_y`).** These are
   file-independent globals only touched by Numpad panning while zoomed; they
   wouldn't explain a shift tied to one specific file.
7. **Anything else reading `SpriteDetAreas`.** Enumerated all ~24 usages of
   `MycRom.SpriteDetAreas` in `ColorizingDMD.cpp` — every one is save/load, malloc/free,
   undo-redo, or a user-driven *write* (drawing a new detection zone with the mouse).
   None of them read it for centering/positioning outside the two functions above.
8. **Slot/index-based cause.** Directly tested by the user: the original (corrupted)
   sprite shows the offset; a freshly-created sprite added to the same file does not;
   a replacement sprite placed in the *same slot* as the corrupted one also does not.
   This rules out anything keyed on sprite index/slot position specifically — it's
   tied to that one sprite's own saved data.

**Root cause: not identified.** Given (7) rules out `SpriteDetAreas` itself as the
mechanism, the corruption responsible is most likely in a *different* per-sprite field
in this same save file — real-world corruption often isn't confined to a single field,
and only `SpriteDetAreas` was diagnosed in detail (because it's what crashed).
Candidates not yet audited: `SpriteColored`/`SpriteOriginal` pixel buffers,
`FrameSpriteBB`, `DynaSpriteMasks`/`DynaSprite4Cols`. It's also possible "official
CDMD" as compared here is a distribution with its own additional patches rather than
a plain build of `SerumColor/ColorizingDMD` upstream — that baseline was never
independently confirmed.

**Resolution:** practical, not root-caused. The corrupted sprite was replaced in the
user's actual project; the underlying corrupted field was never found. No code
changes were made as a result of this investigation.

**If this resurfaces:** check whether it's reproducible on a *different* corrupted
file before assuming it's the same cause. If so, start with the per-sprite buffer
fields listed above rather than `SpriteDetAreas`, and confirm what "official CDMD"
specifically refers to (exact source/build) before comparing against it.
