# Fix proposal for issues #1–#3

The Android app source is not published in this repository, so the fixes are
maintained in the source tree and proposed there:

- Pull request: https://github.com/hanzeroe-lang/kistify/pull/1
- Commit: https://github.com/Ashishranjan980/kistify/commit/11b04d98ea9011f39976519310aeeb597108c2e7

## Issue #1 — crash on the profile/Top Artists icon and Search

- Guarded `FocusRequester.requestFocus()` calls that could run before the
  search field was attached.
- Waited one frame before focusing the Search tab.
- Made lazy-list keys unique in Top Artists, Deep Dive, and both search-history
  lists; persisted search history is de-duplicated on reload.
- Made the top-bar tab-title lookup safe with `getOrNull`.

## Issue #2 — pure black dark mode

- Added a persisted `ThemeMode.BLACK` with a pure-black `ColorScheme`
  (black background/surface, near-black container roles).
- `BitChordTheme(pureBlack = …)` selects it, and Spotify-style surfaces follow
  the theme background.
- Available under **Settings → Appearance → Theme → Black**.

## Issue #3 — language setting and vibration switch

- Exposed the existing app-language picker as an **App language** row under
  **Settings → Appearance**.
- Added a persisted **Haptic feedback** master switch under
  **Settings → Audio & Playback → Haptics**, gating interface vibrations.
- The existing **Music Haptics** switch remains separate for beat-following
  haptics.

## Build validation

- `:app:compileDevDebugKotlin` passes.
- `:app:assembleDevDebug` passes.
- Unit tests: 1148 run, 26 pre-existing failures outside these areas (locale
  completeness and unrelated liquid-glass/slider/addon/download/Discord tests).
- No Android device/emulator was available for runtime verification.

The rebrand commit also left dangling `Automix*` references to components that
do not exist in the source tree, so the app module did not compile. Those dead
call sites were removed, and the missing `Spotify_logo_foreground.xml` drawable
was restored.
