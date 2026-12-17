# Editing reference (Python + FFmpeg, no Adobe)

Rules marked ✔ were confirmed by the user during a real project; ✘ were rejected.

## 1. Pipeline structure

- **One script, one cut table.** A single `edit.py OUT [T0 T1]` reads a cut table (clip, source start, start beat, end beat) as the only timeline source. Rendering is a frame loop (numpy compositing) piped into FFmpeg. Benefits: beat math, subtitles, typography, composites and grading reproduce from one place; partial renders (`T0 T1`) make quick tests; one option generates a derivative (`--vertical` 9:16, `--short` under 60 s). Cost: slow (≈6–7 min for 81 s FHD) and ordering bugs become on-screen bugs.
- Before rendering any derivative **assert**: frames used = frames expected, subtitle windows do not overlap, and a changed start point also moves the previous cut's end (overlapping cuts put the previous cut in the first frame and shift audio sync) and run the sound check (§4) on the same file.
- **Beat snapping.** Keep BPM, first-beat time and the downbeat rule as constants; write cut boundaries as beat numbers: `t(n) = first_beat + n × period`. Cuts land on a bar's first beat; a lyric pick-up (half a beat early) pulls the cut half a beat earlier. Verify word timings in the lyric file against the vocal energy envelope. A first word was found attached to beat 0 incorrectly.
- Keep the clips' **native frame rate** (24 fps) in the output; converting to 30 fps duplicates frames and judders. Keep playback speed 1.0.
- Make cuts and effects by **frame index**, not rounded seconds, so an effect never lands a frame late.

## 2. Subtitles and typography

✔ Bottom subtitles: small italic serif line number in the accent colour + light sans text; each word brightens as it is sung; clear drop shadow on all text; a soft shadow band behind subtitles on bright frames; the subtitle appears with the first word and **stays until the next line starts** (never disappears before the singer finishes).
✔ On-screen typography: at most one per cut; a meaningful word or phrase; placed in empty space away from faces and the main action. If on-screen type carries a lyric line it must carry the **whole line**, and that line gets **no** bottom subtitle.
✔ Chorus keywords land on the beat word by word; a verdict device ties subtitle and motion together (e.g. one word gets a white underline, its opposite a red strike-through).
✔ Strong effects (glass crack, flash) only where the meaning fits, slightly larger than the word and **behind** it, in natural colours. Big and flashy was rejected.
✘ Syllable-split type, the same sentence as subtitle and type, small corner tags, fake-perspective 3D lettering, tearing transitions, excessive whip effects.
- 9:16: subtitles sit above the bottom ~20 % (platform description/buttons) with wide side margins; avoid the top menu band.
- When trying a new type style, render a **short style test first** and show it before any full render. Study references before inventing.
- Subtitle wording comes from the source lyrics/script **verbatim**. Check the lyric file's tokenisation: a word split into two tokens (e.g. a particle separated from its stem) shows up as a wrong space on screen.

## 3. Compositing and transitions

- **Green-screen phone screens:** per-frame rectangle estimation jumps when a thumb crosses; track the **bezel rim** instead (e.g. ICP on the rim), or lock a single quad if the phone is static. Render the screen graphics yourself (real Korean/English glyphs, crisp); never use AI-rendered text. The thumb stays in front (mask by the key). Remove green fringes (feather only the key edge, despill the thumb and bezel). Screen timing (on/off, lock → call → missed call) is authored in the composite.
- **Two-clip shots (head turn A→B):** hard cut plus a 1–2 frame smear. Cross-blending shows two faces. Stop clip B before any unwanted motion appears.
- **Camera shake:** see §3a. Measure it and choose steady windows or clips; do not try to stabilise AI clips.
- Bloom/flare or other flaws noted by generation: pick the clean window or trim.
- A clip that walks in place: use it short, on the beat; do not slow it down.

## 3a. Screen shake: measure it, never make it

Viewers read even sub-pixel jitter on line art as "the whole picture is shaking", and the user rejected every kind of screen shake. On JUNE most of it came from the edit, not from the clips.

