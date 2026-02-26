# Ad Video Breakdown — Archer Breath v3 Motion Graphics Reverse Engineering

**Session Date:** February 18, 2026
**Video Analyzed:** `[Ad] Archer Breath_v3 (Far-out what is he doing - Without breathing demonstrations - Course Cover).mp4`
**Output File:** `/Potencia/MTB/Output/Archer Breath v3 - Motion Graphics Reverse Engineering.md`

---

## Context

User requested a full motion graphics reverse-engineering analysis of the Archer Breath v3 ad video. The goal: understand how every animation was likely built in After Effects, so a Premiere Pro editor (beginner in AE) can learn to recreate it.

---

## Conversation

### User
Provided a detailed prompt requesting:
1. Video decomposition using OpenCV (frame extraction, scene cuts)
2. Motion analysis (optical flow, translation, scale, rotation, opacity, masks, etc.)
3. Timing & easing detection (linear, ease-in, ease-out, bounce, overshoot)
4. Layer logic inference (AE construction: precomps, track mattes, null controllers, etc.)
5. Structured output per section (what you see, technical data, AE recreation steps, why it works, mistakes to avoid, practice drills)
6. A personalized 6-week AE learning roadmap based on detected techniques

Video path: `/Users/Pavan/Desktop/Research/Potencia/MTB/Output/[Ad] Archer Breath_v3 (Far-out what is he doing - Without breathing demonstrations - Course Cover).mp4`

### Assistant
Presented the plan:
1. Verify video file + get metadata
2. Write Python/OpenCV analysis script (scene cuts, optical flow, motion detection, easing classification, object detection)
3. Run the script and collect data
4. Visually inspect extracted keyframes from each scene
5. Generate structured output combining OpenCV data with visual observations
6. Create 6-week learning roadmap

Output to be saved to: `/Potencia/MTB/Output/`

### User
> Output should be saved here: '/Users/Pavan/Desktop/Research/Potencia/MTB/Output'

Corrected the output location (originally proposed Conversations/).

### Assistant
Proceeded with the analysis:

**Step 1 — Dependencies:**
- Checked for OpenCV and NumPy — not installed
- User approved installation
- Installed `opencv-python` (4.13.0.92) and `numpy` (already present)

**Step 2 — Video metadata:**
- Resolution: 2160x3840 (vertical 9:16)
- FPS: 24.0
- Total frames: 2027
- Duration: 84.5 seconds (1m 24.5s)

**Step 3 — Analysis script:**
Created and ran `analyze_video.py` which:
- Extracted all 2027 frames at 0.25x scale (540x960) for processing speed
- Detected **12 scenes** via histogram correlation (threshold: 0.4)
- Analyzed each scene for: optical flow, translation, scale, rotation, opacity/fades, mask reveals, motion blur, color shifts, object detection (contour analysis), dominant colors (k-means clustering), easing classification

**Scene Detection Results:**

| Scene | Time | Duration | Key Motion |
|-------|------|----------|------------|
| 1 | 0.0s – 16.3s | 16.3s | Translation (slow left drift) |
| 2 | 16.3s – 22.2s | 5.9s | Translation + scale + rotation + color shift |
| 3 | 22.2s – 23.2s | 1.0s | Scale (zoom in) |
| 4 | 23.2s – 24.6s | 1.4s | Translation + scale |
| 5 | 24.6s – 33.5s | 8.9s | Translation + scale + rotation + opacity + color shift (most complex) |
| 6 | 33.5s – 38.3s | 4.8s | Translation + opacity + color shift |
| 7 | 38.3s – 48.8s | 10.5s | Translation + scale + rotation + mask reveal |
| 8 | 48.8s – 50.4s | 1.6s | Translation |
| 9 | 50.4s – 54.3s | 4.0s | Translation + scale + rotation + mask reveal + color shift |
| 10 | 54.3s – 79.5s | 25.1s | Translation + scale + rotation |
| 11 | 79.5s – 83.9s | 4.5s | Mask reveal |
| 12 | 83.9s – 84.4s | 0.5s | Opacity (fade out) |

**Step 4 — Visual inspection:**
Extracted start/mid/end keyframes from each scene (saved to `scene_frames/` folder). Visually identified:

| Scene | Visual Content |
|-------|---------------|
| 1 | Dan Brulé doing archer breath in garden, "what is this man doing? 😂" caption, golden light effect |
| 2 | Vintage map with "The Archer" brand mark, Ken Burns pan, yellow text "HAS ALWAYS BEEN SYMBOLIZED IN ZEN", archer statue |
| 3 | B&W Kyudo (Zen archery) practitioner photo, film grain |
| 4 | Japanese ukiyo-e painting of samurai archer, text "and" |
| 5 | Mixed media montage: Japanese room breathwork, Google search screen recording ("Physiological Sigh"), Dan talking, vintage archery collage with torn paper edge |
| 6 | Dan talking + archery collage continuation with animated labels ("bow →", "arrow →"), yellow text "BUT WHILE VISUALISING THE BOW AND ARROW," |
| 7 | Dan demonstrating archer pose + animated circular bow-and-arrow icon (orange), text "Draw" and "fly." |
| 8 | Scrapbook layout: canvas texture, Olympic archer photo with tape label "And just like in" |
| 9 | Real archery footage (field, bow draw, arrow release, target), text "you draw the bow." and "fly." |
| 10 | Dan's main teaching (25s talking head), word-by-word captions, animated timer badge (green/orange radial wipe with bow icon) |
| 11 | Double exposure artwork (face silhouette + mountain landscape), course cover: "MASTERING THE BREATH — DAN BRULÉ", "95% OFF Today" badge, "Get Access Now →" CTA button with shine effect, morphs to "Welcome In" |
| 12 | Fade to black |

**Step 5 — Full output document:**
Created comprehensive markdown file with all 12 sections analyzed, each containing:
1. What you're seeing (visual description)
2. Technical motion detected (OpenCV data tables)
3. Most likely After Effects construction
4. Step-by-step recreation (exact panels, shortcuts, values)
5. Why it works visually
6. Beginner mistakes to avoid
7. Practice drill

Plus:
- Full AE project layer structure (comp hierarchy)
- Key architectural patterns table (precomps, track mattes, screen blending, Ken Burns, text animators, staggered reveals)
- 6-week personalized learning roadmap (Week 1: AE fundamentals → Week 6: Full reconstruction)
- Technique summary table with difficulty ratings
- AE keyboard shortcuts reference

---

## Key Findings

- **13 distinct motion graphics techniques** detected across 12 scenes
- **Overall difficulty: Intermediate** — no 3D cameras or complex expressions
- **Most-used technique**: Text pop-in with scale overshoot (7/12 scenes)
- **Hardest technique**: CTA card double exposure + shine effect (Track Mattes)
- **Smartest editorial choice**: Real Google search screen recording for "proof" credibility

---

## Files Created

| File | Location | Purpose |
|------|----------|---------|
| `Archer Breath v3 - Motion Graphics Reverse Engineering.md` | `/Potencia/MTB/Output/` | Full analysis document (output/deliverable) |
| `analyze_video.py` | `/Potencia/MTB/Output/` | Python/OpenCV analysis script |
| `video_analysis_raw.json` | `/Potencia/MTB/Output/` | Raw scene analysis data (JSON) |
| `scene_frames/` | `/Potencia/MTB/Output/` | Extracted keyframes (36 JPGs, 3 per scene) |
| `Ad Video Breakdown.md` | `/Potencia/MTB/Conversations/` | This conversation log |
