# VOLTRUN

A one-file 3D endless runner. Three lanes, no brakes.

Play: https://bothanout.github.io/voltrun/

- Single `index.html`, three.js 0.187.0 from jsDelivr, everything else procedural (no image, model or audio assets).
- Render stack: ACES filmic tone mapping, PMREM room environment, shadow map, UnrealBloom post chain.
- Touch: swipe left/right to change lane, up to jump, down to slide, tap to jump. Keyboard: arrows/WASD, space, R to restart, M to mute.
- Score and best run are kept in localStorage.