**The edit must never** (each of these was measured adding shake):
1. Add shake, punch zoom, whip blur or RGB split, not even on a fight or a collapse. Make the edit engine refuse them.
2. Push in, pull out, `zoompan` or `perspective` on line art: resampling makes the ink lines shimmer (p90 0.5 → 0.9 px), and `zoompan` rounds to whole pixels and steps. If one zoom is unavoidable, render it at 4K and scale down once.
3. Use sources that were already upscaled with their own jitter: Flow's 1080p upscale measured cam 0.2–0.4 px against 0.01–0.1 px for the 720p original. Use the originals and scale once, in the edit, with Lanczos.
4. Stretch a clip (`setpts` slow-down + `fps`) or convert 24 → 30 fps: frames repeat irregularly (2–5 of every 12) and read as stutter-shake. Play clips 1:1 at their native fps; for a longer hold choose a longer source window. If slow motion is required, use `minterpolate=mi_mode=blend` to an exact frame count and check it.
5. Run stabilisers (`deshake`, vidstab) on AI clips: the wobble is in the drawing, not the camera, and `deshake` made it worse.
6. Chain several scale/crop steps, or crop on fractional or odd pixels: one scale per shot, crops on whole even pixels.

**Measure twice, with `shake.mjs` below (1080p px).**
- **Before a clip goes into the cut,** measure its source window. Use windows with **cam ≤ ~0.2 px**. Above ~0.7 px anyone sees it: pick another window or clip, or regenerate with "camera locked on a tripod, perfectly steady; the drawing's lines stay stable, no boiling". Falling snow and line boiling raise the per-block median and p90 but not cam, so judge by cam and look at the frames.
- **After every render,** measure each cut in the finished file (frame ranges from the edit's dry run, 3 frames trimmed at each end so cuts and dissolves don't count) and compare with the source value. A cut worse than its source means the edit added the shake: find the filter. Send the per-cut table with the contact sheet. JUNE v2.8: cam ≤ 0.17 px for every cut except the snow shots the user chose (≤ 0.73).
- **Repeated frames:** on a render without the grain layer (grain makes repeated frames differ), `tblend=all_mode=difference,signalstats` with YAVG ≈ 0 marks a repeat. Any repeat inside a moving shot is judder.

```js
// Camera shake and line boiling, in 1080p px. 6x4 blocks on a 480x270 gray copy, sub-pixel block matching frame to frame,
// each block's path minus its 7-frame moving average (= only the high-frequency jiggle; smooth pans and zooms score ~0).
// cam = jitter of the mean path of all blocks (the whole picture moving: judge cuts by this); per-block median and
// p90 add local motion (falling snow, line boiling). Usage: node shake.mjs <file> [a-b ...]  (frame ranges)
import { execFileSync } from "node:child_process";
const W = 480, H = 270, B = 48, R = 4, K = 1920 / W;
const [file, ...wins] = process.argv.slice(2);
const sub = (l, c, r) => { const d = l - 2 * c + r; return d > 0 ? (l - r) / (2 * d) : 0; };
for (const win of wins.length ? wins : ["0-1000000"]) {
  const [a, b] = win.split("-").map(Number);
  const raw = execFileSync("ffmpeg", ["-v", "error", "-i", file, "-vf", `trim=start_frame=${a}:end_frame=${b},setpts=PTS-STARTPTS,scale=${W}:${H},format=gray`, "-f", "rawvideo", "-"], { maxBuffer: 1 << 30 });
  const n = raw.length / (W * H), fr = i => raw.subarray(i * W * H, (i + 1) * W * H);
  const blocks = []; for (let gy = 0; gy < 4; gy++) for (let gx = 0; gx < 6; gx++) blocks.push([20 + gx * 75, 15 + gy * 62]);
  const paths = blocks.map(() => [[0, 0]]);
  for (let i = 1; i < n; i++) {
    const P = fr(i - 1), Q = fr(i);
    blocks.forEach(([x0, y0], bi) => {
      const t = []; let best = [0, 0, Infinity];
      for (let dy = -R; dy <= R; dy++) { t[dy + R] = []; for (let dx = -R; dx <= R; dx++) {
        let s = 0; for (let y = y0; y < y0 + B; y += 2) for (let x = x0; x < x0 + B; x += 2) s += Math.abs(P[y * W + x] - Q[(y + dy) * W + x + dx]);
        t[dy + R][dx + R] = s; if (s < best[2]) best = [dx, dy, s]; } }
      const [bx, by] = best, row = t[by + R];
      const sx = Math.abs(bx) < R ? sub(row[bx + R - 1], row[bx + R], row[bx + R + 1]) : 0;
      const sy = Math.abs(by) < R ? sub(t[by + R - 1][bx + R], row[bx + R], t[by + R + 1][bx + R]) : 0;
      const p = paths[bi].at(-1); paths[bi].push([p[0] + bx + sx, p[1] + by + sy]);
    });
  }
  const mean = paths[0].map((_, j) => [0, 1].map(k => paths.reduce((s, q) => s + q[j][k], 0) / paths.length));
  const jitter = p => { let e = 0; p.forEach((v, j) => { let sx = 0, sy = 0, c = 0;
    for (let q = j - 3; q <= j + 3; q++) if (p[q]) { sx += p[q][0]; sy += p[q][1]; c++; }
    e += (v[0] - sx / c) ** 2 + (v[1] - sy / c) ** 2; }); return Math.sqrt(e / p.length) * K; };
  const jit = paths.map(jitter).sort((x, y) => x - y);
  console.log(`cam ${jitter(mean).toFixed(2)}  median ${jit[12].toFixed(2)}  p90 ${jit[21].toFixed(2)}  px  frames ${win}`);
}
```

