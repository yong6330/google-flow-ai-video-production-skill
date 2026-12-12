# Generation reference

## 1. Cut sheet

One row per cut:

| # | slot (s) | line / beat | intent | camera | action | in → out continuity | refs |
|---|---|---|---|---|---|---|---|

- Slots come from the audio: convert the beat grid to seconds; hook/chorus cuts are short (1.5–3 s), verse cuts 2–3 s, a final shot can be 4 s. A 4-second generated clip is trimmed in the edit, so slots shorter than 4 s are fine. But **the important action must happen in the first 2–2.5 s** (the part the edit will use).
- A shot that fits a lyric line should cover the whole line; plan its action to finish inside the used part.
- Use inserts (hands, screens, windows, objects) between character shots: they are cheap, easy to generate and give the editor rhythm. 25–35 cuts for ~75 s of music is a good density; 13 long cuts was too slow.
- Write the continuity line for every cut (see SKILL.md). Typical gaps: a close-up followed by a wide shot from a different place; a person leaving screen-left and the next shot showing them arriving from the left; a character facing the wrong way relative to the other person's position.
- Plan around what video models cannot do (section 6) before promising it in the sheet.

## 2. References and characters

- Upload every usable reference (identity sheet, gesture sheet, scenes, props, hands) to the tool's project with **descriptive file names**; the tool's asset picker matches by name.
- Create character entries (identity from the sheet) **and** generate a full-body view for each, with realistic proportions and relative height (one taller than the other). Do this before any scene work; do not skip the body step.
- Keep one identity sheet per cast as the primary reference for every image; add a close-up of the face as the second reference when a face matters (profile shots drift most).

## 3. Base images

- Generate with an image model that accepts references; always attach: identity sheet, the scene/background reference, a pose reference, and (for sequels) the previous base image of the same location so the room/street stays identical.
- Prompt skeleton: *shot type and camera height → who/where in frame (left/right third) → action frozen at the start pose → what is in the background with fixed layout → scale statement (door taller than head, feet planted, no prop overlap) → style line (ink-line illustration, palette, flat shading, no photoreal/3D/gloss) → "no text"*.
- State **geometry explicitly in screen terms**: "taxi on screen-right, she faces screen-right". Models mirror left/right and gaze unless told. Gaze and head direction are the most common errors. Check them first on every image.
- Review each image for: face/outfit identity, scale and perspective (a person must not look 150 cm tall next to a door or kerb), feet on the ground, anatomy (two shoulders, hands), prop overlaps, hallucinated text, and exposed/explicit content. Reject with a reason.
- Insert shots (phone, hands, windows) are cheap. Use the lowest reasoning tier; character shots deserve a higher one. Run up to 3 in parallel.
- **End frames.** For any motion whose *direction or end state* matters (a door opening outward, a person stepping to a mark, a phone screen changing) make an end frame as a *minimal edit* of the start frame (attach the start frame as the first reference and say "keep identical: …; change only: …"). Measure that the unchanged regions really did not change (crop and compare mean absolute difference). A "small" edit that also enlarges a doorway makes the video model open the neighbouring window too.

## 4. Video generation (Flow / Omni / Veo style)

