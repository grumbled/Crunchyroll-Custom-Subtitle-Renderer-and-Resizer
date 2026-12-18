# Crunchyroll Custom Subtitle Renderer & Resizer

An updated and maintained fork of `neura-neura`'s **Crunchyroll Custom Subtitle Renderer** userscript.

Crunchyroll often serves video streams with subtitles burned directly into the video frames, which prevents standard CSS scripts from resizing or styling them. This userscript intercepts Crunchyroll's playback API to force the clean (`none`) video stream, fetches the separate `.ass` subtitle track, and renders fully customizable dialogue and on-screen signs/annotations on top of the player.

## What's Fixed & New in This Fork
* **Playback v4 Support:** Updated the stream interceptor regex to support Crunchyroll's `/playback/v4/` endpoint and `/cenc/dash/` manifest paths after the original script broke.
* **Quick Hide / Screenshot Mode (`H` Key & `none` Option):** Added a `none` option to the Language dropdown and a one-key **`H`** toggle shortcut so you can instantly hide subtitles and signs for clean screenshots without resetting your visual preferences.
* **SPA Navigation Cleanup:** Automatically clears leftover subtitles and hides the floating `CRSR` settings button when navigating away from a `/watch/` page without requiring a browser refresh.
* **English Menu:** Changed text within the hovering button menu to English.
  
## Features
* **Live On-Screen Settings (`CRSR` Button):** Adjust font size, overall scale, vertical position, font family, font weight, text color, background color/opacity, outline width/color, drop shadow, line height, letter spacing, and padding in real time.
* **Full ASS/SSA Typesetting & Signs:** Renders positioned on-screen signs, translations, and animations separately from standard dialogue.
* **Custom Web Fonts:** Load any external CSS font stylesheet directly from the settings panel.
* **Local Subtitle Support:** Download the episode's `.ass` file or load your own `.ass`, `.ssa`, `.vtt`, or `.srt` file from your computer.

## Installation
1. Install a userscript manager such as [Tampermonkey](https://tampermonkey.net) or [Violentmonkey](https://github.io).
2. Install the script directly from [Greasy Fork](https://greasyfork.org) *(update link once published)* or click **Raw** on [`crunchyroll-custom-subtitle-renderer.user.js`](https://github.com).
3. Open any Crunchyroll episode and click the **CRSR** button in the bottom-right corner of the player to customize your subtitles.

## Keyboard Shortcuts
* **`H`** — Toggle subtitles and on-screen annotations on/off (switches between `none` and your active language).

## Credits & License
* **Original Author:** [neura-neura](https://github.com)
* **Maintainer:** [grumbled](https://github.com)
* **License:** [MIT License](https://opensource.org)