## 4. Grade and encode

- Output fps = source fps; BT.709 conversion with colour tags (h264_metadata), `+faststart`.
- Light, consistent grade: per-clip levels, split-tone, subtle red halation, light sharpen. Show a before/after still of a few cuts before applying it to the whole piece.
- **Never cover or remove** the AI-provenance sparkle. Credit AI use on the end card (e.g. "AI FILM").
- Keep intentional tight crops in derivatives; unzoom only awkward ones.
- **Sound check is part of the edit review, not of delivery.** Run it on every render you show the user, together with the frame check, so problems are fixed before approval; once a video is uploaded its file cannot be replaced (the user asked "did you check the sound?" only after everything was online). Measure and report:
  - source: codec, bitrate and bandwidth (energy above 16/18 kHz). A rip from a lyric video is AAC 128k with almost nothing above ~16 kHz, so ask for a better audio file in the brief.
  - `ebur128=peak=true`: integrated loudness and true peak. A −1 dBFS sample-peak limiter still reached 0.0 dBTP after AAC; limit lower so the encoded file stays ≤ −1 dBTP.
  - audio and video duration and `start_time`; `silencedetect` for gaps.
  - the first 0.5 s of any cut that starts mid-song: a 0.25 s fade-in swallowed a first syllable sung 0.1 s in. Use ≤ 0.05 s, or start ≥ 0.3 s before the vocal.

## 5. Delivery order

1. FHD render → check the finished file frame by frame (cut points, subtitle starts/ends, effects, composites, the first and last second, audio sync).
2. Report with a contact sheet; wait for approval.
3. Only then 4K (Lanczos upscale was accepted for platform quality assignment; AI upscalers were not available). **Never chained to the FHD render**.
4. Derivatives (vertical/short) follow the same FHD → check → approve → 4K order. Run heavy renders one at a time; parallel FHD only with permission.
5. Thumbnails, if requested, are separate deliverables, one per platform (see §7).
6. Before saying "fixed", look at that exact segment in the **finished** file. Claims made without that check were corrected twice.

## 6. When editing needs a new shot

Ask generation for it with: the cut number, the slot and the **used window** (e.g. first 2.3 s), the continuity in/out, what must not happen, and the approval rule (the user confirms before the old cut is replaced). Prevent most of these at the cut-sheet stage by writing one line per cut: previous cut's end state → this cut → next cut's start state, and keep the needed action inside the window the edit will use. Typical reasons: a cut that does not connect to its neighbours (design the reverse angle of the next shot in advance), one lyric line spread over two disconnected shots, motion that reverses inside a clip, drawn effect marks or text baked into a clip.