- Mode **frames**: start frame (+ optional end frame). Mode ingredients: references only (less controllable). Use frames.
- Settings used in practice: Omni 1.2 Flash (Flow's default video model since November 2026), 720p, 16:9, 1 output per attempt, as short a length as the cut allows. Read the credit line from the settings popover before every paid action. In November 2026 Omni 1.2 Flash cost 12 credits for 4 s and 24 for 8 s at 720p x1; Veo 3.1 Lite cost 10 and has no resolution or length setting. Prices and models change, so trust the popover over these numbers.
- Omni 1.1 Flash, Veo 3.1 Fast and Veo 3.1 Quality are marked for retirement on December 5, 2026. Do not plan a project around them.
- With the Flow MCP, leave `model`, `resolution` and `duration` out to keep what Flow already has selected. Name the model exactly as Flow shows it when you want a different one.
- Prompt skeleton: *camera (locked / ≤5 % drift) → the single action in order → what must stay identical (room, signs, the other person) → what must never happen (turning around, new objects, text) → style tail*. End every prompt with a fixed tail, e.g. "Keep the exact hand-drawn ink-line illustration look of the image, flat graphic shading, no morphing, no camera shake, no extra people, no text, no subtitles."
- Camera moves must be tiny: "static, or a push-in of at most 3–5 %". An unqualified "slow push-in" can double a person's size in 4 s.
- **Actions go one way, once.** Say "he turns his head to the right once and holds" or "walks steadily in one direction"; models happily turn and come back, walk in place, or reverse.
- Submit 2–3 prompt variants at once (different wording/seeds), judge them together, keep the best, delete the rest. If none passes, one more round with *changed approach* (e.g. add an end frame) rather than the same prompt again.
- Never click generate twice for the same job; keep a ledger (prompt, time, settings, cost) so a restarted operator can resume instead of re-submitting.

## 5. Flow specifics

See the MCP repo's `docs/FLOW_UI_NOTES.md` for UI mechanics. Operational points:
- Download and upscale: card → download menu → 270p GIF / 720p original / 1080p upscaled / 4K. Choosing 1080p starts a server render (~30 s for 4 s) and the file downloads automatically; 3 concurrent upscales worked, start with 3 and drop to 2 on errors.
- Rename the approved cards to the final names (`Cut01` …), trash everything else, **never empty the trash** (it is the recovery path: a rejected card was later restored because the user preferred it).
- Captions are auto-generated and duplicates are common. Identify a card by caption + prompt and confirm by hashing its 720p download against the file the user approved.
- Every output has a sparkle watermark: leave it.

## 6. Failure catalogue (what went wrong and the fix)

| Symptom | Cause | Fix |
|---|---|---|
| Figure looks tiny/huge next to props; door or kerb impossible | scale not stated, camera too far/low | state heights and camera height; regenerate; check with a person-height rule of thumb |
| Person walks away from the thing they should approach | direction described relative to the frame, but the scene is mirrored | give screen-left/right, add an end frame at the destination |
| Gaze points at camera/away from partner | head direction in start image wrong or unconstrained | fix in the base image first, then video; QC frame by frame |
| Walks in place, then turns and walks back | video model loops locomotion | add an end frame further along; "continuous, one direction, never turns"; accept a short use if only the tempo matters |
| Quick glance (head turn and back) comes out as a full body turn or a 1-second stare | models cannot do fast reversals | split into two clips (A: held look, B: head forward) and hard-cut them in the edit |
| Door/window/neighbouring object also opens or changes | start and end frames differ in the neighbour | make the end frame a pixel-faithful edit; measure unchanged regions |
| Garbled small text on phone screens/signs | video models cannot hold small glyphs while an object changes | shoot the screen as flat chroma green and composite real text locally; keep only large, static glyphs |
| Reflection that should stay faint sharpens mid-clip | model treats it as a subject | anchor both start and end frames with equally faint reflections; measure sharpness (variance of Laplacian) per frame |
| Face turns into another person | identity not pinned in the new base image | pass the identity sheet and a reference face explicitly; compare first/middle/last frames to a known-good frame; hard fail on drift |
| Visible vibration marks / sound effects drawn in the clip | illustration style carried into the video | reject. They cannot be removed in the edit |
| Smoke/steam from breath looks like a cigarette | "exhale" prompts | say "no visible breath, smoke or vapour" |
| Bloom/flare washes out a clip | model adds light leaks | state "no bloom"; otherwise choose the clean part in the edit |
| Another person appears / sign text appears | hallucination | add to the negative tail; QC the background regions against the start frame |

## 7. Green-screen inserts

- Make hand/phone shots with the phone screen as a flat pure green (#00FF00) rectangle, nothing else green in the frame; keep the real background. Then key and track in the edit (see `editing.md`) and render the screen content yourself.
- Verify the green stays uniform across frames (sample pixels); drift or flicker breaks the key.
- The double-tap or press timing in the raw clip may be weak. The screen's on/off timing is set in the composite.

## 8. Delivering to the edit

- Final names: `Cut01.mp4 … CutNN.mp4`; split shots as `Cut22a/Cut22b`. Same resolution/fps for all. Keep the base images (`cutNN_base.png`, `cutNN_end.png`) next to them.
- Tell the editor: which cuts are green-screen inserts, which are two-part shots, which cuts have unavoidable flaws (e.g. "walks in place: use short", "bloom 1.7–3 s"), and the usable window of each cut.

## 9. Naming and fixing inside Flow (added Dec 2026)

- **Name every tile by cut as soon as it exists** ("C07 서윤 손 풀림", "LOC 골목 밤"). Generic captions like "Woman embracing man in alley" repeat and become ambiguous. Rename in the media detail view (title field, aria "수정 가능한 텍스트") or with `flow_rename_asset` / `flow_edit_media name:`.
- **Fix or restyle by editing the existing media, not by generating again.** Open the media, press 수정, optionally pick a region (선택 / the object chips), type only what changes. The result becomes a new version in that media's history (기록), the original stays recoverable, and no new tile clutters the grid. MCP: `flow_edit_media`.
- Edit mode resets quality to 사고 수준 보통: set 2K / 높음 again in the settings popover and verify `aria-checked` before submitting.
- A whole-project style change (e.g. photoreal → semi-real webtoon) works as an edit pass: restyle the character portraits and bodies first (캐릭터 page, edit box "무엇을 변경하고 싶으신가요?"), get the look approved, then edit every location and cut with the same style prompt. Edit from the same kind of source (all photoreal, or all already-restyled); the same prompt on different sources gives different strengths.
- Character page: images can be edited in place too; pick the source version from the history panel before editing.
- Mirroring a shot to fix screen direction can be done in the same edit ("First mirror the whole image horizontally so that …; then …").
- Prompts that start with a stable tag ("Cut 07. …") let scripts find media by the prompt shown in the detail view. Match on "Cut 07" without punctuation: some prompts continue with ", flashback".

## 10. Flow frames-mode video in one tab (added Dec 2026)

- Settings popover: 동영상 → 프레임 → 16:9 → model → 720p → 길이 slider (range input, step with arrow keys and read the "N초" label) → x1. The cost line updates live (Omni 1.2 Flash 720p: 12 credits for 4 s). The trigger label then reads "동영상 · 720p · 4초 … x1": check it before every submit.
- The 시작/종료 buttons open a picker with an 애셋 검색 box. Search the tile name and click the button whose text exactly equals it. This is why tiles are named early. The picker closes itself, and the slot shows a chip.
- QA without downloading: open the video's detail view, take the largest `<video>`, pause it, seek to 0/1/2/3/end with `seeked`, and screenshot the element. Jump between media with the rail button (`aria-label` = media name), then confirm the title and the "Cut NN video" prompt before capturing. Do not use "다음 미디어" for this: during the transition, frames from the previous clip get captured.
- If the start image already shows the end state of the action (e.g. already smiling at camera), the model has nowhere to go and often drifts back. Either use the first seconds in the edit, or make the start frame the before state.
- The detail-view rail is virtualized: only media near the current one have buttons, so a jump by `aria-label` can fail for far-away items. To go through every video, filter the grid to 동영상, open the newest, and press "다음 미디어" (JS click). Before each capture, wait until both the "Cut NN video" prompt id and the largest `<video>`'s `currentSrc` have changed.
- In the detail view, the largest `<img>` is a history-panel tile, and the first one is the ORIGINAL version, not the latest edit. To see the current version, use the rail thumbnail or the frame picker.
- Batches of 4–6 frames-mode jobs submitted back to back all finished in about 40 s each.
- Video edit in Flow: the detail view of a video has its own box (이 동영상을 어떻게 수정할지 설명하세요…, Omni 1.2 Flash). The result becomes a new version in the same media's history. It cost 12 credits per edit in Dec 2026, and the UI shows no price: measure the balance before and after. It reliably removes or replaces small *objects* (decorative ❄ snowflake icons went away). It barely changes *motion or timing*: a falling tear and puffs of breath vapor stayed after one or two tries. Change those by regenerating with the negative in the prompt ("no visible breath, vapor or steam"), or by trimming in the edit. Do not keep paying for edit retries.
- QA at 0.5 s steps (9 frames per 4 s clip, as a 3×3 grid, two clips per sheet) caught problems that 1 s sampling missed: breath vapor, decorative snowflakes, a head turn at 0.5 s.

### 10.1 Single-tab 1080p download without touching ~/Downloads (Dec 2026)
- Chrome's own download path always creates a temp `.com.google.Chrome.*` in ~/Downloads, even with Playwright `saveAs` or `Browser.setDownloadBehavior: deny`. If the user forbids files outside the project, do not let Chrome download at all.
- Instead hook the page before clicking the 1080p option: wrap `URL.createObjectURL` to keep each Blob, and `HTMLAnchorElement.prototype.click` to swallow `a[download]` clicks on blob: URLs. Then read the blob in 4 MB slices (base64 via `page.evaluate`) and write it from Node into the project. ~40 s per 4 s clip; no credits spent.
- Open a named media from the grid search box (`input[aria-label='검색']`, Enter, click the first "텍스트 일치" tile); walking the detail rail with 다음/이전 미디어 is slow and misses names.
- Do not compile anything (swiftc etc.) for title cards on a strict-path machine: a compiler crash writes .ips crash reports to ~/Library/Logs/DiagnosticReports. Draw text on an OffscreenCanvas in the existing tab and write the PNG from Node.

### 10.2 Notes from the JUNE v2 run (webtoon look)
- Flow's "프롬프트 상자에 소재 추가" picker only renders recent items: type the asset name into its `input[aria-label='애셋 검색']` before matching the row, or older references (locations, characters) are "not found".
- Omni 1.2 Flash sometimes inserts its own cut (wide → medium) inside a 4 s clip. Put "One single continuous shot from start to end, no cuts, no change of shot size or angle" in every video prompt, and check each download with `ffmpeg -vf "select='gt(scene,0.2)',showinfo"`; if a clip still jumps, use only the frames before the jump at normal speed (never stretch it: see editing.md, frame duplication reads as shake).
- Read expressions, not just motion: a "scarf to his face" clip came back with a contented smile, which reads as comfort, not grief. Fix it with an in-place video edit (12 credits) that names the emotion and says "no smile".
- Present/memory grammar that worked: present = locked or very slow push-in; memory = slow floating move, sepia; a 3-frame cream flash (`fade=t=in:d=0.125:color=0xF2E8D5`) only where a present cut enters a memory, and hard cuts back to the present.
- Flow can reject a whole batch with "비정상적인 활동이 감지되었습니다" (unusual activity; not charged) when many jobs are submitted back to back by automation. Do not try to get around it (no faster retries, no tricks): stop, tell the user, and let them press the retry (↻) buttons themselves or submit later.
- The settings popover remembers the last mode: after video work it opens in video mode without the 사고 수준 row. Click 이미지 inside the popover first, then read the image settings.
- Memory prompts that say "the camera floats" or "handheld" give irregular wobble. Ask for "camera locked on a tripod, perfectly steady" and add no shake in the edit (the user rejects all screen shake).

### 10.3 Flow grid and stills without downloading (Dec 2026)
- The media-type list (전체 미디어 / 이미지 / 동영상 / 캐릭터 / 장면 …) now sits behind the "필터링 및 정렬 옵션" button. `getByText("이미지")` hits a hidden copy and times out; click that button, then the visible `.mat-mdc-list-item` with the text. Set it back to 전체 미디어 afterwards.
- Image tiles in the grid load at 1600x900 (`flow.google.com/asb/…`, readable inside the page with `fetch(src)` → `createImageBitmap`); video tiles are 512x288. A tile's name is the `aria-label` of a button among its ancestors (skip 즐겨찾기 / 프롬프트 재사용 / 옵션 더보기). So thumbnails and title-card backgrounds can be composed on an OffscreenCanvas inside the Flow tab from the original images; only the finished PNG leaves the page, and nothing is downloaded.
