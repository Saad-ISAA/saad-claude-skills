# Video — direct it, never write a model's syntax

A video is the most expensive thing you make and the easiest to get wrong. Decide what it is for,
write what happens, let Miraclus word it for the model, and read the dry run before anything is
charged.

## The split: you write the content, the server writes the syntax

Every model reads a request differently (MiniMax H3 wants labelled sections and `<Picture 1>`
tags; Wan reads *Image 1*; HappyHorse `[Image 1]`). Never write those yourself. Give
`studio_direct_video` the request in plain words; it returns a **brief** (task, beats, camera,
sound, references) and the words each model would be sent. Edit the brief if needed, then pass it
to `studio_render_video` as `brief`. A plain `prompt` is sent as written: use it only for a quick
one-liner.

## A good request (what to put in the words)

| Part | Example |
|---|---|
| Result and purpose | "A 10-second vertical ad for our neem soap, ending on the bar" |
| What happens, in order | "Morning light crosses the table; a hand sets neem leaves beside the bar; the camera settles on it" |
| Camera, in plain words | "slow push in", "the camera circles", "wide, then close on her hands" |
| Takes | "one unbroken take" or "three shots" (`continuity` one_take / shots for a plain prompt) |
| Sound, in the same request | "soft room sound, a kettle, no music"; a line said: who says it, word for word |
| What each reference is for | "the bar from picture 1, exactly"; "the camera move of clip 1, not its content" |
| What stays out | words on screen and logos (the end card does them, in code) |

Brand rules from the kit still apply: no claims the kit's facts don't support, the kit's banned
words, the brand's own look. Read `brands_get_kit` first.

## Starting points

- **A template** (`studio_list_templates`): product reveal, teaser, lifestyle, unboxing, close-ups,
  food hero, before/after, place walk-in, screen showcase, event, cinematic story, music video.
  Fill its photo and words; it is already directed for its models.
- **A Studio piece's picture** as the first frame (`first_frame_asset_id`), or several keyframes
  (`keyframes`, `way`).
- **Dialogue scenes** are not templates: write who says what in the request and let the director
  keep it in the brief.

## Read the dry run (`confirm=false`) before every render

| Field | What to check |
|---|---|
| `credits`, `duration` | The real length the model makes (it may snap) and the price. Quote it to the person. |
| `size` | The frame it really makes (MiniMax H3's 1080p is 768x1344). Say so if a bigger frame was expected. |
| `models[]` | Every model's price, length and size; `available: false` with `code: quota_exhausted` means the Qwen plan is out until `resets_at`: use MiniMax H3 (self-hosted, no quota). |
| `aspect_mismatch` error | Wan and HappyHorse make the video in the first frame's shape. Pass `fit_frames` (crop, pad, keep), or extend the picture first (`images_extend_image`). |
| `end_card_seconds` | 0 means no end card. Ask for one with `end_card` (words; no headline needed: the logo carries the name, the kit's tagline is added). |

Then `confirm=true` only after the person agrees to that price and model. Paid renders are never
retried on a whim: a failed one is refunded, a duplicate is charged.

## While it renders

`studio_render_video` returns at once with a `video_id`; poll `studio_video_status`. A long tool
call that answers `still_working` is called again with exactly the same arguments: it joins the
running call and never charges twice. A failure's `error.code` says what to do
(`quota_exhausted`: switch to the `models` it lists; `model_busy`: wait `retry_after`).

## After

Watch it (`boards_open_video` or the Library) before showing it: cuts where one take was asked,
the product changed, words drawn into the picture. Shorten, retitle or add music in the video
editor (`edits_*`), not with a re-render.

## Red flags

| Thought | Reality |
|---|---|
| "I'll write it in H3's format myself" | The server does it per model; yours breaks on the next model. |
| "The quote offered Wan, so it works" | Check `available`; the plan may be out of quota. |
| "1080p means 1080x1920" | Read `size`. |
| "It timed out, I'll ask again with a better prompt" | That starts a second paid render. Call it again unchanged. |
| "Put the brand name in the video" | Words are the end card's job; the model misspells them. |
