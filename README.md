# webgl-d3d11-tf-miscompile

A WebGL2 vertex shader captured with transform feedback (`INTERLEAVED_ATTRIBS`) gives a wrong value in one output,
`atan2(y, x)`, when the same shader also computes an unrelated `log` of its input. The two shaders here differ in exactly
three lines (the three log calls are replaced by `0.0`); the atan2 code is byte-identical in both. Wrong on Chrome's
default Windows backend (ANGLE on Direct3D 11), right on ANGLE's OpenGL backend. No SpawnDev code runs on the page: plain
WebGL2 and two GLSL files.

Live page: https://lostbeard.github.io/webgl-d3d11-tf-miscompile/ (needs WebGL2; run it in Chrome on Windows).

## Reports

- NVIDIA: bug 7244104 (https://developer.nvidia.com/bugs/7244104), filed 2026-12-14. **Reproduced by NVIDIA 2026-12-16**;
  their compiler team is investigating a fix.
- Chromium: https://issues.chromium.org/issues/596544067 (Blink>WebGL), filed 2026-12-14, for an ANGLE driver workaround.
  **Reproduced by Google 2026-12-15** on Windows 11 with an NVIDIA GPU, Chrome 158 to 161, and in builds back to 147.

## Results

| GPU / browser / ANGLE backend | Capture | atan2 without the log | atan2 with the log |
|---|---|---|---|
| NVIDIA RTX 4070, Chrome 159, Windows 11, ANGLE Direct3D 11 (default) | interleaved | 8 of 8 right | **1 of 8 right** (7 are 0) |
| same, ANGLE Direct3D 11 | separate, 2 outputs (`?mode=separate`) | 8 of 8 right | 8 of 8 right |
| same, ANGLE OpenGL 4.5 (`--use-angle=gl`) | interleaved | 8 of 8 right | 8 of 8 right |
| same, ANGLE Direct3D 11 WARP (`--use-angle=d3d11-warp`, Microsoft Basic Render Driver) | interleaved | 8 of 8 right | 8 of 8 right |
| NVIDIA RTX 2060 (Turing), driver 621.47, Chrome 158.0.8127.109, Windows 10 19045, ANGLE Direct3D 11 | interleaved | 8 of 8 right | **1 of 8 right** |
| same, ANGLE Direct3D 11 WARP | interleaved | 8 of 8 right | 8 of 8 right |
| NVIDIA RTX 4070, Firefox 160 and 162, Windows 11 (Firefox's own ANGLE on Direct3D 11; it reports a generic "GTX 980" renderer string for privacy) | interleaved | 8 of 8 right | **1 of 8 right** |
| NVIDIA RTX 2060 (Turing), Firefox 162, Windows 10, ANGLE Direct3D 11 | interleaved | 8 of 8 right | **1 of 8 right** |
| NVIDIA GeForce 940MX (Maxwell), driver 430.63, Firefox 162, Windows 10, ANGLE Direct3D 11 | interleaved | 8 of 8 right | 8 of 8 right |
| Intel HD Graphics 620, Chrome 158, Windows 10, ANGLE Direct3D 11 | interleaved | 8 of 8 right | 8 of 8 right |
| Intel HD Graphics 620, Firefox 161, Windows 10, ANGLE Direct3D 11 | interleaved | 8 of 8 right | 8 of 8 right |
| AMD Radeon RX 590 (Polaris), Chrome 158, Windows, ANGLE Direct3D 11 | interleaved | 8 of 8 right | 8 of 8 right |
| Google Pixel 11 (Imagination PowerVR C-Series CXTP-48-1536), Chrome on Android, ANGLE on Vulkan 1.4.317 (OpenGL ES 3.2), BrowserStack real device | interleaved | 8 of 8 right | 8 of 8 right |
| Apple M6, Chrome 158 on macOS, ANGLE on Metal (BrowserStack real device) | interleaved | 8 of 8 right | 8 of 8 right |

RTX 4070 rows: driver 621.14, Chrome 159.0.8154.59, Windows 11 build 26200.

With ANGLE's Vulkan backend (`--use-angle=vulkan`) these shaders did not compile at all (`getShaderInfoLog` returned
null after about two minutes); a separate problem.

## Where it goes wrong

- **ANGLE's HLSL is faithful.** `WEBGL_debug_shaders.getTranslatedShaderSource` for the two shaders (Chrome 159, D3D11,
  RTX 4070): the translated HLSL differs only by the added log functions and the same three lines in `main`
  (`= float_ctor(f__f32_log(...))` against `= 0.0`). The translated atan2 function (1,105 HLSL lines) is identical in
  both once ANGLE's numbered temporaries (`sNNNN`) are normalized. The varyings, and so the stream-out declaration ANGLE
  builds at link time, are the same for both programs.
