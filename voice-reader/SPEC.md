# CastReader: Project Spec

*Working name. An Android app that turns your PDFs into a full-cast audiobook.*

## 1. The goal in one paragraph

Open any PDF (later EPUB too) on a Galaxy S25+ and hear it read like a produced
audiobook: a narrator voice plus a different voice for each character. Before a
book or before any chapter, you **cast** the characters by choosing a voice and a
personality ("tone") for each. The casting can be changed at any time. Everything
runs **free and offline on the phone**: no subscriptions, no paid voice services,
no account.

## 2. Decisions made so far

| Question | Decision |
|---|---|
| Phone | Samsung Galaxy S25+ (Snapdragon 8 Elite, 12 GB RAM). It can run high-quality voice models on the phone itself. |
| Computer | MacBook. It's optional for building the app and is used later for **Studio Mode** (Stage 4). |
| Instant playback or wait for quality | **You choose each time you press play:** "Listen now" or "Prepare chapter" (see §5). |
| Book formats | Mostly PDF now. **No separate PDF→EPUB converter is needed.** The app converts every file into its own clean internal book format (§4), which does the same job. EPUB import comes later and feeds the same format. |
| Emotion control | Set once for each character up front, adjustable later. Changes per line are optional and come later. |
| Who builds what | Claude writes all the code. **GitHub builds the app automatically** (free), and you download it to your phone. You never need to compile anything. |
| Cost | $0. Every library and voice model is free and open source (§8). |

## 3. How you'll use it (the user flow)

1. **Library screen:** tap **+**, pick a PDF from your phone. It appears as a book card.
2. **Processing (one time per book):** the app pulls out the text, cleans it,
   finds the chapters, and finds the dialogue and characters. A progress bar shows
   while this runs.
3. **Cast screen:** a list of the characters found, for example *Narrator, Elena,
   Marcus, Old Tom…*. For each one:
   - pick a voice (tap ▶ to hear a sample line),
   - pick a tone preset (*Neutral, Warm, Gruff, Nervous, Cold, Cheerful, Elderly,
     Childlike…*),
   - fine-tune it with sliders: **speed, pitch, volume** and **voice blend**, which
     mixes two voices into a new one.
   - You can also rename characters or merge duplicates ("Tom" = "Old Tom").
4. **Before a chapter (optional):** a "Recast this chapter?" prompt lets you
   change voices for that chapter only.
5. **Press play** and choose **Listen now** or **Prepare chapter**.
6. **Player:** the current sentence is highlighted, the speaker's name is shown,
   and you get play/pause, skip ±30 s, next/previous chapter, playback speed, a
   sleep timer and bookmarks. It keeps playing with the screen off and has
   lock-screen and Bluetooth controls.
7. **Fixing mistakes:** long-press any line and choose "Who's speaking?" to
   reassign it. The app remembers your fix.
8. It saves your place in every book, and each book keeps its own cast.

## 4. How it works inside

```
PDF ─▶ Text extraction ─▶ Cleanup ─▶ Chapter detection ─▶ Segmenting
        (PdfBox / OCR)    (headers,    (CHAPTER 1, ONE,     (narration vs
                           page #s,     Prologue, big        "dialogue")
                           hyphens)     headings)                 │
                                                                  ▼
Player ◀── Audio cache ◀── Voice engine ◀── Cast + tone ◀── Speaker detection
(highlight,  (per chapter)   (Kokoro /       (your choices)   ("said Marcus",
 background)                  Piper)                            turn-taking)
```

**Internal book format** (stored on the phone, never uploaded):

```
Book ─ title, author, source file
 └ Chapter[] ─ title
     └ Segment[] ─ text, type (NARRATION | DIALOGUE),
                    speakerId, emotion (NEUTRAL, WHISPER, SHOUT, SAD, ANGRY, …)
Character ─ id, name, aliases[], voiceId, tone settings
```

### Scanned PDFs

