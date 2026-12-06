# Jonaki — Design System
### For Google Stitch AI generation · Penpot design reference · Developer handoff

---

## Project Overview for Google Stitch

You are generating UI designs for **Jonaki (জোনাকি)** — a free, offline-first gamified learning app for children in underserved communities globally, starting in Bangladesh.

**Emotional goal of every screen:** A child who has never had something built for them should open this app and feel — for the first time — that this was made *for* them. Warm. Joyful. Safe. Adventure-like.

**What this is NOT:** Corporate. Cold. Western default. Charity-flavoured. Duolingo-copy. It should feel like an illustrated children's book came alive.

**Three apps on Google Play:**
- **Jonaki Kids** — Ages 5–12, foundation learning, adventure maps (this is the primary design reference)
- **Jonaki Learn** — Ages 13–18, pathways, slightly more mature tone
- **Jonaki Skills** — Adults 18+, professional courses, warmer professional tone

---

## Colour System

### Primary Palette
```
Deep Plum:     #4C2148  — dark backgrounds, depth, night map
Crimson:       #AA3150  — secondary accent, Jonaki Learn identity
Lime:          #B6DB00  — active elements, achievements, energy
Olive:         #A7AE70  — nature elements, secondary greens
Bright Yellow: #F4F75C  — stars, rewards, sunshine, celebration
Blush Pink:    #FFC2D1  — soft UI, gentle feedback, girl characters
Cream:         #FCFAE4  — all light backgrounds (never pure white)
Sky Blue:      #36BDE2  — water maps, interactive, correct answer secondary
Fresh Green:   #6AC758  — jungle maps, correct answers, life elements
Peach:         #FCA358  — primary CTA buttons, warmth, main action
Rose:          #D15A70  — achievements, female-coded characters, map accents
```

### Never Use
- Pure white `#FFFFFF` → use Cream `#FCFAE4` instead
- Pure black `#000000` → use Deep Plum `#4C2148` instead
- Red for wrong answers → use Olive `#A7AE70` with a gentle tone instead

### Semantic Assignments
```
Primary button:        #FCA358 (Peach)
Secondary button:      #36BDE2 (Sky Blue)
Correct answer:        #6AC758 (Fresh Green)
Not-yet answer:        #A7AE70 (Olive) — NEVER red
Celebration:           #F4F75C (Bright Yellow) + #FCA358 (Peach)
Map background (day):  #6AC758 (Fresh Green) or theme-specific
App background light:  #FCFAE4 (Cream)
App background dark:   #4C2148 (Deep Plum)
Stars / XP:            #F4F75C (Bright Yellow)
Badges:                #FCA358 (Peach) border + #F4F75C fill
```

### Adventure Map Themes
Each chapter of content has its own map environment:
```
Jungle:      bg #6AC758  + elements #B6DB00, #A7AE70, #4C2148
Desert:      bg #FCA358  + elements #F4F75C, #A7AE70, #AA3150
Underwater:  bg #36BDE2  + elements #4C2148, #FFC2D1, #B6DB00
Night Sky:   bg #4C2148  + elements #F4F75C, #36BDE2, #FFC2D1
Meadow:      bg #6AC758  + elements #FFC2D1, #F4F75C, #B6DB00
Mountain:    bg #A7AE70  + elements #4C2148, #FCFAE4, #36BDE2
Ocean:       bg #36BDE2  + elements #FCFAE4, #6AC758, #4C2148
```

---

## Typography

### Fonts Used
```
English headlines:   Nunito — Variable (weights 200–900) — fun, rounded, playful
English body text:   Nunito — Regular 400 / SemiBold 600
Bengali headlines:   Hind Siliguri — Bold 700
Bengali body text:   Hind Siliguri — Regular 400
Neurodivergent mode: OpenDyslexic — Regular (replaces all body text)
```

### Type Scale (Flutter sp units)
```
Display:  36sp  Nunito 900  — Grade complete! Big moments
H1:       28sp  Nunito 800  — Screen titles
H2:       22sp  Nunito 700  — Section headers
H3:       18sp  Nunito 700  — Card titles, lesson names
Body:     16sp  Nunito 400  — All lesson content (minimum size)
Caption:  14sp  Nunito 400  — Secondary info, labels
Small:    12sp  Nunito 600  — Badges, tags
```

### Typography Rules
- Minimum body text: 16sp — never smaller
- Line height: 1.6× font size for body text
- Left-aligned always — never justified (hard for dyslexic readers)
- Bengali and English appear side by side on every lesson screen
- Bengali text is always the primary text — slightly larger than English companion

---

## Screen Architecture

### App 1 — Jonaki Kids: Complete Screen Flow

