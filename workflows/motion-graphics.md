# Motion Graphics Production Workflow

## Phase 1: Creative Brief
1. Define project scope, duration, and delivery format
2. Identify brand guidelines, colors, and typography
3. Determine motion style (cinematic, kinetic, minimal, cyberpunk)

## Phase 2: Shot Plan
1. Break down into individual shots/scenes
2. Define transitions between scenes
3. Asset needs assessment (images, fonts, audio)

## Phase 3: Composition
1. Create HyperFrames project: `npx hyperframes init`
2. Design each scene with GSAP timelines
3. Add animations: entrance, emphasis, exit
4. Wire transitions between scenes

## Phase 4: Review
1. Preview with `npx hyperframes preview`
2. Validate with `npx hyperframes lint`
3. Iterate on feedback

## Phase 5: Render
1. Export final video: `npx hyperframes render`
2. Optimize for target platform
3. Deliver with playback instructions

## GSAP Patterns for Motion Graphics

```javascript
// Scene entrance with stagger
gsap.from(".elements", {
  y: 40,
  opacity: 0,
  stagger: 0.08,
  duration: 0.8,
  ease: "power3.out"
});

// Continuous loop
gsap.to(".orb", {
  y: -20,
  duration: 2,
  ease: "sine.inOut",
  yoyo: true,
  repeat: -1
});

// 3D transform
gsap.to(".card", {
  rotationY: 180,
  scale: 1.1,
  duration: 1.5,
  ease: "back.out(1.7)"
});
```
