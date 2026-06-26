# Video Production Workflow

## Pipeline Overview

```
Brief → Script → Voiceover → Storyboard → Compose → Render → Deliver
```

## Phase 1: Script & Narrative
- Define target audience and platform
- Write script with tone control (professional, casual, dramatic)
- Structure: hook → problem → solution → call-to-action
- Generate narrator scripts JSON for multi-scene productions

## Phase 2: Voiceover & Audio
- Generate voiceover with provider selection:
  - **ElevenLabs**: Most natural, best for narration
  - **HeyGen**: Good for multilingual
  - **Kokoro**: Free local option
- Generate background music matching mood:
  - Energetic, cinematic, minimal, ambient
- Audio ducking: voiceover leads, music follows

## Phase 3: Visual Composition
- Design each scene as HyperFrames HTML
- Apply consistent brand palette and typography
- Animate with GSAP for smooth motion
- Add transitions between scenes

## Phase 4: Render & Export
- Format selection:
  - **MP4**: Standard web video
  - **WebM**: Transparent overlay
  - **MOV**: ProRes for post-production
- Quality presets: draft, standard, production
- Final verification with lint + inspect

## Platform Presets

| Platform | Duration | Aspect Ratio | Style |
|----------|----------|-------------|-------|
| YouTube | 3-15 min | 16:9 | Cinematic |
| TikTok/Reels | 15-60s | 9:16 | Vertical, energetic |
| LinkedIn | 30-90s | 1:1 | Professional |
| Website | 30-120s | 16:9 | Brand-forward |
