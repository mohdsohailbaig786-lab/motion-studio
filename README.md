# Motion Studio

Canvas 2D par local-first motion graphics scene maker.

**Live:** https://mohdsohailbaig786-lab.github.io/motion-studio/

## Kaise istemal karein
1. Demo mein 5 alag scenes pehle se hain. Play dabayein; scrubber se waqt badlein.
2. Scene Edit se us scene par jayein. Text, Urdu second line, duration, rang aur easing badlein.
3. Preset gallery se 12 ready scenes ek tap mein add karein. Duplicate, arrows aur delete se sequence banayein.
4. 16:9 YouTube, 9:16 Shorts ya 1:1 square chunein. Redmi 8 ke liye default 360p, 35 stars behtar hain.
5. Project automatic localStorage mein save hota hai. JSON nikalein se backup; JSON kholein se import. Browser data clear karne se local projects mit sakte hain.
6. Video render: Auto mein local Mediabunny + WebCodecs AVC MP4 (video-only) pehle try hota hai. Unsupported browser par real-time MediaRecorder WebM fallback. WebM option se seedha WebM record karein. Render ke baad download link dabayein. PNG current frame alag export hota hai.
7. Voiceover file attach karein to preview mein audio aur WebM export mein audio track record hota hai jab browser ijazat de. Audio failure par video-only saaf bataya jata hai. Audio files JSON/localStorage mein shamil nahin; reload ke baad dobara attach karein.
8. Export mein screen ko saamne rakhein. Wake Lock best-effort hai; unsupported browser ya battery restrictions mein screen khud band ho sakti hai. Lambi/high-res projects RAM use karte hain.
9. Install karein button ya browser menu se PWA install karein. Pehli online load aur cache complete hone ke baad offline chalti hai.

## Scenes
- Islamic geometry: rotating procedural 8-point star tiles; authentic girih construction ka lightweight approximation.
- Noor: pulsing radial glow + rays.
- Kinetic: word-by-word eased reveal with keyword accent.
- Naat: locally vendored Noto Nastaliq Urdu top line + staggered Roman bottom line; navy/gold preset.
- Cosmos: low-count 2D moving stars with depth-like speeds and gradient nebula feel, not a 3D simulation.
- Counter: eased number count, Indian/international formatting.
- Location: stylized grid, glowing pin and zoom; no real maps or geocoding.
- Comparison: opposing sliding panels and VS labels.
- Intro: glow burst + underline sweep, 3-second preset.
- Lower third: slide-in, hold, slide-out with configurable entry/exit durations.

## Adab
Anbiya aur Sahaba ki visual depiction bilkul nahin. Sample content sirf zikr/ilm ke alfaaz, roshni aur geometry hai. Koi external images, analytics ya uploads nahin.

## Offline aur source
Vanilla index.html, style.css, app.js; no runtime CDN. Versioned service-worker cache only touches motion-studio-* caches. Noto Arabic font is embedded locally in font.css; Roman uses system fonts. Some older browsers may lack codecs/install/Wake Lock support. Real Redmi 8 performance is device-dependent.

## Third-party licenses
- Noto Nastaliq Urdu Arabic subset, Copyright 2022 The Noto Project Authors: SIL OFL 1.1, see OFL.txt. Font source: Google Fonts / notofonts/nastaliq.
- Unmodified Mediabunny 1.40.0 bundle: MPL-2.0, see MEDIABUNNY-LICENSE.txt. Source: https://github.com/Vanilagy/mediabunny (v1.40.0); vendored file mediabunny.mjs.
- 