```
[1. Splash Screen]
  → Background: Deep Plum #4C2148
  → Jonaki firefly mascot: centred, glowing animation
  → App name: জোনাকি in Nunito 900, Cream
  → Auto-navigate after 2 seconds
  → No buttons

        ↓ (first launch only)

[2. Onboarding]
  → Ask for child's name (big friendly input)
  → Character selection: 4–6 illustrated characters to pick from
    (diverse skin tones, genders — all drawn by app creator)
  → Language pick: বাংলা or English (or both)
  → Skip available: small text link, not prominent
  → Save to device, never to cloud

        ↓

[3. Home Map — THE MAIN HUB]
  → Full-screen illustrated adventure map background
  → Map theme changes per chapter (Jungle / Desert / Underwater etc.)
  → Lesson nodes scattered across the map as circular buttons
  → Path/road connecting nodes with a winding trail
  → Node states:
      Completed: full colour + ✓ star
      Current: glowing pulse animation, large
      Locked: grey + lock icon (soft, not harsh)
  → Firefly mascot sits on the current node, breathing animation
  → Bottom navigation: Home 🏠 · Progress 📊 · (future: Profile)
  → Elements: trees, rocks, mushrooms, animals relevant to the map theme
  → Fire, wind particle effects as ambient animation
  → Characters: crab, firefly, bird visible in background
  → NO clutter — max 3 UI elements visible at once in ADHD mode

        ↓ (tap a lesson node)

[5. Lesson Screen]
  → Top: progress bar (Peach fill, Cream background)
  → Content card: Cream background, Deep Plum text, 16px border radius
  → Illustration: top 40% of card — full bleed, rounded top corners
  → Bengali text: Hind Siliguri 18sp, Deep Plum
  → English text: Nunito 14sp, Olive (below Bengali)
  → Audio button: Peach speaker icon — tapping reads text aloud
  → Firefly mascot: 80px, bottom-right corner, idle animation
  → "পরের দিকে →" button: full width, Peach, 60px height, 12px radius
  → For story lessons: full-screen illustrated panel, tap to advance
  → Music: ambient background audio per map theme

        ↓ (interactive story / animated lesson variant)

[5b. Story Lesson Screen]
  → Full-screen illustration taking up 60% of screen
  → Characters animate and speak (speech bubbles)
  → Tap anywhere to advance
  → Audio plays automatically
  → Bengali speech bubble primary, English smaller below
  → No UI chrome visible during story — immersive

        ↓ (after lesson content)

[Question / Assessment Screen]
  → Clean card layout
  → Question text: Bengali 20sp Nunito Bold, with English below
  → 3 or 4 answer options: cards, white background, Olive border
  → Correct: card fills Fresh Green, mascot does Correct animation
      Feedback text: "দারুণ!" in Bright Yellow
      Lottie sparkle animation plays
  → Not yet: card fills Olive (not red), mascot does Encouraging animation
      Feedback text: "আবার দেখি" in Olive
      No punishment, no counter, no harsh visual
  → Continue button: appears after answer

        ↓

[6. Level Complete]
  → Full screen Peach → Bright Yellow gradient
  → Mascot: Celebrating animation, full screen size
  → Confetti Lottie animation
  → Stars earned: 3 large yellow stars fill in with animation
  → "চমৎকার!" in Nunito 900 white 40sp
  → XP coins animate upward
  → "পরের দিকে" button: white, Peach text
  → Auto-returns to [3. Home Map] after 3 seconds OR button tap

        ↓ (tap lock icon on map)

[7. Parental Gate]
  → Simple arithmetic question: "৩ × ৭ = ?"
  → Number pad input
  → Purpose: confirm an adult is present before opening Parent Portal
  → Warm but clear: "অভিভাবকের জন্য" (For parents)
  → Get it right → Parent Portal opens
  → Get it wrong → "আবার চেষ্টা করুন" — try again

        ↓

[8. Parent Portal]
  → Progress reports per child
  → Time spent, lessons completed, mastery scores
  → Download certificate QR codes
  → Privacy settings: data stored on device only
  → Notification preferences
  → Language settings
  → Visual style: slightly more formal — still warm, less playful
  → Deep Plum accents instead of Peach

[4. Progress Screen — via bottom nav]
  → Stars collected per chapter
  → Streak: how many days in a row
  → Certificates earned
  → Character shown wearing earned achievements
  → Gentle celebration if streak is active
```

---

## Character & Illustration Style

### Jonaki Mascot (Main Character)
- A small glowing firefly — warm, genderless, universally lovable
- Body: round, soft, warm glow (Peach/Yellow inner light)
- Eyes: large, expressive — the entire emotional range lives here
- Wings: translucent, simple
- No specific ethnicity or cultural markers — belongs to every child
- File: `jonaki_mascot.riv` — Rive animation with 6 states

