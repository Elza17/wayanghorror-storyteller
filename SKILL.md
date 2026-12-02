---
name: kelir-storyteller
description: Create shadow-puppet (wayang kelir) style 2D horror, mystery, and folklore stories, modular 6-part video scripts, and programmatic Remotion or SVG/Canvas animations. Use whenever the user asks to create a Kelir Malam style video, shadow silhouette storytelling, Indonesian urban legend micro-fiction, modular Shorts-to-long-form horror scripts, or backlit 2D vector puppet scenes.
---

# Kelir Storyteller

Produce atmospheric 2D shadow-puppet (*wayang kelir*) horror, mystery, and folklore videos from concept to code. This skill structures stories into modular 6-part chapters suitable for both vertical Shorts and horizontal compilations, paired with warm backlit silhouette visuals, dynamic rack-focus depth, and dual-color narrator/dialogue captions.

## When to Use

- Writing Indonesian folklore, urban legend, or atmospheric horror/mystery scripts designed for short-form episodic series or long-form compilations.
- Generating programmatic 2D silhouette video compositions in Remotion (React/TypeScript + SVG) or interactive HTML5 Canvas/SVG animations.
- Designing storyboards, JSON scene manifests, audio/foley cues, or dual-color subtitle pipelines in a backlit shadow-play aesthetic.

## Step 1: Structure the Modular 6-Part Script

Design every narrative as 6 interconnected chapters of 130 to 150 words each (roughly 55 to 60 seconds per chapter when narrated at a calm, suspenseful pace). This modular architecture lets each chapter stand alone as a vertical Short/TikTok while stitching seamlessly into a 6-minute horizontal video.

1. **Part 1 - The Encounter & Rule:** Establish the late-night setting, introduce the ordinary protagonist, present the uncanny phenomenon, and state the strict taboo or rule (e.g., never ask a specific question, never look back).
2. **Part 2 - The Routine & Anomaly:** Show the protagonist following the routine while noticing small, unsettling physical details (unexplained wetness, impossible measurements, recurring midnight passersby).
3. **Part 3 - The Escalation & Reveal:** Introduce a ritual object or climax on the seventh night that reveals the true target or purpose of the phenomenon.
4. **Part 4 - The Intervention & Lore:** Have the protagonist intervene to save someone, then consult an elder or local knowledge keeper who explains the origin curse and how to resolve it.
5. **Part 5 - The Journey & Temptation:** Depict the protagonist escorting or fulfilling the spirit's unfinished business while resisting direct verbal bait that would break the taboo.
6. **Part 6 - The Resolution & Aftermath:** Complete the symbolic rite at the threshold, lift the curse silently, and close with a quiet morning-after image confirming normalcy has returned.

### Script Formatting Rules

- Separate every line strictly into `narrator` (third-person descriptive prose) or `dialogue` (spoken lines with an explicit `speaker` name). Keep dialogue sparse and punchy so silence carries the tension.
- Embed concrete foley cues in brackets (such as `[SFX: metal scraping on dry asphalt]`, `[SFX: slow water droplets]`, `[SFX: distant night crickets]`) because minimalist sound design drives the dread more than background music.
- End Parts 1 through 5 on a sharp visual or narrative micro-cliffhanger at the 55-second mark to maximize retention.

## Step 2: Apply the "Estetika Kelir" Visual System

Replicate the look of a traditional Indonesian leather shadow-puppet screen (*kelir*) lit by an oil lamp (*blencong*), avoiding raw generative-AI video morphing in favor of crisp, layered vector silhouettes.

- **Backlit Color Palette:** Use a warm radial gradient from `#E89B48` (amber core) through `#C46D24` (burnt sienna midtone) to `#1A0E06` and `#080402` (deep vignette edges).
- **Jointed Vector Silhouettes:** Render characters and props in near-black (`#0A0604`) with subtle rim highlights (`#F5B971` at 15% opacity) on edges facing the light source. Split human figures into articulated SVG groups (`torso`, `head`, `upperArm`, `foreArm`, `thigh`, `shin`) so limbs animate smoothly with `interpolate()` or `spring()`.
- **Three-Layer Rack Focus:** Organize every scene into `background`, `midground`, and `foreground` containers. Apply CSS `filter: blur(4px)` to inactive layers and smoothly animate blur to `0px` on whichever character or object is currently the narrative focus.
- **Atmospheric Motion:** Add slow drifting dust or insect particles (*laron*) around streetlamps, subtle ground mist along the lower 15% of the frame, and occasional top-down or low-angle silhouette shifts.

## Step 3: Enforce Typography & Dual-Color Captions

Consistent, high-contrast typography keeps viewers anchored without obscuring the silhouette action.

- **Persistent Top Header:** Display a short 2-to-3-word thematic title centered near the top (`top: 36px`, uppercase, `letter-spacing: 0.15em`, color `#F5DEC4`, opacity `0.8`).
- **Dual-Color Bottom Subtitles:** Position captions centered near the bottom (`bottom: 48px`, max-width `80%`, subtle dark text-shadow for readability):

  - **Narrator lines:** Clean sans-serif (`Inter` or `Plus Jakarta Sans`), regular weight, solid white (`#FFFFFF`).
  - **Character dialogue:** Render the uppercase `speaker` label (`12px`, `#D9B382`, `letter-spacing: 0.12em`) directly above the spoken line, and style the dialogue text in pale warm gold (`#F7D98C`) with *italic* emphasis.

## Step 4: Build & Render the Output

Choose the output artifact based on the user's goal:

- **Story & Production Bible:** Output the 6-part script formatted as structured JSON matching `references/story-schema.json`, including speaker tags, camera angles, focus layers, and SFX cues.
- **Remotion Video Project:** Scaffold a React/TypeScript composition using `references/remotion-guide.md` (1920x1080 at 30fps for horizontal compilations, or 1080x1920 at 30fps for vertical Shorts). Pair with TTS audio tracks and word-level Whisper timestamps to drive caption timing.
- **Instant Browser Preview:** When the user wants an immediate playable prototype without local setup, build a self-contained HTML5/SVG + Web Audio animation replicating the backlit gradient, jointed silhouettes, rack focus, and timed dual-color captions.

## Gotchas

- Never use bright daylight colors or flat white backgrounds; the entire visual identity depends on warm amber backlighting against deep shadow silhouettes.
- Never mix narrator text and character dialogue in the same subtitle color; always separate white regular narrator text from pale-gold italic dialogue with a speaker tag.
- Avoid long monologue blocks. Keep each subtitle cue under 14 words so it fits cleanly within two lines at the bottom of the frame.
- Do not rely on unrigged static images; even subtle breathing, head tilts, or flickering lamp particles keep the shadow screen alive.