## Notes from the JUNE v2.1 → v2.2 review
- **Cut on the sung line, measured, not on an assumed grid.** Spreading the lyrics evenly over 2.67 s slots put every cut ~1 s after the line it illustrates, and the user felt it at once. Measure the line starts: an official lyric video's text appearance (pixel bands in the text column per frame) is a good source; check its lag against the vocal on a sparse verse (mid/side energy: vocals sit in the middle). Here the lyric video lagged the voice by ~0.4 s and by more at the very end.
- **IMPORTANT: no screen shaking, ever.** Never add shake, punch zoom, whip blur or RGB-split effects, not even "intentionally" on a fight or a collapse: the user called it 정신 사나워 and garbage. Also measure each clip's own camera jitter per second and check every cut of the render the same way (tool and limits: §3a).
- **Caption timing from the official lyric video.** If one exists and it writes the words as they are sung, track the ink growth per line row (frame differencing on white pixels in the text area) to get each line's start and end; show a caption ~0.1 s before its first syllable and until the line is sung, not until the next cut. Read the text off those frames too: a guessed line order put the wrong lyric on the last line here.
- **Deshake does not fix AI shake.** Most shake in generated clips is the drawing itself wobbling, not the camera; ffmpeg deshake made it slightly worse. Regenerate with "drawing's lines stay stable, no boiling" in the prompt, or use another clip.
- **Story beats the user flagged as wrong here:** a character vanishing in a hard cut (use a long dissolve on a matched frame), two consecutive shots with the same framing (put a close-up between them), violent fights in a sad song (a quiet quarrel reads better), a leaving character smiling (show her back), an unmotivated turn (cut to what he hides as he turns). Write each cut's emotion beat before generating.
- **Lyric captions: quiet.** Bold myeongjo with a dark halo, a stroke and bigger hook lines read as tacky (밤티). Use a clean sans (Pretendard 500, ~42 px at 1080p), one size for every line, white with only a soft wide shadow plus a tight one, ~0.25 s fades.
- **Studio logo goes inside the outro title** (artist + song title + logo, fading out together), not on a separate card after it.
- **When the user names a shot they liked from an earlier version ("전에 만든거"), look in the older footage folders first** (here footage/1080p from v1) and give it real screen time (a 2–3 s hold at a key moment), not a 1-second insert.
- **Never stretch a clip to fill a slot.** `setpts` slow-down + `fps` duplicates frames irregularly (2–5 of every 12), which viewers read as camera shake. Play clips 1:1; pick a different source window or shorten the cut. Only a deliberate final freeze is acceptable. Check a render with a per-window duplicate-frame and quadrant-motion count before calling it steady.
- **One lyric line = one shot doing that line** (study: fan edits of this song). Chorus: 1–2 shots per line (~1.5 s; 0.5–1 s cuts were rejected as "no time to feel anything"); only the loudest-bars montage goes one beat per shot. Effects only at meaning changes: white flash into the chorus, cream flash into a memory, `lagfun` ghosting on the montage, dissolves.
- Lyric captions without drawtext: draw PNGs on an OffscreenCanvas in an existing browser page (local fonts work), overlay each with an alpha fade. Give white text a dark halo + thin stroke, or it disappears on cream/sepia frames.
- A logo with dark parts on a transparent PNG: recolour the dark parts (`geq` on luma) and `overlay` it on a black `color` source; `pad` on an RGBA image drops alpha and leaves a white box.
- **No shot may read as a still image.** Users notice freeze frames and near-static clips ("이미지로 들어간 것") and want everything to move. Measure each clip's motion energy (`_tools/scripts/motion.mjs`: mean abs frame difference on 160x90 gray; < ~1.3 reads as a still) and pick moving windows or other clips; never freeze the last frame to fill time — lengthen the previous shot instead. The user prefers the real generated movement (e.g. a lamp shot with snow falling and a tilt) over any still.
- **"Edit it emotionally" (감성적으로) = rhythm contrast, not more effects.** What worked on JUNE v2.2: soft dissolves where the previous shot keeps playing and fades over the first 6–12 frames of the next (xfade offset 0 on a tail trimmed past the cut, so cut points stay on the sung line); slow push-ins (later dropped: on line art they made the ink shimmer, see the 720p note below); one long hold (~3 s) right before the loudest/harshest section; fast hard cuts for the fight (no shake); a hard match cut (same framing, the other person gone); a dissolve between the same place together → alone; memories with a soft screen-blend glow vs a cold present; montage beats that dissolve into each other, then a hard cut back to the present; the end dissolves to the empty place before the title.

- **Edit from the 720p originals, not Flow's 1080p upscale.** Measured: Flow's 1080p upscale jitters 0.2-0.4 px frame to frame while the 720p original is steady (0.01-0.1 px); viewers read it as the whole picture shaking. Download 720p, upscale in the edit with lanczos. Do not add perspective/zoompan push-ins on line art either: cubic resampling makes the ink lines shimmer (p90 jitter 0.5 -> 0.9 px). If one zoom is needed, render it at 4K and scale down.

## 7. Derivatives, credits, 4K, thumbnails (JUNE v2.8 delivery, Dec 2026)