**Mascot animation states:**
```
Idle:         slow glow pulse, slight float — loops forever
Correct:      arms up, eyes wide, bright flash — plays once 2s
Encouraging:  lean forward, soft smile, nod — plays once 2s (NOT sad)
Thinking:     head tilt, squint — loops while waiting
Celebrating:  maximum energy, bounce, sparkles — plays once 3s
Walking:      walk cycle for map movement — loops
```

### Other Characters
- **Crab:** Red-orange, friendly, lives in underwater/beach maps
- **Bird:** Small, colourful, perches on tree nodes in jungle maps
- **Wind sprite:** Semi-transparent, pastel, swirls in meadow maps
- **Fire sprite:** Warm orange-red, animated flicker, in mountain/desert maps
- All characters: flat illustration style, thick outlines (3–4px), large eyes

### Illustration Style (for app creator to follow)
- Flat with soft gradient fills (not pure flat)
- Thick outlines 3–4px for characters (thinner 1–2px for backgrounds)
- Expressive faces — large eyes, readable emotion at any screen size
- **Diversity by default:** Various skin tones, no Western default
- Show rice paddies, rivers, markets, village paths — not Western environments
- Warm, saturated colours matching the palette above
- All backgrounds: no sharp edges, organic/rounded shapes

---

## Component Specs

### Buttons
```
Primary CTA:       Peach #FCA358 · Cream text · 60px height · 12px radius · full width
Secondary:         Cream bg · Peach border 2px · Peach text · same size
Destructive:       Olive bg · never red
Disabled:          40% opacity of primary
Minimum touch:     48×48px (accessibility minimum)
```

### Cards (Lesson / Content)
```
Background:   Cream #FCFAE4
Border radius: 16px
Shadow:        0px 4px 16px rgba(76,33,72,0.12)
Padding:       16px all sides
```

### Map Nodes
```
Completed:  Full colour fill + ✓ star — size 64px
Current:    Full colour + pulsing glow animation — size 72px
Locked:     40% opacity + lock icon — size 64px
Node shape: Circle
Label:      Nunito Bold 14sp, white, below node
```

### Progress Bar
```
Height:    8px
Fill:      Peach #FCA358 gradient to Bright Yellow #F4F75C
Background: Olive 20% opacity
Ends:       Fully rounded
```

### Bottom Navigation
```
Icons:      Rounded, Lucide style, 24px
Active:     Peach colour + small dot indicator
Inactive:   Olive colour
Background: Cream with soft top shadow
Height:     64px + safe area bottom padding
```

---

## Motion & Animation Principles

### Tone of all animations
Bouncy. Alive. Physical. Like a cartoon character — not a corporate UI.

### Key numbers
```
Button press:      scale 0.95 → 1.0, 100ms ease
Card appear:       slide up + fade, 200ms ease-out
Correct answer:    card scale 1.0 → 1.05 → 1.0, 300ms
Map node pulse:    scale 1.0 → 1.08 → 1.0, 2s loop ease-in-out
Screen transition: slide left (forward) / slide right (back), 250ms
```

### Lottie Animation Files
```
confetti_burst.json    → Grade complete, 2–3s, one-shot
sparkle_correct.json   → Correct answer, 0.5s, one-shot
coin_xp.json           → XP earned, 1s, one-shot
loading_firefly.json   → Loading/downloading, loops
achievement_badge.json → Badge unlock, 1.5s, one-shot
```
All files under 50KB. Search on lottiefiles.com for free versions.

---

## Modes (Accessibility)

| Mode | What Changes |
|------|-------------|
| Standard | Full experience as designed |
| ADHD | 3-min sessions · reward every 2 questions · max 3 screen elements · break reminders |
| Dyslexia | OpenDyslexic font · wider line spacing · Cream background forced · word-by-word audio highlight |
| Low Literacy | Icons lead all navigation · audio instructions before every interaction · tap to hear |
| Bionic Reading | First half of every word bolded programmatically (implemented in code via text-vide library) |

---

## Google Stitch Prompts — Use These

When using Google Stitch to generate wireframes or mockups, paste the relevant prompt below.

