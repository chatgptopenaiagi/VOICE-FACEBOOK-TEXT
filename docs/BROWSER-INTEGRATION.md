# Planned browser integration

**CONCEPT AND ARCHITECTURE — PRE-DEVELOPMENT**

## Client responsibilities

| Proposed client | Integration point |
| --- | --- |
| Dedicated Chromium desktop browser | Provide toolbar and keyboard controls, page adapters and a private connection to the local reader. |
| Dedicated Android browser | Provide touch controls, selection actions and a handoff to Android background audio. The browser engine remains open for evaluation. |
| Chrome and Edge extension | Add controls on permitted pages and send the chosen text to a local companion through native messaging. |
| Firefox extension | Adapt permissions, selection actions and companion messaging to Firefox while sharing the extraction rules. |

## Reading a single Facebook post

1. On a permitted page, identify visible post boundaries using document structure and accessibility information. Attach one keyboard-accessible **Play** button only when the post body can be isolated.
2. On activation, recheck which post owns the control. A scrolling feed may have reused the same page element for a different post.
3. Capture the visible author-written body in reading order. Preserve paragraph breaks. Exclude menus, navigation, reaction counts, action labels, comments, nested previews and adjacent posts.
4. If the post is collapsed, read only the visible portion. The user could expand it and press Play again. If the boundary is uncertain, offer selected-text reading.
5. Send an in-memory copy of that text to the reading session. Stop at its end. Scrolling would never start the next post.

## Articles and selections

Article mode would prefer the main heading and body paragraphs, omitting navigation, advertisements, sidebars and related links. The selection command would read exactly the highlighted passage, including on pages without a dedicated adapter. An empty selection would leave playback unchanged.

## Playback and permissions

Each client would expose Play, Pause, Resume and Stop. Page navigation would end the associated session. A video session would forward playback events to the [subtitle engine](SUBTITLE-ENGINE.md). Extensions would request access only for the chosen page or an explicitly enabled site.

The Android client would hand an active reading session to a proposed media playback service. Lock-screen and Bluetooth controls would share the same session state. The service would pause on audio focus loss or headset disconnection and stop when the user ends playback.