- **Vertical (9:16) from a clean master.** Give the main edit a `--clean` switch (picture and grain only, no captions or title) and build the vertical from that file: the 4:3 centre of the 16:9 frame as a full-width band (1080x810 at y≈555), **plain black** around it (a blurred copy of the shot behind it was rejected), song title above the band, lyric captions under it, the outro credits laid out again for 9:16. Header below the top ~200 px, all type above the bottom ~20 %.
- **Two vertical cuts:** the full piece (YouTube Shorts and Reels take up to 3 min) and an under-60 s cut. A 51 s excerpt that started at the bridge was rejected as too short; the under-60 s cut that was kept drops only the opening ~10 s and starts on a sung line, so the climax and the credits stay.
- **Credits the user wanted:** director and producer names under the studio logo, in the same small font as the "FAN-MADE MV · AI FILM" line; the tools' logos (e.g. Claude, Google Flow) under that line with their backgrounds keyed out (chroma distance for a coloured mark, luma key for white-on-black art, dark wordmarks recoloured white on a dark frame). In vertical versions a credit row (studio logo | tool logos) stays on screen the **whole time**, under the captions and above the platform UI zone; the user asked for it after seeing it only at the end.
- **4K = Lanczos upscale of the approved FHD** (`scale=3840:2160:flags=lanczos`, CRF 15, `-c:a copy`), one file at a time; then check the frame count and crop the type at 1:1. In zsh write `${3}:flags`, not `$3:flags`: zsh reads `:f` as a modifier and the filter breaks.
- **Thumbnails, one per platform:** YouTube 1920x1080 JPG under 2 MB, keep the bottom-right (duration badge) clear; YouTube Shorts 1080x1920, type above the bottom ~20 %; Instagram feed 1080x1350 (4:5), the profile grid shows only the centre 3:4, so centre the type; Reels cover 1080x1920 with everything that matters inside the centre 3:4 (y 240–1680). Compose from the generated base images or from a frame of the finished FHD film that the user picks (enlarge it at most ~1.5x), not from 720p clip frames. Check that every face stays inside each crop (the first 4:5 and 9:16 crops cut the man's face in half). A thin myeongjo title needs a same-colour stroke (3–4 px) to hold at thumbnail size; darken under the type with a gradient, not a box.
- **Upload text:** use the user's previous upload as the template (here: title `Artist - Song 4K (FMV)`; description = two-line intro, studio (year), roles, a Tools line, a tagline, hashtags; AI-content disclosure on). Instagram takes 5 hashtags per post.

## 8. Thumbnails and uploading (doyouka delivery, Dec 2026)

- **Thumbnail layout.** When the user names a scene they like ("30초쯤 장면이 색감도 예쁘고"), use that frame. With the title on one side, enlarge the people so they fill the other third head to toe; a small couple in the middle of the frame with the title beside them was rejected. For 9:16, put the people full-body in the lower half and the title in the dark sky at the top, clear of the Shorts UI. The user preferred this scene for every platform over the face close-ups made earlier. Judge each thumbnail at phone size before showing it.
- **Uploading through the user's Chrome (Claude in Chrome).** `file_upload` takes at most 10 MB in total, so the user drags the video into the dialog: reveal it with `open -R <file>` and say which file. Claude uploads the thumbnails and covers and fills in everything else. Before sharing, check that the right file went in (the duration on the trim bar): the user once dropped the full vertical cut instead of the 59 s one.
- **Copy the previous upload completely, collaborators included.** Open the earlier post's "외 N명" list and YouTube Studio's 컬래버레이션 tab; ask about the cover and the collaborators before pressing share. Once Instagram starts sharing, the cover and collaborators can no longer be changed: close the dialog and discard the post (nothing is published yet), then let the user drop the file again.
- **Instagram web.** The crop defaults to a square: pick 원본 for 9:16. Escape in the caption box opens "게시물을 삭제하시겠어요?" (click 취소). For each collaborator, type the username, click the result row until it shows a check, then click 완료, and confirm the field reads "N명". Turn on the AI label. The web form has no music tag, so tell the user to add the song in the app. A 445 MB reel took about 5 minutes with only a spinner; open the profile's reels afterwards to confirm the post, then report its URL.
- **YouTube Studio.** Hashtags typed into the description open a suggestion list; close it by clicking an empty area. After publishing, reopen the video's edit page to confirm the thumbnail, and replace a thumbnail there (file input, then 저장) instead of re-uploading the video.
