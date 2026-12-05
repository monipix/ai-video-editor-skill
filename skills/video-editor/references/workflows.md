# Monipix Video Editor — Specialized Workflows

## 1. Trim Dead Space & Strip Background Noise

Use when cleaning up the start/end of a screen recording, meeting clip, or product demo before posting.

1. **Import first**: Call `upload_source_video` with the attached video or public HTTPS URL.
2. **Combine edits in a single FFmpeg pass**:
   - Provide `trim_start_sec` and/or `trim_end_sec` (always verify `trim_end_sec > trim_start_sec`).
   - Set `mute: true` if the user wants a silent B-roll or UI demo clip.
3. **Track job safely**: Wait `pollAfterSeconds` before calling `get_video_edit_status` and stop once `nextAction` is `present_output` or `retry_new_request`.

## 2. Fix Sideways or Upside-Down Phone Recordings

Use when a mobile video was recorded in the wrong orientation.

1. Call `upload_source_video`.
2. Call `edit_video` with clockwise `rotate`:
   - `90` for tilted left (needs quarter-turn clockwise),
   - `180` for upside-down footage,
   - `270` for tilted right (quarter-turn counter-clockwise).

## 3. Timelapse Speed-Up & Slow-Motion Highlights

- **Speed up tutorials or demos**: Set `speed` between `1.25` and `2.0` (optionally with `mute: true` to avoid sped-up voice audio).
- **Slow-motion emphasis**: Set `speed` between `0.5` and `0.75` together with `trim_start_sec` and `trim_end_sec` around the key moment.
- **Negative routing**: Do not use this plugin for AI video generation, MP3 audio extraction, GIF creation, target-MB compression, or burning subtitles.
