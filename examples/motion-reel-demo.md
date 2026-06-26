# Motion Reel Demo

This example walks through creating a 15-second motion graphics reel using Dreamscape Agent.

## Step 1: Initialize

```bash
npx hyperframes init dreamscape-reel --non-interactive --example=blank
cd dreamscape-reel
```

## Step 2: Design the Shot Plan

Three scenes:
1. **Title reveal** — "Dreamscape" with gradient text, 3D rotation entrance (3s)
2. **Geometric showcase** — Orbiting rings, pulsing core, particle burst (7s)
3. **CTA** — "Beyond the horizon" kinetic type with glow (5s)

## Step 3: Compose with GSAP

```javascript
// Scene 1: Title reveal
gsap.from(".title", {
  rotationY: 90,
  opacity: 0,
  duration: 1.2,
  ease: "back.out(1.7)"
});

// Scene 2: Orbiting elements
gsap.to(".ring", {
  rotation: 360,
  duration: 8,
  ease: "none",
  repeat: -1
});
```

## Step 4: Render

```bash
npx hyperframes render . -o renders/reel.mp4
```

## Result

A 15-second MP4 with:
- 3D animated title
- Neon geometric elements
- Smooth transitions
- 60fps playback
