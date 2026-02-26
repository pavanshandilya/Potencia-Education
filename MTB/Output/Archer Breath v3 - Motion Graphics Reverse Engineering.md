# Motion Graphics Reverse Engineering: Archer Breath v3

**Video:** `[Ad] Archer Breath_v3 (Far-out what is he doing - Without breathing demonstrations - Course Cover).mp4`
**Specs:** 2160x3840 (9:16 vertical) | 24fps | 84.5 seconds | 12 scenes detected
**Analysis Date:** February 18, 2026

---

## Overview

This ad mixes **live-action footage** of Dan Brule with **motion graphics overlays** — text animations, icon pop-ins, scrapbook collages, Ken Burns pans on archival images, a screen-recording sequence, and a final double-exposure CTA card. The motion graphics work is intermediate-level AE — no 3D cameras, no complex expressions, but clean timing and good use of precomps, masks, and text animators.

---

## SECTION 1: HOOK — "What is this man doing?" (0.0s – 16.3s)

### 1. What You're Seeing
- Dan Brule in a garden, doing an archer breath pose (arms extended like drawing a bow)
- Text overlay: "what is this man doing? 😂" — lower-third caption style
- Camera slowly zooms in as he transitions through the pose
- Around 8s: golden energy/light effect appears near his extended hands
- By 16s: close-up of Dan talking to camera

### 2. Technical Motion Detected (OpenCV)
| Metric | Value |
|--------|-------|
| Translation | Net -5.8px horizontal (slow left drift = camera zoom reframing) |
| Avg magnitude | 0.54 (low — mostly camera + subject movement) |
| Easing | Bounce-classified (camera acceleration pattern: speeds up then slows) |
| Dominant colors | Greens, sky blue, blue shirt — natural outdoor palette |

### 3. Most Likely After Effects Construction
- **Video layer** (footage from camera, likely shot on phone or mirrorless in vertical)
- **Text layer** ("what is this man doing? 😂") — simple caption with a pop-on animation
- **Light effect** — CC Light Rays or a pre-made golden particle overlay (screen blending mode)
- The camera zoom is **in the original footage** (not an AE scale), confirmed by the natural parallax in foliage

### 4. Step-by-Step Recreation

**The text overlay:**
1. Create new text layer (Ctrl/Cmd + T)
2. Type: "what is this man doing? 😂"
3. Font: Sans-serif (likely Montserrat or similar), white, center-aligned
4. Position in lower third (~70% down the comp)
5. Add a subtle drop shadow (Layer > Layer Styles > Drop Shadow) — Distance: 2, Softness: 5, Opacity: 40%
6. Animate: Set Scale keyframe at 0% at frame 0, then 105% at frame 6, then 100% at frame 10 — this creates a pop-in with slight overshoot
7. Ease: Select all keyframes > F9 (Easy Ease) > Graph Editor > Pull the influence handles to ~75% for a snappy ease-out

**The golden light effect:**
1. Import a pre-made light streak/energy overlay (or use CC Light Rays)
2. Place above the footage layer
3. Set blending mode to **Screen** (this makes the black background transparent, only the light shows)
4. Position near Dan's hands
5. Keyframe Opacity: 0% > 100% over 6 frames (fade in)
6. Optional: Add a slight glow (Effect > Stylize > Glow, Threshold: 60%, Radius: 20)

### 5. Why It Works Visually
- The "😂" and casual text immediately signals "social media native" content — stops the scroll
- The curiosity gap ("what IS he doing?") hooks before the viewer decides to skip
- Golden light adds mystical/spiritual credibility to what could look like a random guy waving his arms

### 6. Beginner Mistakes to Avoid
- **Don't use built-in AE glow as your primary light effect** — it looks cheap. Use pre-made overlays or CC Light Rays instead
- **Don't make text too small** — on mobile 9:16, text needs to be at least 80-100px to be readable
- **Don't skip the overshoot on text pop-in** — going straight to 100% scale looks robotic. The 105% > 100% bounce makes it feel alive

### 7. Practice Drill
Create a 5-second comp (1080x1920). Import any vertical video. Add a caption with pop-in animation and a Screen-mode overlay. Match this scene's timing: text appears at 0.5s, overlay fades in at 3s.

---

## SECTION 2: VINTAGE MAP + BRAND MARK (16.3s – 22.2s)

### 1. What You're Seeing
- Hard cut to a vintage/antique map (B&W/sepia tones)
- "The Archer" logo/brand mark on the map — circular emblem with archer silhouette and red banner
- Camera pans and zooms across the map surface (Ken Burns effect)
- Text overlay: "HAS ALWAYS BEEN SYMBOLIZED IN ZEN." (bold yellow uppercase)
- Cuts to a bronze archer statue with text "in Zen"

### 2. Technical Motion Detected (OpenCV)
| Metric | Value |
|--------|-------|
| Translation | Net -99.8px horizontal, -69.7px vertical (strong diagonal pan) |
| Scale | Zoom out, intensity 42.83 (significant pull-back) |
| Rotation | Clockwise, intensity 95.73 (very strong — the 3D perspective of the map creates apparent rotation) |
| Color shift | From gray [106,109,108] to purple-tinted [129,122,144] (statue scene bleed) |
| Easing | Starts fast, decelerates (ease-out) |
| Motion blur | 3 frames with high motion (peak: 4.81) |

### 3. Most Likely After Effects Construction

**Map scene:**
- **Still image of vintage map** imported as a high-res layer (much larger than comp size)
- **Position + Scale keyframes** creating the Ken Burns pan (animate Position from top-right to bottom-left while Scale goes from 120% > 100%)
- **Tint/Levels adjustment layer** for the desaturated sepia look
- **Logo** placed as a separate PNG with alpha, maybe with a subtle shadow
- **Film grain overlay** on top (Screen or Overlay blending mode)
- **Shallow depth-of-field blur** — either in the original image or a Camera Lens Blur effect with a gradient mask

