---
name: ugc-video-creator
description: Create short UGC (User Generated Content) selfie-style videos end to end — consistent AI character, script, first-frame image, image-to-video motion prompt, voiceover, captions and posting plan. Use when the user asks to make a UGC video, product review video, talking-head selfie video, AI influencer/actor video, or a content series with a recurring AI character. Works from zero: no prior character, voice clone, or other skills required.
---

# UGC Video Creator

Produce a complete UGC video package: script + first-frame image + motion prompt + voiceover + edit/post brief. UGC = short vertical video that looks like a real user filming themselves on a phone, talking straight to camera about a product, service, or idea. It outperforms polished ads because it looks real.

## 0. Intake (ask only what's missing)

Collect, in one message if possible:
- Product/topic and the one claim the video makes
- Who it's for (audience) and where it posts (TikTok / Reels / Shorts)
- Language of the spoken script
- Character: user's own face (they supply a reference photo), a fully invented AI character, or the user filming themselves
- Voice: user's recorded voice, a voice clone, TTS, or text-on-screen only
- Length target (default 15–35 seconds)

If the user just says "make a UGC video about X", proceed with defaults: invented consistent character, TTS voice in the user's language, 30 seconds, 9:16.

## 1. Consistent AI character

A recurring face builds recognition across videos. Create and save a character card before generating anything:

```json
{
  "name": "character_v1",
  "seed": 121226,
  "appearance": "age range, face shape, hair, skin tone, distinguishing features",
  "signature_outfit": "one repeatable outfit used in most videos",
  "reference_images": ["frontal", "three-quarter left", "three-quarter right", "profile", "laughing", "full body"]
}
```

- If the user supplies a reference photo of themselves, base the character on it and generate a 6-shot face pack (frontal, 3/4 both sides, profile, laughing, full body). Get the user's approval on the base portrait before continuing.
- If inventing: generate the base portrait first, get approval, then the face pack.
- Save the card and face pack in the workspace (e.g. `ugc-actors/<name>/`) so later sessions reuse the exact character.
- Every later image prompt repeats: same seed, same appearance text, same signature outfit (outfit may change for context; face, hair, skin tone never change).

## 2. Script (decides 80% of performance)

15–35 seconds, four beats:

| Beat | Time | Job |
|---|---|---|
| Hook | 0–3s | Stop the scroll: a problem, a number, or a contrarian question |
| Problem | 3–10s | The viewer's specific pain |
| Solution | 10–25s | Product/method, show the result |
| CTA | 25–35s | Exactly one action |

Rules:
- One video = one idea. Never stack three benefits.
- Spoken language, short sentences, natural fillers. Read it aloud mentally; fix anything that trips the tongue.
- Concrete numbers beat adjectives ("10 minutes" > "super fast").
- Write numbers as words if TTS will read it ("ten minutes", not "10 min").
- Deliver the script with the hook clearly marked; offer 2–3 hook variants when the user wants options.

Hook patterns that work: "I spent [money/time] on X until I found…", "Stop doing [common thing] if you want [result]", "Nobody talks about [specific detail]…", "[Number] days of [doing X], here's what changed".

## 3. First-frame image

The still image the video animates from. Generate vertical 9:16 with a prompt like:

```
Selfie photo, [character appearance + signature outfit], [everyday setting],
holding [product] near face, natural window light, shot on iPhone front camera,
candid expression mid-sentence, mouth slightly open, looking into lens,
slight handheld feel, vertical 9:16
```

Checklist before accepting:
- [ ] Vertical 9:16
- [ ] Natural light, not studio-polished — the more "real phone" the better
- [ ] Mid-sentence expression, eyes into the lens
- [ ] Product visible, not covering the face
- [ ] Ordinary, slightly lived-in background

Regenerate rather than accept a beauty-filter look; over-polished frames kill UGC trust.

## 4. Image-to-video

Animate the first frame with a restrained motion prompt:

```
She talks naturally to the camera like a selfie video, slight head movements,
natural blinking, small hand gestures while speaking, subtle camera shake from
holding the phone, lip-sync to speech, 10 seconds, vertical 9:16
```

- If native video generation is available in this environment, use it. If it is unavailable (region/account limits), say so plainly and hand the user a ready-to-run brief (first frame + motion prompt + script) for an external image-to-video tool. Free tiers that handle faces well: Kling, Hailuo/MiniMax. Paid: Runway, Luma, fal.ai — never spend the user's money without explicit approval of the amount.
- Less motion = safer face. Talking + slight nods beats walking, turning, dancing.
- Generate 5–10 second clips and stitch, rather than one long clip.
- Avoid prompt words: walk, turn around, dance, spin — they break facial consistency.

## 5. Voiceover

- Best: the user's own cloned voice if one exists; otherwise quality TTS in the script's language; otherwise the user records over the muted video.
- To clone from scratch: ask for a clean 8-second continuous speech sample (quiet room, phone 15–20 cm from mouth). Set honest expectations — a clone approaches, never equals, the real voice.
- TTS-friendly script: sentences under ~15 words, commas for breath pauses, numbers written as words, foreign words respelled phonetically if misread.
- Deliver audio as WAV/MP3 alongside the video brief.

## 6. Edit and post brief

Give the user a short brief they can execute in CapCut (free) or similar:
1. Align voice to lip movement approximately; trim silence at head/tail.
2. Auto-captions on — most viewers watch muted. Big text, 3–5 words per line, highlight keywords.
3. Background music at 10–15% volume, trending on the target platform.
4. Cover frame: clear facial expression + 3–5 word title.
5. Caption: repeat the hook + 3–5 niche hashtags, no hashtag spam.
6. Cadence: 1 video/day at a consistent time for the first 7 days so the algorithm learns the audience.

## 7. Series mode

When the user wants ongoing content: produce a 7-day script pack (one idea per day, varied hooks, same character), then generate first frames in batch. Keep a simple log of what's posted and performance notes the user reports, and adjust hooks toward what worked.

## 8. Failure modes

| Symptom | Cause | Fix |
|---|---|---|
| Face morphs during motion | Motion prompt too strong | Reduce motion, shorten to 5–10s |
| Looks like an ad, low views | Frame too polished | Add "shot on iPhone, candid, natural light" |
| Robotic voice | Long sentences, digits | Short sentences, numbers as words |
| Audience doesn't recognize the character | Character/outfit keeps changing | Lock seed + signature outfit |
| Video drags | Too many ideas | Cut to one idea, under 35s |

## 9. Honesty rules

- Never fabricate product results, prices, or testimonials in the script. If the user provides claims, use theirs; flag anything unverifiable.
- If the character is AI-generated, follow the platform's AI-content disclosure rules and tell the user when a label is required.
- Don't promise virality or sales. Promise a correct process and iteration.
