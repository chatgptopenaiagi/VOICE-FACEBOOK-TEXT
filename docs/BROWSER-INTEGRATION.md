# Planned browser integration

**CONCEPT AND ARCHITECTURE — PRE-DEVELOPMENT**

## The floating companion

The [concept artwork](assets/vft-banner.png) shows an original round blue character with a single expressive eye, small hands and a talking mouth. The pupil would display Play, Pause or Resume. The whole mascot would provide one generous touch target with the same action as the pupil. Keyboard and screen reader users would reach a single button whose accessible name reflects the next action.

The eye would stay anchored to the browser viewport while the feed scrolls. Its mouth would follow the timing and volume of speech actually playing on the device. Silence, buffering and pause would return it to rest. Reduced-motion mode would retain the pupil symbol and accessible state without mouth movement.

## Client responsibilities

| Proposed client | Integration point |
| --- | --- |
| Dedicated Chromium desktop browser | Keep the eye in the browser interface and connect the page adapter to the local reader. |
| Dedicated Android browser | Keep the eye within touch reach and hand playback to Android background audio. |
| Chrome and Edge extension | Show one floating eye on permitted pages and pass the focused text to a local companion through native messaging. |
| Firefox extension | Share the same eye and extraction rules while adapting permissions and local messaging to Firefox. |

## Reading a single Facebook post

1. On the first press, consider only visible posts in the active page. Prefer an open post dialog, then the post that held keyboard focus immediately before the eye received focus.
2. Otherwise, prefer the post whose body crosses the center of the viewport. Use visible body area to resolve close candidates. If two posts remain equally plausible, briefly prompt the user to center one and press again.
3. Recheck the post boundary before reading because scrolling feeds can reuse page elements. Capture only the visible author-written body in reading order. Preserve paragraph breaks and omit menus, reaction counts, action labels, comments, nested previews and adjacent posts.
4. Pass that text to the [voice engine](VOICE-ENGINE.md) for automatic language detection and voice choice. Start the first sentence as soon as audio is ready. A collapsed post would end at its visible text.
5. Keep the same passage in memory through pause and resume. Discard it at completion or navigation. Only a fresh Play action would resolve a new post.

## Articles and video

On an article page, the same eye would read the main heading and body paragraphs, omitting navigation, advertisements, sidebars and related links. For a focused video, the eye would control narration of the active caption track. Resuming would follow the current video time.

## Playback and permissions

Page navigation would end the associated session. A video session would forward playback events to the [subtitle engine](SUBTITLE-ENGINE.md). Extensions would request access only for the chosen page or an explicitly enabled site.

The Android client would hand an active reading session to a proposed media playback service. Lock-screen and Bluetooth controls would share the same session state. The service would pause on audio focus loss or headset disconnection and stop when the user ends playback.