**Text "HAS ALWAYS BEEN SYMBOLIZED IN ZEN":**
- Yellow (#FFE100 approximately), bold sans-serif, all caps
- Pop-on animation — likely a **scale + opacity** combo
- May use a text animator (Animate > Position) to stagger word-by-word reveal from left

**Statue shot:**
- Separate video/image clip with its own Ken Burns zoom
- White text "in Zen" — simple fade-in

### 4. Step-by-Step Recreation

**Ken Burns effect on map:**
1. Import high-res map image (needs to be at least 2x your comp size for smooth panning)
2. Set Position keyframe at 0s: offset to top-right area
3. Set Position keyframe at 5.8s: offset to bottom-left area
4. Set Scale keyframe at 0s: 130%
5. Set Scale keyframe at 5.8s: 100%
6. Select all keyframes > F9 (Easy Ease)
7. Open Graph Editor > Create a gentle S-curve (fast start, slow end)

**Sepia/vintage treatment:**
1. Add Adjustment Layer above the map (Ctrl/Cmd + Alt + Y)
2. Effect > Color Correction > Tint — Map Black To: dark brown, Map White To: cream
3. Effect > Noise & Grain > Add Grain > Preset: Film Stock (or use a separate grain overlay)
4. Optional: Effect > Blur & Sharpen > Camera Lens Blur with a gradient map for faux depth-of-field

**Bold text overlay:**
1. New text layer > type "HAS ALWAYS BEEN SYMBOLIZED IN ZEN."
2. Font: Bold geometric sans-serif (Bebas Neue, Oswald, or Impact)
3. Color: Yellow (#FFE100)
4. Font size: ~120px
5. Animate:
   - Add Text Animator: Animate > Opacity
   - Set Range Selector Start: 0% > 100% over 10 frames
   - This creates a left-to-right reveal effect

### 5. Why It Works Visually
- The sepia map immediately signals "ancient/historical" — adds intellectual weight to the breathwork concept
- Ken Burns motion keeps a static image feeling cinematic (movement = engagement)
- Bold yellow text on desaturated background creates maximum contrast hierarchy
- The "The Archer" brand mark embedded IN the historical context creates subconscious authority

### 6. Beginner Mistakes to Avoid
- **Don't use a low-res map image** — Ken Burns zooms expose pixelation immediately. Always start with 4K+ source
- **Don't make the pan too fast** — this scene covers 5.8 seconds across a moderate distance. Faster = slideshow feel
- **Don't forget the easing** — linear Ken Burns looks like a screensaver. The ease-out (fast start, slow end) creates a "landing" feeling
- **Don't put film grain at 100% opacity** — 15-25% is usually right

### 7. Practice Drill
Download any high-res vintage image. Create a 6-second Ken Burns pan with proper easing. Add sepia grading, grain, and one bold text line. Make it feel like a documentary B-roll shot.

---

## SECTION 3: ZEN ARCHERY PHOTO (22.2s – 23.2s)

### 1. What You're Seeing
- B&W historical photo of a Japanese Kyudo (Zen archery) practitioner drawing a longbow
- Heavy film grain, vignette, slightly blurred edges
- Slow zoom in (Ken Burns)

### 2. Technical Motion Detected (OpenCV)
| Metric | Value |
|--------|-------|
| Scale | Zoom in, intensity 5.44 (gentle push-in) |
| Duration | Only 1 second — flash cut |
| Dominant colors | All grays [69-212 range] — true B&W |
| Motion blur | 1 frame peak at 4.71 (transition blur at cut point) |

### 3. Most Likely After Effects Construction
- **Still image** scaled larger than comp
- **Scale keyframe**: 100% > 106% over 24 frames (1 second)
- **Gaussian Blur**: Edge areas masked with a feathered elliptical mask (creates the "lens" vignette)
- **Levels adjustment**: Crushed blacks for dramatic contrast
- **Film grain overlay**: Same as Section 2 (likely a shared adjustment layer in a precomp)

### 4. Step-by-Step Recreation
1. Import B&W archery image
2. Scale to 110% of comp at start
3. Animate Scale: 110% > 116% over 1 second
4. Easy Ease (F9) both keyframes
5. Add elliptical mask (M key) at comp size > Feather: 200px > Invert
6. Apply this mask to a solid black layer ABOVE the image (creates soft vignette)
7. Adjustment layer > Effect > Noise & Grain

### 5. Why It Works Visually
- Flash cuts (1 second or less) create urgency and pace variety after the slower map scene
- B&W + grain signals "authentic historical artifact" — not stock footage
- The zoom-in draws attention to the archer's form, connecting visually to Dan's pose

### 6. Beginner Mistakes to Avoid
- **Don't leave a 1-second shot static** — even a tiny zoom (5-6%) gives it life
- **Don't forget the vignette** — without it, the edges of archival photos look flat and "pasted on"

### 7. Practice Drill
Take any portrait photo. Convert to B&W in AE (Effect > Tint). Add vignette mask, grain, and a 1-second push-in. Time it to match a beat drop in any music track.

---

## SECTION 4: JAPANESE PAINTING (23.2s – 24.6s)

### 1. What You're Seeing
- Traditional Japanese ukiyo-e painting of a samurai archer drawing a bow
- Text overlay: "and" (white, simple)
- Slow push-in with slight upward pan
- Color palette — warm creams, pinks, greens (original painting colors)

### 2. Technical Motion Detected (OpenCV)
| Metric | Value |
|--------|-------|
| Translation | Up direction (net dy: -4.3) |
| Scale | Zoom in, intensity 4.56 |
| Duration | 1.4 seconds — another flash cut |
| Motion blur | 1 frame peak at 7.35 (transition) |

### 3. Most Likely After Effects Construction
- Same approach as Section 3 — still image with Ken Burns
- Scale: 105% > 110% over 1.4s
- Position: slight upward drift (5-10px over duration)
- The connecting text "and" is part of a word-by-word subtitle system synced to voiceover

### 4. Step-by-Step Recreation
Same as Section 3, but:
1. Keep original painting colors (no B&W treatment)
2. Add Position Y animation: move up ~10px over 1.4 seconds
3. Text layer "and" — fade in at start (Opacity: 0>100% over 4 frames), fade out at end

### 5. Why It Works Visually
- Mixing B&W archival (Section 3) with color traditional art (Section 4) prevents visual fatigue
- The "and" text creates a sentence bridge: "...symbolized in Zen **and**..." — keeps the viewer reading across cuts

### 6. Beginner Mistakes to Avoid
- **Don't give every image the same treatment** — alternate between B&W, sepia, color, zoom-in vs zoom-out to maintain visual rhythm

### 7. Practice Drill
Create a 3-shot sequence (3 images, 1-1.5s each) with Ken Burns. Vary: one B&W zoom-in, one color pan-right, one sepia zoom-out. Add connecting text across all three.

---

## SECTION 5: MIXED MEDIA MONTAGE (24.6s – 33.5s)

### 1. What You're Seeing
This is the most complex section — rapid intercuts between:
1. **Japanese room** — people practicing breathwork/meditation on tatami
2. **Screen recording** — Google search for "Sigh" showing results about "Physiological Sigh" with highlighted text (Stanford study reference)
3. **Dan talking** in garden (cutaway)
4. **Vintage archery collage** — torn paper edge dividing the frame, arrow/bow illustrations on parchment above, historical photo of archers below, yellow bold text "BUT WHILE VISUALISING THE BOW AND ARROW,"

### 2. Technical Motion Detected (OpenCV)
| Metric | Value |
|--------|-------|
| Translation | Net +21.3px right (mixed — multiple sub-scenes) |
| Scale | Zoom out intensity 112.5 (highest in the video — rapid scene changes) |
| Opacity | Flash detected — luminance range 121.5 (screen recording is bright, other shots are dark) |
| Color shift | Magnitude 137.8 (massive — going between warm Japanese room, white Google screen, green garden, sepia collage) |
| Motion blur | 11 frames with high motion (peak: 19.33 — many fast cuts) |

### 3. Most Likely After Effects Construction

**This entire section is almost certainly a precomp** containing multiple clips edited together. The individual elements:

**Japanese room clip:**
- Raw video footage, probably shot on phone
- Slight slow-motion (looks like 0.8x speed)
- May have a subtle warm grade (Lumetri or Curves in AE)

**Google search screen recording:**
- Actual screen recording (not mocked up — you can see the cursor, search bar, real URLs)
- Zoomed into the search results area
- A yellow highlight appears on the Stanford result text — this is a **rectangle shape layer** with:
  - Blending mode: Multiply (makes yellow transparent over text)
  - Animated Position (slides across the highlighted area)
  - Or: It's the actual browser highlight from Cmd+F (the search bar shows "Sig" being typed)
- Cursor movement is real (recorded)

**Vintage collage composition:**
- **Two zones** divided by a torn paper edge (either a PNG mask or an actual paper texture)
- **Top half**: Parchment/paper texture with hand-drawn bow and arrow illustrations
  - Illustrations have labels ("bow →", "arrow →") — these are either:
    - Imported vector/PNG assets
    - Or drawn in Illustrator and imported
  - Slight parallax pan (illustrations move slightly different speed than background = depth)
- **Bottom half**: Historical sepia photograph of Japanese archers
  - Ken Burns slow pan
  - Sepia/desaturated grade
- **Yellow bold text**: "BUT WHILE VISUALISING THE BOW AND ARROW,"
  - Same style as Section 2 (bold, yellow, uppercase)
  - Pop-on animation, likely word-by-word with text animator

### 4. Step-by-Step Recreation

**The torn paper collage:**
1. Create a new comp (1080x1920, 24fps)
2. Import parchment texture as background (full comp)
3. Import torn paper edge PNG (google "torn paper edge transparent PNG")
4. Place torn paper at ~50% vertical height
5. Import archer illustrations as separate PNG layers above the paper
6. Import historical photo below the torn paper edge
7. Use the torn paper as an **Alpha Matte** (or just layer it with proper z-order — paper on top hides the seam)
8. Add Ken Burns to the bottom photo (Position + Scale keyframes)
9. Add slight parallax to illustrations (keyframe Position differently than the background)

**Text animation:**
1. Type "BUT WHILE VISUALISING THE BOW AND ARROW,"
2. Font: Same bold geometric sans as Section 2
3. Color: Yellow (#FFE100)
4. Animate > Property: Position
5. Add Range Selector: Start 0% > 100%
6. Offset the selector to create word-by-word reveal synced to voiceover

### 5. Why It Works Visually
- The screen recording of a Google search is *genius* for ad content — it's a "proof" moment that feels native to how people actually research
- The torn paper collage creates a handmade/artisanal feeling that matches the "ancient tradition" narrative
- Rapid pacing (8.9 seconds for 4+ distinct visual elements) maintains dopamine-level engagement

### 6. Beginner Mistakes to Avoid
- **Don't make the torn paper edge too clean** — real torn paper has irregular fibers. Use a high-res texture, not a geometric shape mask
- **Don't forget to match color temperature** between the illustration layer and the photo layer — they should feel like they belong in the same "world"
- **Screen recording needs to look real** — don't mock up a fake search results page. Record an actual screen

### 7. Practice Drill
Create a split-frame collage: Find a paper texture and a photo. Split them with a torn paper edge. Add one text element and one illustrated element. Animate a 3-second Ken Burns on the photo half only.

---

## SECTION 6: DAN + COLLAGE TRANSITION (33.5s – 38.3s)

### 1. What You're Seeing
- Dan talking in garden (cutaway)
- Transitions to the archery collage from Section 5 (continuation/wider view)
- Illustrations gain animated labels: "bow →" and "arrow →" pop in
- Text builds: "BUT WHILE VISUALISING THE BOW AND ARROW,"

### 2. Technical Motion Detected (OpenCV)
| Metric | Value |
|--------|-------|
| Translation | Down direction (net dy: +6.0) — slow scroll/pan |
| Color shift | Magnitude 85.9 — garden green to warm sepia |
| Opacity | Flash pattern — brightness jumps between clips |

### 3. Most Likely After Effects Construction
- This is a continuation of the Section 5 precomp
- The labels "bow →" and "arrow →" are **text layers with position animation**:
  - Start 20px to the left of final position + 0% opacity
  - End at final position + 100% opacity
  - Duration: ~8 frames (fast pop-in)
  - Easing: Overshoot (use an expression: `amp = 6; freq = 3; decay = 5; n = 0; if (numKeys > 0){n = nearestKeyIndex(time); if (n == numKeys){t = time - key(n).time; value + amp*Math.sin(freq*t*2*Math.PI)/Math.exp(decay*t);} else{value;}} else{value;}`)
  - Or simpler: Keyframe Scale 0% > 105% > 100% over 10 frames

### 4. Step-by-Step Recreation
1. Continue from Section 5's comp
2. Add text layer "bow →" near the bow illustration
3. Animate Position: X starts -20px from final, lands at 0. Opacity: 0>100% over 6 frames
4. Copy/paste the animation to "arrow →" label
5. Offset the second label by ~6 frames (staggered pop-in)
6. Easy Ease all keyframes

### 5. Why It Works Visually
- The labels appearing one-by-one guides the eye and creates a mini-revelation — "oh, THAT's the bow, THAT's the arrow"
- Staggered timing (not simultaneous) feels more natural and engaging

### 6. Beginner Mistakes to Avoid
- **Don't reveal all labels at once** — stagger by 4-8 frames minimum. Simultaneous = jarring. Staggered = sophisticated
- **Don't use a plain arrow** — the hand-drawn "→" matches the illustration style

### 7. Practice Drill
Take any diagram/illustration. Add 3 pop-in labels with staggered timing (6 frames apart). Use Easy Ease with slight overshoot.

---

## SECTION 7: DAN + ANIMATED BOW ICON (38.3s – 48.8s)

### 1. What You're Seeing
- Dan in garden talking, demonstrating the archer breath pose
- **Animated circular icon** pops in — orange circle with bow-and-arrow illustration inside a white circle (like an app icon/badge)
- Text "Draw" appears behind Dan as he demonstrates
- Text "fly." appears with a small orange dot
- The icon has an **animated reveal** — circle grows from center, then the inner icon appears

### 2. Technical Motion Detected (OpenCV)
| Metric | Value |
|--------|-------|
| Translation | Net -39.8px left, -25.0px up (mixed: camera movement + overlay motion) |
| Scale | Zoom out intensity 51.46 (icon shrinking/settling after pop-in) |
| Rotation | Counter-clockwise intensity 4.97 (subtle) |
| Mask reveal | Conceal pattern detected (icon animation) |
| Motion blur | 9 frames high motion (peak: 16.36 — large scene change midway) |

### 3. Most Likely After Effects Construction

**The circular icon (precomp):**
1. **Outer circle**: Orange shape layer (Ellipse, ~300px diameter)
2. **Inner circle**: White shape layer (smaller ellipse, ~200px)
3. **Bow icon**: PNG/vector illustration, centered
4. **Animation sequence**:
   - Frame 0: Outer circle Scale 0%
   - Frame 8: Outer circle Scale 105% (overshoot)
   - Frame 12: Outer circle Scale 100%
   - Frame 12: Inner circle Scale 0%
   - Frame 18: Inner circle Scale 100%
   - Frame 18: Bow icon Opacity 0%
   - Frame 24: Bow icon Opacity 100%
5. This entire icon is **precomped** and placed over the footage layer

**Text overlays ("Draw", "fly."):**
- Simple pop-on text synced to Dan's speech
- "fly." has a small orange circle dot (matching the icon's accent color) — this is a shape layer or custom period character
- White text with subtle shadow for readability over the green garden

### 4. Step-by-Step Recreation

**Building the icon (precomp):**
1. New Comp: "Icon_BowArrow" (400x400, 24fps, 2 seconds)
2. New Shape Layer > Ellipse > Fill: Orange (#FF6B35 approximately)
3. New Shape Layer > Ellipse (smaller) > Fill: White
4. Import bow icon PNG, center it
5. Animate outer circle: Scale 0% at 0f, 105% at 8f, 100% at 12f
6. Animate inner circle: Scale 0% at 12f, 100% at 18f (starts after outer finishes)
7. Animate bow icon: Opacity 0% at 18f, 100% at 24f
8. Easy Ease everything
9. Back in main comp: drag this precomp in, position lower-right over the footage

**Text "fly." with orange dot:**
1. Type "fly" in white
2. Add a small orange ellipse shape layer positioned where the period would be
3. Animate both: Pop-in with scale (0>105>100%) over 8 frames

### 5. Why It Works Visually
- The icon creates a **visual anchor** — a branded, repeatable element that viewers associate with the technique
- Staggered reveal (outer > inner > icon) creates anticipation even for a simple graphic
- The text synced to speech reinforces key words — "draw" and "fly" are the two-step instruction

### 6. Beginner Mistakes to Avoid
- **Don't reveal the whole icon at once** — the layered reveal (outer circle > inner circle > icon) is what makes it feel premium
- **Don't place overlays right at the edge of the frame** — leave padding (safe zone). On mobile, the edges may be cropped by UI elements
- **Don't forget the overshoot** on the circle animation — going straight to 100% feels mechanical

### 7. Practice Drill
Build a circular badge from scratch: outer circle, inner circle, icon. Animate with staggered reveal and overshoot. Place it over any video at lower-right. Total time: 1 second for the full reveal.

---

## SECTION 8: SCRAPBOOK ARCHER PHOTO (48.8s – 50.4s)

### 1. What You're Seeing
- **Scrapbook/mood board aesthetic** — canvas/linen texture background
- Photo of an Olympic/competitive archer (Korean woman in white) placed as if taped to a board
- **Washi tape/masking tape** label reads "And just like in" (typewriter font)
- Photo appears to be slightly rotated and has visible edges (polaroid/print-out feel)

### 2. Technical Motion Detected (OpenCV)
| Metric | Value |
|--------|-------|
| Translation | Up direction (net dy: -5.1) — slight upward drift |
| Duration | 1.6 seconds — flash cut |
| Motion blur | 4 frames high motion (cut transitions) |
| Dominant colors | Warm neutrals [101,68,42] + whites [231,239,238] (canvas + photo) |

### 3. Most Likely After Effects Construction
- **Background**: Canvas/linen texture image (fills comp)
- **Photo**: Imported image, scaled down to ~60% of comp width
- **Rotation**: Slight tilt (~2-3 degrees) for organic feel
- **Drop shadow**: Layer Styles > Drop Shadow (mimics paper lifting off surface)
- **Tape label**: Either:
  - Pre-made tape PNG with text composited on it
  - Or: Rectangle shape layer with lowered opacity + text on top
- **Animation**: Photo slides in from below (Position Y) with ease-out, tape label fades in 4 frames after

### 4. Step-by-Step Recreation
1. Import canvas texture, fill background
2. Import archer photo, scale to ~60% of comp width
3. Rotation: 2.5 degrees
4. Layer Styles > Drop Shadow: Opacity 35%, Distance: 5, Size: 12
5. Animate Position: Start 50px below final position, land at final position over 10 frames
6. Easy Ease with strong ease-out
7. For tape label: Create a rectangle shape (100x25px), fill with off-white (#E8E0D5), lower opacity to 80%
8. Rotate -5 degrees (opposing angle to photo for visual tension)
9. Add text "And just like in" on top — typewriter font (Courier, American Typewriter)
10. Animate tape + text: fade in (Opacity 0>100%) 4 frames after the photo lands

### 5. Why It Works Visually
- The scrapbook aesthetic signals **research/discovery** — "I found this" feeling
- The tape label creates a hand-assembled, curated impression (not corporate/polished)
- Slight rotation and shadow give dimensionality to what is a flat composition

### 6. Beginner Mistakes to Avoid
- **Don't make photos perfectly centered and axis-aligned** — slight rotations (2-5 degrees) are essential for the scrapbook look
- **Don't use CSS-style box shadows** — Layer Styles shadows with small Distance + larger Size mimic real paper shadow
- **Don't use regular font for the tape label** — it needs to feel handwritten or typewritten

### 7. Practice Drill
Create a scrapbook layout: canvas background, 2 photos at slight angles with shadows, 1 tape label. Animate the photos sliding in from different directions with 6-frame staggers.

---

## SECTION 9: REAL ARCHERY FOOTAGE (50.4s – 54.3s)

### 1. What You're Seeing
- Live-action footage of a real archer in a field — drawing a bow and shooting
- Text overlay: "you draw the bow." then "fly." (synced to the arrow's release)
- Arrow target visible in the distance
- Overcast lighting, green field — cinematic mood

### 2. Technical Motion Detected (OpenCV)
| Metric | Value |
|--------|-------|
| Translation | Strong left movement (net dx: -116.7) — camera panning with the arrow |
| Scale | Zoom in, intensity 11.04 (follow-shot zoom) |
| Rotation | Clockwise, intensity 74.89 (camera tracking rotation) |
| Mask reveal | Growth ratio 0.99 — nearly full reveal (content appearing progressively) |
| Color shift | Magnitude 48.7 (field to target backdrop) |

### 3. Most Likely After Effects Construction
- **Raw video footage** — this is NOT created in AE, it's B-roll or stock footage
- **Text overlays** synced to action:
  - "you draw the bow." appears as the archer draws
  - "fly." appears as the arrow releases (with the orange dot again)
- **Possible speed ramp**: Slow motion during the draw, snap to normal speed on release
  - In AE: Right-click > Time > Time Remapping > Add keyframes > Set speed to 50% during draw, 100% on release

### 4. Step-by-Step Recreation
1. Import archery footage
2. Time Remap the clip: slow-mo the draw (50% speed), normal on release
3. Add text "you draw the bow." — position center, white, bold
4. Pop-in animation synced to the draw action
5. At the release point: replace with "fly." — faster pop-in (4 frames)
6. Add a small orange dot after "fly" (same as Section 7)

### 5. Why It Works Visually
- Real footage of archery makes the metaphor LITERAL — the breathing technique IS the bow and arrow
- The speed ramp creates dramatic tension (slow buildup, fast payoff)
- Text synchronized to physical action (draw = "draw", release = "fly") creates kinesthetic engagement

### 6. Beginner Mistakes to Avoid
- **Don't place text where it competes with the action** — here, text is center-lower while the archer is upper-center. They don't overlap
- **When using Time Remapping, smooth the speed transitions** — abrupt speed changes look jarring. Use Easy Ease on time remap keyframes

### 7. Practice Drill
Find any action footage (throw, jump, kick). Apply Time Remapping: 50% speed on the windup, 150% on the action. Add text synced to the movement.

---

## SECTION 10: DAN'S MAIN TEACHING (54.3s – 79.5s)

### 1. What You're Seeing
- Longest scene (25 seconds) — Dan talking to camera in the garden
- **Continuous caption text** synced to speech ("The more...", etc.)
- **Animated bow badge** appears — circular, green/orange, with a timer/progress animation
  - The badge has a **radial wipe** animation — orange segment sweeps around the circle like a countdown timer
  - Center: white circle with bow illustration
- The badge settles into position and stays as Dan continues talking

### 2. Technical Motion Detected (OpenCV)
| Metric | Value |
|--------|-------|
| Translation | Down direction (net dy: +15.2) — slow zoom creep on Dan |
| Scale | Zoom in, intensity 80.13 (gradual push-in over 25 seconds — this IS the footage zoom) |
| Rotation | Clockwise, intensity 1.56 (minimal, natural camera movement) |
| Avg magnitude | 1.29 (consistent, low — talking head with slow zoom) |

### 3. Most Likely After Effects Construction

**Caption text system:**
- Word-by-word or phrase-by-phrase text that changes with the voiceover
- Likely built as **multiple text layers** on the timeline, each with:
  - Pop-in: Scale 0% > 100% over 4 frames with ease-out
  - Hold for the spoken word's duration
  - Pop-out: Scale 100% > 0% over 4 frames with ease-in
- OR: A single text layer with **Source Text keyframes** (text changes at each keyframe)
  - With an Expression: `style.fontSize` animated for the pop effect

**The progress badge:**
- **Precomp** built similarly to Section 7's icon, but with added timer animation:
  1. Outer circle: dark green fill
  2. Orange **radial wipe** segment on top — this is a shape layer with a Trim Paths animation:
     - Or more likely: a **circular mask** on an orange solid, animated with the mask's rotation
     - Simplest method: Use **Radial Wipe** effect (Effect > Transition > Radial Wipe) on an orange circle shape
     - Animate the Transition Completion from 100% > 0% (reveals the orange clockwise)
  3. Inner white circle (static)
  4. Bow illustration (static)
- The timer animation creates urgency — "time is passing, don't miss this"

### 4. Step-by-Step Recreation

**Word-by-word captions:**
1. Create a text layer for each phrase (e.g., "The more", "you practice", etc.)
2. Position all at the same spot (center-bottom of comp)
3. Each layer:
   - In-point at the spoken word's start time
   - Scale: 0% > 100% over 4 frames (Easy Ease)
   - Out-point at the next word's start time minus 2 frames
   - Scale: 100% > 90% + Opacity: 100% > 0% over 2 frames
4. Tip: Work with the audio waveform visible (LL to expand layer)

**The timer badge (precomp):**
1. New Comp: "Timer_Badge" (500x500)
2. Shape Layer 1: Ellipse 400px, Fill dark green (#1A3A2A)
3. Shape Layer 2: Ellipse 400px, Fill orange (#FF6B35)
4. Apply to Shape Layer 2: Effect > Transition > Radial Wipe
   - Start angle: -90 (12 o'clock position)
   - Wipe: Clockwise
   - Transition Completion: 100% at 0s, 0% at 3s (3-second timer)
   - Feather: 0 (hard edge)
5. Shape Layer 3: Ellipse 250px, Fill white
6. Import bow icon, center, scale to fit
7. In main comp: position badge lower-center, animate Scale 0>100% for the pop-in

### 5. Why It Works Visually
- 25 seconds of talking head would lose attention without overlays — the captions and badge break the visual monotony
- The timer creates **subconscious scarcity** ("something is counting down")
- Word-by-word captions aid comprehension on mute (most social feeds are muted by default)

### 6. Beginner Mistakes to Avoid
- **Don't make captions too fast or too slow** — they must match speech pace exactly. Preview repeatedly with audio
- **Don't use more than 4-5 words per caption frame** — mobile screens are small, big blocks of text are unreadable
- **Radial Wipe must start at 12 o'clock** — set Start Angle to -90 degrees (AE defaults to 0 which is 3 o'clock)

### 7. Practice Drill
Record yourself saying one sentence (10 words). Create word-by-word captions timed to the audio. Then build a radial wipe timer badge that counts down over the sentence duration.

---

## SECTION 11: COURSE CTA — DOUBLE EXPOSURE (79.5s – 83.9s)

### 1. What You're Seeing
- **Double exposure artwork** — face silhouette filled with mountain landscape (sunset, orange/teal/red)
- This transitions into the **course cover card**:
  - "MASTERING THE BREATH" (large, bold, white)
  - "DAN BRULE" (smaller, white)
  - Badge: "95% OFF Today" (pill shape, dark background, white text with green dot)
  - CTA button: "Get Access Now →" (green gradient pill) that morphs into "Welcome In"
  - Subtle **shine/glint** animation across the CTA button

### 2. Technical Motion Detected (OpenCV)
| Metric | Value |
|--------|-------|
| Avg magnitude | 0.076 (near-static — graphics, not video) |
| Mask reveal | Growth ratio 0.51 (elements appearing progressively) |
| Dominant colors | Orange [129,198,225], teal [72,76,38], red [38,53,152] — sunset palette |
| Object count | 12 shape elements, 2 circles — many UI elements |

### 3. Most Likely After Effects Construction

**Double exposure background:**
- This is likely a **pre-made composite** (Photoshop or stock image), not built in AE
- If built in AE:
  1. Mountain landscape layer
  2. Face silhouette shape (vector or high-contrast photo with levels crushed)
  3. Face layer used as a **Track Matte** (Alpha Matte) for the landscape
  4. Solid color background layer (sunset gradient)
- **Subtle animation**: Very slow zoom (Scale 100% > 102% over 4 seconds)

**Course title "MASTERING THE BREATH":**
- Large bold serif or geometric sans-serif font (looks like a condensed bold — possibly Tungsten or Oswald)
- White with subtle shadow
- **Animation**: Likely fades in from 0% opacity over 6-8 frames, or scales up from 95% > 100%

**"95% OFF Today" badge:**
- Pill-shaped background (rectangle with full border-radius)
- Dark/glass morphism style background
- Green dot (live indicator animation — pulses subtly)
- White text "95% OFF Today"
- **Animation**: Slides in from the left + fade in

**CTA Button "Get Access Now →":**
- Pill shape with green gradient fill (#3ECF8E to #2BA870 approximately)
- White text
- **Shine effect**: A diagonal white gradient that sweeps across the button from left to right
  - In AE: Create a shape layer (thin white rectangle, rotated 30 degrees, blurred)
  - Set blending mode to **Add** or **Screen**
  - Animate Position X from left edge to right edge over 20 frames
  - Use the button's shape as a **track matte** so the shine only appears within the button bounds
- **Text morph**: "Get Access Now →" changes to "Welcome In" — this is just two text layers swapping with a scale/opacity transition

### 4. Step-by-Step Recreation

**Double exposure (if building from scratch):**
1. Import mountain landscape photo
2. Import or create face silhouette (high-contrast portrait > Levels > crush until it's black/white > use as track matte)
3. Place face layer ABOVE landscape layer
4. Set landscape layer's Track Matte to "Alpha Matte" (face layer)
5. Add a sunset gradient background below both layers
6. Animate Scale: 100% > 102% over 4 seconds (subtle Ken Burns)

**CTA button with shine:**
1. Shape Layer: Rounded rectangle, 400x70px, Fill: Green gradient
2. Text layer: "Get Access Now →", white, center-aligned, parented to the button
3. New Shape Layer (shine): Rectangle 30x100px, white, Opacity 60%, Blur 10
4. Rotate shine layer 25 degrees
5. Set the button shape as a Track Matte for the shine (Alpha Matte)
6. Animate shine Position X: -200 to +600 over 20 frames
7. Easy Ease with speed up in the middle

**The badge "95% OFF Today":**
1. Shape Layer: Rounded rectangle, 200x40px, Fill: dark semi-transparent (#00000099)
2. Small green circle (10x10px) — animate Scale with a looping pulse:
   - Expression on Scale: `s = 100; amp = 15; freq = 1; s + amp*Math.sin(time*freq*2*Math.PI)`
3. Text: "95% OFF Today" — white, small font
4. Animate: Position X slides in from -100 to final position over 10 frames

### 5. Why It Works Visually
- Double exposure is the highest-production-value visual in the entire ad — it says "premium course, not a random free video"
- The "95% OFF" badge creates urgency
- The CTA button shine draws the eye to the action point — it's the brightest, most animated element on screen
- "Welcome In" replacing "Get Access Now" psychologically shifts from *transaction* to *invitation*

### 6. Beginner Mistakes to Avoid
- **Don't make the shine too fast or too bright** — it should feel like a subtle glint, not a Las Vegas marquee. 60% opacity, 20-frame duration
- **Don't skip the Track Matte on the shine** — if it extends beyond the button bounds, it looks broken
- **Don't crowd the CTA screen** — give each element breathing room. Title gets the most space, badge and button are secondary
- **Don't use flat green for the CTA** — gradients feel more "clickable" than solids

### 7. Practice Drill
Build a CTA card from scratch: background image, title text, discount badge with pulsing dot, and a button with shine animation. Time: everything reveals over 2 seconds with staggered timing.

---

## SECTION 12: FADE TO BLACK (83.9s – 84.4s)

### 1. What You're Seeing
- The course cover card fades to black over 0.5 seconds
- Simple linear opacity fade-out

### 2. Technical Motion Detected (OpenCV)
| Metric | Value |
|--------|-------|
| Opacity | Fade out — delta -101.2 (from 118 to 17 luminance, nearly to black) |
| Color shift | Magnitude 168.0 (everything goes dark) |
| Duration | 0.5 seconds (12 frames) |

### 3. Most Likely After Effects Construction
- Black solid layer on top, Opacity: 0% at start, 100% at end (12 frames)
- OR: The comp itself has Opacity keyframed on the CTA precomp
- Linear interpolation (no easing needed for a smooth fade-out)

### 4. Step-by-Step Recreation
1. New solid layer (black) on top of everything
2. Opacity: 0% at frame 0, 100% at frame 12
3. No easing needed — linear fade works best for end cards

---

## STEP 4: LAYER LOGIC INFERENCE — FULL AE PROJECT STRUCTURE

```
Main Comp (1080x1920, 24fps, 85s)
│
├── [Layer 1] Black Solid — Fade out (Section 12)
│
├── [Layer 2] Precomp: CTA Card
│   ├── Double Exposure Background (Track Matte composition)
│   ├── "MASTERING THE BREATH" text
│   ├── "DAN BRULÉ" text
│   ├── "95% OFF" Badge (shape + text + pulsing dot)
│   ├── CTA Button (shape + text)
│   └── Shine animation (Track Matte to button shape)
│
├── [Layer 3] Precomp: Timer Badge
│   ├── Green outer circle
│   ├── Orange circle + Radial Wipe effect
│   ├── White inner circle
│   └── Bow icon
│
├── [Layer 4] Caption Text Layers (x30-40 throughout)
│   └── All with pop-in/pop-out Scale + Opacity animation
│
├── [Layer 5] Precomp: Bow Icon Badge (Section 7)
│   ├── Orange outer circle
│   ├── White inner circle
│   └── Bow icon
│
├── [Layer 6] Precomp: Vintage Collage
│   ├── Parchment texture
│   ├── Torn paper edge PNG
│   ├── Arrow/bow illustrations (vector)
│   ├── Historical archery photo
│   ├── Labels ("bow →", "arrow →")
│   └── Yellow bold text
│
├── [Layer 7] Scrapbook Card (Section 8)
│   ├── Canvas texture
│   ├── Photo + shadow + rotation
│   └── Tape label + text
│
├── [Layer 8] Golden Light Overlay (Screen blending mode)
│
├── [Layer 9] Film Grain Overlay (Screen or Overlay, ~20% opacity)
│
├── [Layer 10] Adjustment Layer — Color Grading
│   └── Curves / Lumetri Color for consistent look
│
└── [Layers 11+] Video Footage Clips (timeline order)
    ├── Dan in garden (multiple cuts)
    ├── Vintage map image (Ken Burns)
    ├── Kyudo archer photo (Ken Burns)
    ├── Japanese painting (Ken Burns)
    ├── Japanese room breathwork footage
    ├── Google search screen recording
    ├── Archery field footage
    └── Archer statue footage
```

### Key Architectural Patterns

| Pattern | Where Used | Why |
|---------|-----------|-----|
| **Precomps** | Icon badges, collage, CTA card | Complex multi-layer elements that need to be treated as a single unit |
| **Track Mattes** | Shine on CTA button, double exposure face | Confining animation within a shape boundary |
| **Screen blending** | Light effects, grain overlay | Making black backgrounds transparent |
| **Ken Burns** | All still images (Sections 2-4) | Making static images feel cinematic |
| **Text animators** | Word-by-word captions | Efficient way to animate many text changes |
| **Staggered reveals** | Icon badges, labels, CTA elements | Creates anticipation and hierarchy |

---

## PERSONALIZED 6-WEEK AFTER EFFECTS LEARNING ROADMAP

Based on the techniques detected in this video, here's your progression from Premiere Pro editor to being able to recreate this entire ad:

### Week 1: AE Fundamentals (for Premiere Editors)
**Focus:** Navigation, timeline, keyframe basics

| Day | Topic | Practice |
|-----|-------|----------|
| 1-2 | AE interface vs Premiere — comps, layers, timeline, RAM preview | Import any video, trim it, add a solid layer, export |
| 3-4 | Keyframes: Position, Scale, Rotation, Opacity (the big 4) | Animate a shape moving across screen with all 4 properties |
| 5 | Easy Ease (F9) + Graph Editor basics | Take your Day 3 animation, add easing. Feel the difference |
| 6-7 | Text layers + basic text animation presets | Create the "what is this man doing?" caption with pop-in animation |

**Milestone:** Recreate Section 1's text overlay with proper timing and easing

---

### Week 2: Blending Modes, Layer Styles, and Still Image Motion
**Focus:** Ken Burns, visual treatments, overlay compositing

| Day | Topic | Practice |
|-----|-------|----------|
| 1-2 | Blending modes (Screen, Multiply, Overlay, Add) | Import a light leak overlay, Screen-blend it over footage |
| 3-4 | Ken Burns effect — Position + Scale on still images | Recreate Section 2's vintage map pan |
| 5 | Layer Styles — Drop Shadow, Stroke, Glow | Create the scrapbook card from Section 8 |
| 6-7 | Adjustment Layers + Tint/Levels/Curves | Grade a clip to look sepia/vintage. Add film grain overlay |

**Milestone:** Recreate Sections 2-4 (vintage map + archery images with Ken Burns and grading)

---

### Week 3: Shape Layers and Precomps
**Focus:** Building UI elements, understanding precomps

| Day | Topic | Practice |
|-----|-------|----------|
| 1-2 | Shape layers — Rectangle, Ellipse, Fill, Stroke | Build the CTA button (rounded rectangle with gradient) |
| 3 | Precomp basics — why and when to precomp | Take your button, precomp it, add it to a new comp |
| 4-5 | Staggered animations in precomps | Build the circular icon badge from Section 7 (outer > inner > icon) |
| 6-7 | Radial Wipe effect | Build the timer badge from Section 10 |

**Milestone:** Recreate both icon badges with proper staggered reveals

---

### Week 4: Track Mattes and Masking
**Focus:** Alpha mattes, mask animation, shine effects

| Day | Topic | Practice |
|-----|-------|----------|
| 1-2 | Masks — drawing, feathering, animating mask paths | Create a vignette mask like Section 3 |
| 3-4 | Track Mattes (Alpha Matte, Luma Matte) | Build the CTA button shine effect from Section 11 |
| 5 | Track Matte for double exposure | Recreate the face-silhouette-landscape composite |
| 6-7 | Combining masks + track mattes | Build the torn paper collage composition from Section 5 |

**Milestone:** Recreate the full CTA card from Section 11 (double exposure, title, badge, button with shine)

---

### Week 5: Text Animation and Audio Sync
**Focus:** Text animators, word-by-word captions, speech sync

| Day | Topic | Practice |
|-----|-------|----------|
| 1-2 | Text Animators (Animate menu on text layers) | Create a left-to-right text reveal for Section 2's yellow text |
| 3-4 | Source Text keyframes + multiple text layers | Build the word-by-word caption system from Section 10 |
| 5 | Syncing to audio — using waveforms and markers | Lay down 10 seconds of captioned speech with proper timing |
| 6-7 | Time Remapping on video | Create the slow-mo speed ramp from Section 9 |

**Milestone:** Caption a 15-second voiceover clip with word-by-word text animation synced to speech

---

### Week 6: Full Reconstruction
**Focus:** Assembling everything into the complete ad

| Day | Topic | Practice |
|-----|-------|----------|
| 1 | Plan the project structure (comp hierarchy, asset organization) | Create folder structure, import all assets |
| 2-3 | Build all precomps (icons, collage, CTA card) | Assemble the sub-compositions |
| 4-5 | Main timeline assembly — footage + overlays + text | Lay everything out on the master timeline |
| 6 | Color grading pass + grain + polish | Add adjustment layers, grain, final tweaks |
| 7 | Export + review | Export at 1080x1920, H.264, compare to original |

**Milestone:** Full recreation of the Archer Breath v3 ad

---

### Key Shortcuts to Memorize

| Shortcut | Action | Used In |
|----------|--------|---------|
| Ctrl/Cmd + T | New text layer | Captions |
| F9 | Easy Ease selected keyframes | Everything |
| U | Show only keyframed properties | Debugging animation |
| Shift + Ctrl/Cmd + C | Precomp selected layers | Icons, CTA card |
| P, S, R, T | Position, Scale, Rotation, Opacity | The big 4 transforms |
| J/K | Jump to previous/next keyframe | Timing adjustments |
| Ctrl/Cmd + Alt + Y | New adjustment layer | Color grading |
| Alt + [ / ] | Trim layer in/out to playhead | Timeline editing |
| Ctrl/Cmd + D | Duplicate layer | Building variations |

---

## Summary of Detected Techniques

| Technique | Sections Found | Difficulty |
|-----------|---------------|------------|
| Text pop-in (Scale overshoot) | 1, 2, 5, 6, 7, 9, 10 | Beginner |
| Ken Burns (Position + Scale on stills) | 2, 3, 4, 5 | Beginner |
| Screen blending (overlays) | 1, 2, 3 | Beginner |
| Layer Styles (Drop Shadow) | 1, 8 | Beginner |
| Precomps | 5, 7, 10, 11 | Intermediate |
| Shape layer animation (circles, buttons) | 7, 10, 11 | Intermediate |
| Staggered reveals | 6, 7, 11 | Intermediate |
| Track Mattes (shine, double exposure) | 11 | Intermediate |
| Radial Wipe (timer) | 10 | Intermediate |
| Text Animators (word reveal) | 2, 5, 6 | Intermediate |
| Time Remapping (speed ramps) | 9 | Intermediate |
| Torn paper compositing | 5, 6 | Intermediate |
| Pulsing expression (badge dot) | 11 | Advanced (but simple expression) |

**Overall production complexity: Intermediate**
A Premiere editor with 6 weeks of focused AE practice can recreate this ad from scratch.