### Prompt: Home Map Screen
```
Design a mobile app home screen for a children's learning app called Jonaki (ages 5–12). 
The screen is a full-bleed illustrated adventure map with a jungle theme. 
Background: bright fresh green #6AC758 with illustrated trees, grass, mushrooms.
A winding path/trail connects circular lesson nodes across the screen.
Nodes: 64px circles — some full-colour (completed), one larger glowing (current lesson), some greyed out (locked).
Labels below each node in Bengali and English.
A small glowing firefly character sits on the current lesson node.
Bottom navigation bar: cream background, 3 icons (home, progress, settings).
No statistics visible on this screen. Pure adventure map feel.
Style: flat illustration with soft gradients, thick outlines, warm saturated colours.
The feeling: a child opening a picture book that came alive.
Colour palette: #6AC758 #B6DB00 #FCA358 #F4F75C #FCFAE4 #4C2148
```

### Prompt: Lesson Screen
```
Design a mobile lesson screen for a children's learning app.
Top: orange progress bar showing 40% completion, Cream background behind it.
Centre: a large content card (Cream background, 16px rounded corners, soft shadow).
Inside card top: an illustration taking up 40% of the card height — a child listening to nature sounds.
Below illustration: Bengali text "তোমার চারপাশে শোনো" (18sp bold) with English translation below (14sp grey).
Bottom of card: a speaker/audio button in Peach colour.
Bottom-right corner: a small glowing firefly character (80px).
Bottom of screen: a wide Peach button "পরের দিকে →" (Next).
Style: warm, playful, clean. No clutter.
Colours: #FCFAE4 #FCA358 #4C2148 #6AC758 #F4F75C
```

### Prompt: Question Screen — Correct State
```
Design a multiple-choice question screen for a children's learning app.
Question text: Bengali in bold at top, English translation below it in smaller size.
Four answer cards below: white background, soft Olive border. 
One card is selected and correct: it fills with Fresh Green #6AC758, has a checkmark.
Above the cards: a small glowing firefly mascot with arms raised (celebrating).
Sparkle/star Lottie animation around the correct card.
Warm feedback text: "দারুণ!" in Bright Yellow below the cards.
A "পরের দিকে" Continue button at the bottom in Peach.
NO red anywhere. NO percentage scores. NO punishing visual language.
Style: warm, encouraging, joyful. The feeling of a hug.
```

### Prompt: Level Complete Screen
```
Design a level completion celebration screen for a children's learning app.
Full screen Peach to Bright Yellow gradient background.
Centre: a large glowing firefly mascot at maximum energy, arms wide, bouncing.
Confetti elements scattered across the screen.
3 large yellow stars filling in from left to right.
Text: "চমৎকার!" in Nunito 900 white 44sp.
Below: XP coins animating upward.
Small "পরের দিকে" button at the bottom, white, Peach text.
The feeling: winning something that genuinely matters.
```

### Prompt: Splash Screen
```
Design a splash screen for a children's learning app called Jonaki.
Background: Deep Plum #4C2148, fills entire screen.
Centre: a glowing firefly character — soft warm light, round body, large expressive eyes, semi-transparent wings.
Glow radiates outward in soft Peach/Yellow tones.
Below the character: "জোনাকি" in Nunito ExtraBold, Cream colour, 40sp.
Below that: "Jonaki" in smaller Nunito Regular, Cream 50% opacity, 18sp.
No buttons. Pure immersive moment before the app begins.
The feeling: discovering something magical in the dark.
```

---

## What the App Creator Will Illustrate

The following will be hand-illustrated by the app creator and added as assets:

- All adventure map backgrounds (Jungle, Desert, Underwater, Night Sky, Meadow, Mountain, Ocean)
- The Jonaki firefly mascot (all 6 expressions)
- Supporting characters: Crab, Bird, Wind sprite, Fire sprite
- All lesson illustrations (diverse children, Bengali environments)
- Map elements: trees, rocks, bushes, mushrooms, water, sand dunes, coral

**Format:** Export from Figma/Penpot or drawing app as PNG at 2× resolution. Max 200KB per illustration. Compress at tinypng.com before adding to project.

---

## File Locations in Project

```
assets/
├── animations/
│   ├── rive/jonaki_mascot.riv
│   └── lottie/ (5 JSON files)
├── images/
│   ├── maps/ (map backgrounds per theme)
│   ├── characters/ (Jonaki + supporting characters)
│   ├── grade1/ through grade5/ (lesson illustrations)
│   └── ui/ (icons, buttons, backgrounds)
├── audio/
│   ├── grade1/ (Bengali narration MP3s)
│   ├── feedback/ (correct, not-yet, chime)
│   └── music/ (ambient per map theme)
└── fonts/
    ├── Nunito-variable.ttf
    ├── HindSiliguri-Regular.ttf
    ├── HindSiliguri-Bold.ttf
    └── OpenDyslexic-Regular.ttf
```

---

*Design System v1.0 · Jonaki · CC BY-NC-SA 4.0*
*github.com/henaswarnali-tech/Jonaki*