If a page has no text layer (it's just a photo of the page), Google ML Kit's free
on-phone text recognition reads it. This is slower but automatic.

### Speaker detection (Stage 2)

This is rule-based and runs on the phone:

- Text inside quotes (`"…"`, `“…”`, `'…'`) is dialogue.
- Attribution nearby, such as *"…," said Marcus* / *Elena whispered, "…"*, names the speaker.
- Unattributed lines follow back-and-forth turn-taking between the last two speakers.
- Names are collected across the book. Pronouns ("she said") resolve to the most
  recent matching character.
- Anything uncertain is marked, so you can fix it quickly on the cast screen.

### Emotion detection (Stage 3)

Speech verbs and punctuation set the emotion of a line automatically:
*whispered/murmured* → WHISPER, *shouted/yelled/!* → SHOUT,
*sobbed/sighed* → SAD, *snarled/hissed* → ANGRY. Each emotion maps to speed,
pitch, volume and pause adjustments on top of the character's own tone.

## 5. "Listen now" and "Prepare chapter"

| | Listen now | Prepare chapter |
|---|---|---|
| Starts | Within about 1–2 seconds | After the chapter renders (roughly 1–3 min per chapter on an S25+, to be measured) |
| How | Generates a few sentences ahead while playing | Renders the whole chapter first and saves it |
| Quality | Faster voice model settings | Highest-quality model settings, even volume, smoother pauses between speakers |
| Afterwards | Not saved (or saved as it plays) | Saved. Replaying, skipping around and offline use are instant. |

You'll also have **"Prepare the next chapter while I listen"**, so later chapters
are usually ready by the time you reach them.

## 6. Voices

- **Main engine:** **Kokoro** (82M-parameter model) running through
  **sherpa-onnx**. It sounds very natural and comes with about 50 built-in voices
  (male and female, US and UK accents and more).
- **Extra variety:** **Piper** voices (hundreds of free voices) can be added as
  optional downloads.
- **Custom voices:** blend two Kokoro voices, for example 70% "Michael" and 30%
  "Fenrir", to make a voice that's unique to a character.
- **Tone sliders:** speed, pitch, volume and pause length.
- Voice models download once on first launch (about 100–350 MB) and then work
  offline.

### What the phone version can't do, and the plan for it

The free voices that run on a phone can't truly *act*. A voice can't really sob
or seethe, and we imitate emotion with pitch, speed and volume. Real acting
needs larger models (**Chatterbox**, which has an emotion-intensity setting, and
**IndexTTS2**, which has emotion control). Those run on a Mac, not a phone. That's
Stage 4.

## 7. Build stages

Each stage gives you a working app.

### Stage 1: Reader
- Import PDFs; extract the text (OCR as a fallback for scanned pages)
- Clean up headers, footers, page numbers and words split across lines
- Detect chapters, with a chapter list you can edit
- Read with **one** narrator voice using Kokoro, choosing from all voices
- Listen now and Prepare chapter
- Player: highlighting, background play, lock-screen controls, speed, sleep timer
- Library that saves your place in every book
- **Done when:** you can import one of your real PDFs and listen to a whole
  chapter with the screen off.

### Stage 2: Cast
- Separate dialogue from narration and detect speakers
- Character list: rename and merge characters, reassign lines
- Cast screen with voice previews and tone presets
- Different casts for different chapters
- Voice blending
- **Done when:** a novel plays with different voices for the narrator and at least the main characters.

### Stage 3: Director
- Automatic emotion tags for each line, with emotion presets
- Fine-tuning a character's tone, with live preview
- Optional: change the emotion of a single line
- Pause and pacing controls (paragraph breaks, scene breaks)

### Stage 4: Studio (Mac)
- A free Mac program (Python and Chatterbox, on Apple Silicon) that takes a book
  and cast exported from the phone and renders a fully expressive version
- The result goes back to the phone (through a shared folder or a USB cable) and
  plays in the same player
- Export as a standard `.m4b` audiobook file with chapter markers

### Later ideas
EPUB import, export to audiobook files, an on-phone AI model for better speaker
detection, background music and sound effects.

## 8. Free tools (all open source)

| Part | Tool | License |
|---|---|---|
| Language and UI | Kotlin, Jetpack Compose | Apache 2.0 |
| PDF text | PdfBox-Android | Apache 2.0 |
| OCR | Google ML Kit Text Recognition (on-phone) | Free to use |
| Voice engine | sherpa-onnx | Apache 2.0 |
| Voice model | Kokoro-82M | Apache 2.0 |
| Extra voices | Piper voices | Mostly MIT or CC (each voice has its own license) |
| Audio playback | AndroidX Media3 (ExoPlayer) | Apache 2.0 |
| Pitch and speed without the "chipmunk" effect | Sonic | Apache 2.0 |
| Studio Mode (Mac) | Chatterbox | MIT |
| Building the app | GitHub Actions (free for public repos) | — |

## 9. How you'll install it (no coding needed)

1. Each time Claude pushes code, GitHub builds the app automatically.
2. On your phone, open the repo's **Actions** tab, then the latest green run, then
   download **CastReader-apk**.
3. Unzip it and tap the `.apk` file. Android asks once for permission to
   "install unknown apps" for your browser or Files app. Allow it.
4. Open CastReader. On first launch it downloads the voice models (use Wi-Fi).

Optional: Android Studio on your Mac gives a "run on phone over USB" option. It's
not required.

## 10. Privacy and limits
- Books are processed and stored **only on your phone** and never uploaded. Book
  files must **never** be committed to the GitHub repo. It's public: anyone can
  see the code, but nobody can see your books.
- DRM-protected books (Kindle, Google Play Books purchases) can't be opened.
- Speaker detection will be roughly 80–90% right on typical novels. Fixing lines
  is quick, and the app remembers your fixes.
