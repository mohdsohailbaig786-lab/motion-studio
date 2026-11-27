# Motion Studio

Canvas 2D par local-first motion graphics scene maker.

**Live:** https://mohdsohailbaig786-lab.github.io/motion-studio/

## Kaise istemal karein
1. Demo mein 5 alag scenes pehle se hain. Play dabayein; scrubber se waqt badlein.
2. Scene Edit se us scene par jayein. Text, Urdu second line, duration, rang aur easing badlein.
3. Preset gallery se 12 ready scenes ek tap mein add karein. Duplicate, arrows aur delete se sequence banayein.
4. 16:9 YouTube, 9:16 Shorts ya 1:1 square chunein. Redmi 8 ke liye default 360p, 35 stars behtar hain.
5. Project automatic localStorage mein save hota hai. JSON nikalein se backup; JSON kholein se import. Browser data clear karne se local projects mit sakte hain.
6. Video render: Auto mein local Mediabunny + WebCodecs AVC MP4 (AAC/Opus voiceover ke saath) pehle try hota hai. Unsupported browser par real-time MediaRecorder WebM fallback. WebM option se seedha WebM record karein. Render ke baad download link dabayein. PNG current frame alag export hota hai.
7. Voiceover file attach karein to preview mein audio aur MP4 (AAC ya Opus available ho) aur WebM export mein audio track record hota hai jab browser ijazat de. Audio failure par video-only saaf bataya jata hai. Audio files JSON/localStorage mein shamil nahin; reload ke baad dobara attach karein.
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
Anbiya aur Sahaba ki visual depiction bilkul nahin. Sample content sirf zikr/ilm ke alfaaz, roshni aur geometry hai. Imported images bhi sirf symbolic/geometry rakhein; kisi shakhs ki depiction nahin. Koi analytics ya server upload nahin.

## Offline aur source
Vanilla index.html, style.css, app.js; no runtime CDN. Versioned service-worker cache only touches motion-studio-* caches. Noto Arabic font is embedded locally in font.css; Roman uses system fonts. Some older browsers may lack codecs/install/Wake Lock support. Real Redmi 8 performance is device-dependent.

## Third-party licenses
- Noto Nastaliq Urdu Arabic subset, Copyright 2022 The Noto Project Authors: SIL OFL 1.1, see OFL.txt. Font source: Google Fonts / notofonts/nastaliq.
- Unmodified Mediabunny 1.40.0 bundle: MPL-2.0, see MEDIABUNNY-LICENSE.txt. Source: https://github.com/Vanilagy/mediabunny (v1.40.0); vendored file mediabunny.mjs.

## Motion Studio v2
- Har scene ka Cut / Crossfade / Slide / Zoom / Wipe agley scene ki boundary par lagta hai. Transition us scene ke aakhri hisse mein hota hai; total duration nahin barhta.
- Voiceover attach karne par Auto export AVC video + AAC audio MP4 (AAC na ho to Opus-in-MP4) banata hai. AAC unavailable ho to Opus-in-MP4 try hota hai; dono audio codecs ya AVC unavailable hon to WebM fallback. Opus-in-MP4 purane phone/video editors mein supported nahin ho sakta. Audio timeline par zero se shuru, chhoti audio ke baad silence aur lambi audio timeline ke end par trim hoti hai. MP4 decode ke liye audio RAM mein khulti hai: Redmi par chhoti audio rakhein.
- Tools > Script se scenes: Roman Urdu script paste karein, 3–18 max alfaaz chunein; sentence/newline aur word limits se kinetic scenes timeline mein add hote hain (100 scenes limit).
- Har scene mein PNG/JPEG/WebP background import, dim aur blur. 1280px tak JPEG resize, project JSON mein image shamil. LocalStorage bhar sakti hai: JSON backup karein. Video backgrounds jaan-boojh kar supported nahin, low-end phone ki reliability ke liye.
- Brand kit mein channel, tagline, 3 colors aur Roman font save karein. Naye scenes colors/font lete hain; naye intro/lower channel text bhi lete hain. Apply se existing intro/lower thirds update hote hain. Urdu Nastaliq auto rehta hai.
- Countdown timer: countFrom seconds se ticking number/ring; duration alag se match karein. Quote card: decorative frame aur graceful entry/exit. Dono presets mein hain.
- Batch: 16:9 / 9:16 / 1:1 aur 360p / 720p select karke queue chalayen. Ek waqt mein ek render; har output ka alag download link. Queue aur links sirf current session mein; defaults 360p.
- Original five-second 640×360 demo: [GitHub sample](samples/demo.mp4), [Pages video](https://mohdsohailbaig786-lab.github.io/motion-studio/samples/demo.mp4).
