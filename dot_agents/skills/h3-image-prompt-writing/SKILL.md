---
name: h3-image-prompt-writing
description: Write prompts for MiniMax-H3-Image text-to-image generation and image editing, and optionally render them through the MiniMax API. Also writes MiniMax-H3 video prompts (text-to-video, image-to-video from a first frame, first-and-last-frame, and last-frame tasks, with dialogue and sound). Use when the user wants an image such as a poster, infographic, chart, product shot, UI screen, character, scene, storyboard or grid, wants to improve an image prompt, wants to edit, combine or restyle reference images with MiniMax-H3-Image, or wants a video prompt where things move, animate or speak.
---

# MiniMax-H3-Image Prompt Writing

MiniMax-H3-Image renders best from a complete description of the finished image: what the image is
for, what is in it and where, how it looks, and every word that appears on it. This skill turns a
short request into that description, for text-to-image and for editing with up to 16 reference
images, and can send the result to the MiniMax API.

## Workflow

1. **Pick the task.** Use text-to-image when there are no input images. Use editing when the user
   supplies images to change, combine or borrow from. Use video when the request is about motion,
   animation, or a scene that develops over time ("flies down", "animates", "the camera pushes
   in"). Read the matching guide and its examples before writing:
   - [references/t2i-en.txt](references/t2i-en.txt) for text-to-image.
   - [references/edit-en.txt](references/edit-en.txt) for editing. Look at every input image, in
     the order supplied.
   - [references/video-en.txt](references/video-en.txt) for video. Pick the video task by the
     images supplied: T2VA (none), I2VA (one, the first frame), FL2VA (two, first and last),
     L2VA (one, the last frame).
   - [references/video-ref-en.txt](references/video-ref-en.txt) for video in **full-reference
     mode**: use it when the reference assets (people, scenes, audio, a source video) must be
     tracked as `<Subject N>` / `<Picture N>` / `<Video N>` / `<Audio N>` labels across the
     prompt. It replaces the alignment instruction and three-field body with the six-section
     format (`subject_definitions`, `summary`, `retention_analysis`, `detailed_description`,
     `overall_soundscape`, `non_diegetic_music`).
2. **Plan the image** in this order: purpose and deliverable, overall layout, aspect ratio, the
   subjects and what they are doing, the visual style, the text. For video, also plan the duration,
   the shot list, what moves and when, and any dialogue or sound. Fill ordinary gaps yourself; a
   short idea is enough. Write requested copy yourself, mark example data as illustrative and keep
   an unseen asset as a named reference. Ask only when a missing fact would make the prompt wrong,
   such as a chart of the user's own figures with none given.
3. **Write the prompt** with the rules below and the guide.
4. **Check it** against the request with the [final check](#final-check).
5. **Deliver** it in the [output format](#output-format). When the user asks for the image itself,
   [render it](#rendering-the-prompt). If `MINIMAX_API_KEY` is not set, deliver the prompt and say
   that setting the key lets the skill render it.

## Writing rules

### Basic description

- **Task before style.** Open with what the image is and what it is for, then the main people or
  objects and their state or action. Style comes after.
- **Layout before details.** Give the number of subjects, their positions, the viewpoint and the
  empty space. For dense content, name the regions first and then fill each one: "a title across
  the top; below it, a photo on the left and three short paragraphs on the right."
- **Style through visible details.** Write color, material, light and texture, such as "soft side
  light, brushed-metal reflections, generous white space", instead of words like "premium" or
  "high-end". Keep the details that matter and drop contradictory ones.

### Text and information

- **Quote every word that appears.** Put the complete text in quotes, in its own language and with
  its spacing as given, together with its position, size hierarchy and line breaks. When the user
  wants you to write the copy, write the actual words.
- **Say when there is no text.** In a text-to-image prompt, add "The image contains no text,
  letters or numbers." so the model does not add titles, labels or decorative lettering. In an
  edit, say that no other lettering is added, so text in the source image is kept.
- **Get data right.** For charts, academic figures and educational images, give exact values,
  units and relationships, and the time range for anything that changes over time. Mark example
  data as illustrative and never present invented numbers as real.

### Reference images and editing

- **Name the inputs.** Refer to the images as `<Picture 1>`, `<Picture 2>`, ... in the order they
  are supplied.
- **Give each reference a role.** Say what each image contributes, what must stay consistent and
  what may change. When only a color is borrowed, say that the reference's shape and material are
  not.
- **Separate what changes from what stays.** Locate the target by position or features, describe
  what it becomes and how far the change reaches, then name what is preserved: "the cup on the
  left becomes blue; its shape, material, position and size stay the same."
- **Describe the finished result.** Say whether something is moved, copied, replaced or removed,
  and what fills the space a removed object leaves. When text or data changes, give the complete
  new content and say whether the original layout and chart structure stay.
- **One clear goal per round.** In multi-round editing, name the image used in this round, what
  changes and what stays. Avoid references like "the one from before".
- **Grids by rows and columns.** Write "2 rows and 3 columns" or "3×3 (rows × columns)", not
  "2×3". Describe irregular layouts directly, such as "3 panels on top and 2 below", and address
  one cell as "row 2, column 1".

## Video prompts

Video prompts follow `references/video-en.txt` exactly, or `references/video-ref-en.txt` for
full-reference mode; the rules below are the summary. The basic-mode
prompt has two parts: an image-alignment instruction (except T2VA), then the three core fields
`integrated_multimodal_description`, `overall_soundscape`, `non_diegetic_music`.

- **Alignment instruction first.** I2VA: `For the target video, at 0.00 seconds into the target
  video, <Picture 1> (from [Shot 1]) is fully referenced.` FL2VA/L2VA: `How the reference
  pictures align with the target video — ...aligns with the S.SS-second mark...`, with the
  effective duration formatted to exactly two decimals and the shot index `N` matching the real
  final shot. One blank line, then the core fields.
- **Timeline body.** `integrated_multimodal_description` describes visuals, actions, shots,
  speakers and diegetic sound along the timeline. `[Shot 1]` opens with the visual style
  (`Live-action`, `2D-animated`, ...) and initial composition and carries no timestamp; later
  shots start with a strictly increasing cut time, e.g. `[Shot 2] At 00:03.500, the camera cuts
  to...`. For keyframe tasks, anchor to the reference images instead of re-describing them:
  I2VA develops forward from the first frame, FL2VA describes the motion path between the two
  frames, L2VA infers a plausible opening and converges onto the last frame.
- **Camera motion** is motion type + amplitude + speed in natural English ("the camera pushes in
  with small amplitude at slow speed toward..."); omit medium amplitude and normal speed.
- **Speakers** keep stable IDs `(S1)`, `(S1,S2)` across shots. Identity and delivery sit outside
  `<d>`; inside `<d>` only the language tag and the user's exact words, verbatim: `says: <d>
  [English] I get off at the next station.</d>`. Voiceover uses `says in an off-screen
  voiceover` followed by "while his lips remain completely closed". Cross-cut lines use
  `<scenetrans>`, truncation `<cutoff>`.
- **On-screen text** appears in English double quotes, verbatim, untranslated.
- **Speakers bound to a referenced subject** (full-reference mode only) carry both labels:
  `<Subject 2> (S1) turns and says, <d>...</d>`; `(Sx)` marks the actual speaker, `<Subject N>`
  the referenced content.
- **Full-reference mode.** When the user asks for it, or the request must track reference assets
  (a character from an image, a source video to edit or continue, audio to reuse or reference),
  write the six-section format from `references/video-ref-en.txt` instead: `subject_definitions`
  (one line per tracked label, with role and key features), `summary` (task-type prefix such as
  `[keyframe completion]` or `[reference generation + audio reuse]`, then the main reference
  relationships), `retention_analysis` (one line per label with a fixed marker: `fully_preserved`,
  `partially_preserved`, `attribute_transfer`, `weak_reference`; audio adds `fully_copy`,
  `partially_copy`, `reference`), then `detailed_description` — same shot/camera/speaker rules,
  but the style opening goes **before** `[Shot 1]` and labels are inserted at first appearance.
  In this mode there is no alignment instruction and no `integrated_multimodal_description`.
- **`overall_soundscape`** is 1-4 sentences of ambient, action and non-verbal human sound (no
  dialogue or diegetic music). **`non_diegetic_music`** is 1-3 sentences of audience-only music
  by instrumentation, tempo and dynamics, or `N/A`. `overall_soundscape: N/A` only for requested
  total silence.

## Output format

Give the prompt in a text block, followed by the aspect ratio:

````text
```text
<the prompt>
```

Aspect ratio: 3:4
````

- Write the description in English. Text that appears in the image keeps its own language.
- Text-to-image prompts are one or more flowing paragraphs. Edit prompts are one paragraph in the
  order the edit guide sets out: source definitions, then the target and each source's role, then
  the changed details.
- The aspect ratio is width:height between 1:3 and 3:1. Keep a ratio the user gives, or use the
  nearest allowed one and say so when it is outside that range; otherwise choose it from the
  layout. For an edit that keeps the input's framing, use the input's ratio.
- Video prompts are delivered as one text block in the two-part structure above, with the
  intended duration in seconds stated next to it; the aspect ratio applies only when the user
  gives it.
- A full-reference-mode video prompt is delivered as the six labeled sections in their fixed
  order (`subject_definitions`, `summary`, `retention_analysis`, `detailed_description`,
  `overall_soundscape`, `non_diegetic_music`), with the intended duration stated next to it.
- When the user asks for options, give up to three prompts with clearly different takes, each with
  its own aspect ratio.

## Rendering the prompt

[scripts/generate.py](scripts/generate.py) renders images only; do not send video prompts to the
image endpoints. Video prompts are delivered as prompt text.

### MiniMax API

[scripts/generate.py](scripts/generate.py) sends a prompt to the MiniMax API and saves the images.
It uses only the Python standard library. The user sets the key in `MINIMAX_API_KEY`, and
`MINIMAX_API_BASE=https://api.minimax.cn` for the China platform; the script defaults to
`https://api.minimax.io`. Do not change either variable.

Save only the prompt text, without the "Aspect ratio" line, to a file and pass the ratio
separately:

```bash
# Text-to-image
python3 scripts/generate.py --prompt-file prompt.txt --aspect-ratio 3:4 --out poster

# Editing: images in <Picture N> order, as local files or URLs
python3 scripts/generate.py --prompt-file edit.txt --image room.jpg --image sofa.png \
  --aspect-ratio 4:3 --out room_edit
```

- For text-to-image the script sets `disable_prompt_enhanced: true`, so the API renders the
  prompt as written at the given aspect ratio. Pass `--enhance` to let the API expand a short
  prompt instead; it then also chooses the ratio when none is given.
- The API always expands editing prompts. Pass the aspect ratio for edits too; without it the API
  chooses one. It accepts up to 16 images in JPG, PNG, WebP, HEIC or HEIF, each at most 64 MiB with
  sides of 128 to 8192 pixels.
- The output area defaults to `4K`, which gives the best results. `--area 2K` or `--area 1K` is
  faster.
- `--n` asks for up to 10 images per request. Dense text, charts and diagrams vary from run to
  run, so render two to four of them and keep the best.
- Each image is saved as `<out>_<i>.png`. When the API expanded the prompt, the expanded text is
  saved next to it as `<out>_<i>.revised.txt`.

### Your own deployment

On a local SGLang server, send the prompt as `prompt` and a `size` (`WIDTHxHEIGHT`) for the
aspect ratio from the [Sizes table](https://github.com/MiniMax-AI/MiniMax-H3-Image#sizes); the
other fields are under
[Request Parameters](https://github.com/MiniMax-AI/MiniMax-H3-Image#request-parameters), and
vLLM-Omni's differ slightly, see the [vLLM-Omni recipe](https://recipes.vllm.ai/MiniMaxAI/MiniMax-H3-Image).
A local server does not expand prompts, so a prompt written with this skill takes the place of
that step.

## Final check

- Every word that appears is quoted and spelled exactly as given, and no text is added when none
  was asked for.
- Counts, positions, left and right, foreground and background, and contact between people and
  objects match the request.
- Values, units and labels are correct and complete.
- Each reference image has a role, and what is preserved is named.
- The aspect ratio fits the layout.
- No vague quality word remains where a visible detail can say it.
- For video: the alignment instruction is the first line with the duration at two decimals and
  the correct shot index; shot cut times strictly increase inside the duration; speaker IDs are
  stable; dialogue is verbatim inside `<d>`; the soundscape and music fields avoid each other's
  content.
- For full-reference video: every label used later is defined once in `subject_definitions`; the
  `summary` prefix matches the real asset roles; every defined label has a `retention_analysis`
  line with a valid marker; `detailed_description` inserts labels at first appearance with the
  style opening before `[Shot 1]`.