- **WARP is right.** The same page in Chrome with `--use-angle=d3d11-warp` (Microsoft Basic Render Driver, the same
  Direct3D 11 path in software) gives the right atan2 for all 8 inputs with the log; `--use-angle=d3d11` on the NVIDIA
  GPU gives 7 of 8 wrong.

**The wrong atan2 is another variable of the shader.** On the RTX 2060 (the same values in Firefox 162 and Chrome) the captured `tf_out_3_s1` holds
`v_382` of `fn_Pow_0_0`: the magnitude of `pow(y, x)` just before its sign is applied (the same shader writes the signed
result to `tf_out_3_s0`). Where `fn_Pow_0_0` returns early for a special case, `v_382` was never written, and the output
holds garbage. All 8 inputs fit, so the output and that variable appear to share a register:

| y | x | right atan2 | captured with the log | abs(pow(y, x)) | `fn_Pow_0_0` |
|---|---|---|---|---|---|
| -1 | 1 | -0.7853982 | 1 | 1 (pow is -1) | computes `v_382` |
| 2 | 2 | 0.7853982 | 4 | 4 | computes `v_382` |
| 0.5 | 2 | 0.2449787 | 0.25 | 0.25 | computes `v_382` |
| 3 | -1 | 1.8925469 | 0.33333334 | 0.33333334 | computes `v_382` |
| 1 | 1 | 0.7853982 | NaN | | returns early (base 1) |
| 1 | 0.5 | 1.1071488 | NaN | | returns early (base 1) |
| 8.938 | 0 | 1.5707964 | 0 | | returns early (exponent 0) |
| 0 | 1 | 0 | 1.4e-45 | | returns early (base 0) |

**Not every NVIDIA GPU is affected.** A GeForce 940MX with driver 430.63 is right; whether that is the older chip
or the older driver is not known yet.

**Two-GPU laptops:** the browser may run on the integrated GPU, which is right. The renderer line at the top of the page names
the vendor (Firefox generalizes the model: "NVIDIA GeForce GTX 980 ... or similar"). On the 940MX laptop only Windows
Settings > System > Display > Graphics settings (firefox.exe, High performance) moved Firefox to the NVIDIA GPU; the NVIDIA
Control Panel's setting did not.

So the wrong value appears after ANGLE's translation, on the hardware driver's side: NVIDIA's Direct3D 11 driver
compiling the shader bytecode (or an ANGLE workaround applied only on NVIDIA, though Firefox's ANGLE build gives the same
wrong result; the HLSL was compared on NVIDIA only).
Same on a second NVIDIA generation (RTX 2060, Turing) and in Firefox (its own ANGLE build) on the RTX 4070; right on
AMD's and Intel's Direct3D 11 drivers (RX 590, HD Graphics 620), on WARP, on Android (PowerVR, Vulkan) and on macOS
(Apple M6, Metal).

## What it does

`index.html` compiles each vertex shader with a trivial fragment shader, captures the vertex outputs with transform
feedback, draws 8 points with the rasterizer discarded, and compares the captured `tf_out_3_s1` (`atan2(y, x)` of two
inputs read with `texelFetch` from `R32F` textures) with `Math.atan2`.

The interleaved capture is 11 varyings: five `highp float` outputs (`tf_out_3_s0` .. `s4`), five `flat highp int`
outputs (`tf_base_3_g0` .. `g4`) and one `flat highp int` mask (`tf_mask_3_w0`). Outputs: `s0` = `pow(y, x)`,
`s1` = `atan2(y, x)`, `s2` .. `s4` = `log(x)`, `log2(x)`, `log10(x)` (with_log) or `0.0` (without_log).

The three changed lines in `main`, `with_log.vert.glsl` -> `without_log.vert.glsl`:

```
-    v_17 = float(_f32_log(v_4));
+    v_17 = 0.0;
-    v_22 = float(_f32_log2(v_4));
+    v_22 = 0.0;
-    v_27 = float(_f32_log10(v_4));
+    v_27 = 0.0;
```

Any one of the three log calls is enough: removing two of them still gives the wrong atan2; removing all three fixes it.
The order in which the programs run in a context does not matter. A 1,011-line extract (the atan2 function, the log
helpers and what they call, with a two-output main) was right, so the trigger needs more of the shader than those
functions; not reduced further. These are the shaders as SpawnDev.ILGPU 5.4.75 (pre-release) generated them from C#
(`MathF.Pow`, `MathF.Atan2`, `MathF.Log*` in one kernel), unmodified apart from the three lines.

## Files

- `index.html`: the page.
- `with_log.vert.glsl`: the shader that gives the wrong atan2 on Direct3D 11.
- `without_log.vert.glsl`: the same shader with the three log calls replaced by `0.0`.

Found 2026-12-13 while making SpawnDev.ILGPU's WebGL math accurate; until this is fixed, SpawnDev.ILGPU keeps the
browser's own `pow` / `atan2` on WebGL (marked as a workaround that points here).
