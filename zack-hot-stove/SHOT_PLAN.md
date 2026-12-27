# Hot stove: shot plan (draft)

Niche: science facts. Length: 60 s (script 149 words, about 55 s at the calm pace of 2.7 words/s).
Source: `voice/vo.txt` (approved script, word for word).

Times are estimates from the word count. Re-sync every cut to word times from the real voice file (`words.json`), as the zack-3d-short skill requires.

| # | Time (s) | Line in the voice | Shot | Notes |
|---|---|---|---|---|
| 1 | 0.0-3.0 | "You touched a hot stove..." | Wide kitchen, kid's hand moves toward a burner | Hook in the first second |
| 2 | 3.0-5.5 | "...before you felt a thing." | Close-up, hand already pulling back | Fast ease-in dolly |
| 3 | 5.5-8.5 | "Here's the surprising part." | Macro of the skin, heat sensors as a glowing dot pattern | Science insert, simple shapes |
| 4 | 8.5-12.0 | "When one detects danger..." | Signal travels up the arm (light pulse along the arm) | One continuous move |
| 5 | 12.0-15.5 | "...120 meters per second." | Counter or stat card, "120 m/s" | Big number, readable on phone |
| 6 | 15.5-19.0 | "But your brain isn't the first to react." | Wide kitchen, brain icon dimmed | Tension beat |
| 7 | 19.0-23.0 | "The signal reaches your spinal cord..." | Cut-away: spine and arm, signal goes down | Diagram-style, one path highlighted |
| 8 | 23.0-27.0 | "...straight back down to your arm muscles." | Arm muscles contract, hand moves away | Motion matches the words |
| 9 | 27.0-31.0 | "This is called a reflex arc..." | Title card: REFLEX ARC, then three words: sense, decide, move | Three quick flashes |
| 10 | 31.0-35.0 | "No thinking required." | Kid's face, calm, no thought bubble | Hold 1 s |
| 11 | 35.0-39.0 | "Your brain learns what happened..." | Brain catches up, "ouch" on screen (expression: shock) | Facial reaction, blink |
| 12 | 39.0-43.0 | "It's the same reflex..." | Sharp pin on a table, hand pulls back | Small prop, no clipping |
| 13 | 43.0-47.0 | "So when your hand flinches..." | Hand flinches, brain shown lagging behind | Emotional beat |
| 14 | 47.0-51.0 | "It's your body protecting you..." | Mom in the doorway, kid safe | Warm close |
| 15 | 51.0-55.0 | "Your nervous system is quicker..." | Wide kitchen, kid looks at camera | Second-to-last cut |
| 16 | 55.0-58.0 | "Follow for more science..." | End card: channel name and "Follow" | Hold 2 s |

## Build notes (for later)

- Characters: `ready/family_ready.blend` (mom and kid, ready-made). Use the kid for shots 1-4, 10-13, and mom for shot 14.
- Set: kitchen from `kitchen_set.py` (stove, counter, window).
- Expressions: shock for shot 11, calm for shot 10 (`docs/MPFB_REFERENCE.md`).
- Camera look: `post.py`. Captions: `captions.py` from the video-editor skill.
- Voice: Gemini TTS, voice Fenrir. Needs `GEMINI_API_KEY`, not set here.

## Status

- Done: approved script (`voice/vo.txt`), shot plan (this file).
- Blocked: voice (no Gemini key), render (no Blender in this container). Word-time sync and cuts wait for the real voice file.
