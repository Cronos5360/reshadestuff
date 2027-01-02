## Changes

**Features**
- New "Main" menu: game and monitor colour curves (sRGB / Gamma 2.2)
- New "White Point Boost" slider (default 1.2, same as the previous fixed value)

**Fixes**
- Full-screen local luminance textures; per-pixel temporal smoothing removed to avoid trails in motion
- LAB lightness gamma now applied after the contrast passes
- Fixed the micro contrast noise threshold and debug view
- Micro contrast now compares against the centre pixel from before local contrast
- White point only affects the processed image
- Bloom extraction now done in linear RGB (bloom was barely visible)
- Bloom layers 2 and 3 sample mipmaps to skip fewer source pixels
- Adaptive bloom now also works with adaptation disabled
- No more clipping to 1.0 before tonemapping; improved gamut mapping
- Safer squaring instead of pow() on possibly negative values

**Cleanup**
- Removed unused functions and an unreachable branch

## Breaking change
Local adaptation now pivots around middle gray (0.18) instead of the adapted
luminance. Existing presets will look different: retune "Local Adaptation
Strength" and "Fixed Luminance" (or the adaptation settings).

## Testing
- Compiles with the ReShade FX compiler (HLSL and GLSL output)
- Tested in game in Guild Wars 2: AgX, ACES, bloom and adaptation all work

Modified by Cronos5360, with Claude (Anthropic).
