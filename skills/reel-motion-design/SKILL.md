---
name: reel-motion-design
description: Build and revise reference-led motion-design Reels from a short brief, including kinetic typography, creator intros, logo and UI reveals, frame-synced sound effects, editable layers and render review. Includes a portrait intro with a turning lens scale.
---

# Reel Motion Design

Start with the user's idea, reference or assets. Make the edit when your environment supports rendering. If it only supports planning, produce an editor-ready timeline with copy, frame numbers, layer names, motion and audio cues. Identify what still needs rendering or listening.

## From one sentence to a cut

1. Identify the subject, the action the audience should take and any supplied words, artwork or audio. Carry those through revisions. If an asset is essential, ask for that asset and advance the timing and layout while waiting. For a concept with no brand or client, choose an original example and name it. A reasonable starting format for a vertical Reel is 1080 × 1920 at 30 fps.
2. If a reference is supplied, play it once at normal speed with sound. Mark the first attention shift, a transition that gives the piece its character, and the ending. Step through those moments. Record both what moves and what stays fixed across the cut. If a link exposes only a cover, request a recording with audio for a close timing match. You can still build from the written brief and identify estimated cues.
3. Set a timeline clock. For each beat record its first frame, end frame (exclusive), visible action, stillness, audio onset and tail. A voice-led piece follows the final performance. A music-led piece follows phrase changes. In kinetic typography and UI interactions, a glyph appearing or a pointer crossing a mark can determine the exact frame.
4. Build the hardest transition first with temporary shapes and the working mix. Play it in context. Then build out the sequence using editable text, masks, transforms and replaceable artwork. Keep music and each family of effects independently adjustable. Match the density and timing of the chosen reference while creating artwork and copy for the user's subject.

## The Turning Lens intro

Use this recipe when the user asks for the portrait intro, the lens Reel or a variation on it. This is a starting edit for a roughly 20-second cut. Retime around the user's copy, roles and music. Times below are illustrative.

| Seconds | What the audience sees | What drives the sound |
| --- | --- | --- |
| 0–1.1 | Type a tiny “Hello” beside a close red cursor. Change scale, invert the background and hold. | One short tick per visible letter change. A blinking cursor alone can be silent. |
| 1.1–3.8 | Make a silhouette from the supplied portrait's alpha. Put “I'm” inside the head. Snap the figure to bottom center, type the name above it and erase to “Your”. Pivot the head slightly at the neck while keeping the shoulders planted. | A soft low hit on the scale change. Stop typing sounds on the first hold frame. |
| 3.8–5.3 | Open the mark into a white almond-shaped eye with a red iris, dark pupil and highlight. Move the iris right while enlarging the eye until its white fills the frame. Start the next title on that same white. | A short swell into the opening and a sweep that pans with the iris. |
| 5.3–8.2 | Cycle through the user's opening roles. Anchor a shared word like “Designer” and replace its modifier. Use a heavier word, a close red caret and a brief underline. Return to the name. | Key the ticks to the actual replacement frames. Give completed titles a readable pause. |
| 8.2–9.6 | Expand a circle from the red accent to reveal the color portrait. Reuse the silhouette's source and alignment. Keep the hairline visible and place the name over a quiet area of clothing. | Duck the music briefly. Land one accent on the first frame where the face reads. |
| 9.6–15.4 | Keep the portrait and name visible. Slide the ordered roles and engraved marks together past a fixed index near the bottom. Size the dial for the longest role. For an unresolved ending, cut as the penultimate role crosses with the last role entering. | Tick on selected engraving crossings. Cut the mechanical sound with the motion. |
| 15.4–19.7 | Hold an uncluttered end card. Use the user's CTA with a deliberate line break. Example: “Need motion graphics?” then “DM me.” | Let the music resolve underneath the card. |

For a different Reel, choose an action that belongs to its subject. A UI demo might carry a tapped button into the result screen. A logo reveal might carry one edge of the mark across several surfaces. Derive the cuts and effects from that action. The portrait, eye and lens are specific to the intro example.

## Lock sound to visible events

- Derive the event list from the same animated values used to draw the frames. If the displayed text differs from the preceding frame, place at most one chosen typing event there. If several letters appear together, treat that as one change. Match erases deliberately.
- For a sliding scale, compare the mark positions on consecutive frames. Emit a tick when a chosen mark crosses the fixed index. Count an exact contact only once. Sparse ticks, for example every fourth engraving, keep a fast movement clear. A stationary hold produces zero crossings.
- Convert frame to timeline seconds with `frame / fps`. For sample-accurate placement use `round(frame * sample_rate / fps)`. Example: frame 75 at 30 fps starts at sample 120000 in a 48 kHz track. Align the audible transient inside a sample to the event.
- Solo the music, then the effects. A click that survives muting the effects is in another layer or baked into the music. Use a clean music stem or an original pulse. Preserve an approved track's speed and pitch when changing the edit. Use music and assets the user can publish.

## Finish and revise

Render the H.264 MP4 with mixed audio and deliver the editable timeline or complete render source with its dependencies. Keep text live and expose the focal artwork, eye or hero shape, camera or dial, music, typing, movement and impact as separate layers or tracks where relevant.

Watch the exported file muted at phone size, listen with the picture hidden, then review together at normal speed. Check the longest title, interface overlays, first recognizable reveal frame, motion-to-hold boundary and cut to CTA. Inspect frame rate, resolution and the presence of audio in the delivered file. Name any checks the available tools could not perform.

For “only change the ending” revisions, lock the approved opening and music. Update the edited motion and its derived cues together. Compare the old and new exports on both sides of the edit boundary.
