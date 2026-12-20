# Picky Glow

![](https://img.shields.io/badge/unity-6000.6%2B-000.svg) ![](https://img.shields.io/badge/render%20pipeline-URP%2017.6.0%2B-blue.svg) ![](https://img.shields.io/badge/version-1.0.0-green.svg)

A selective geometry glow and outline solution for Unity (**URP**). Built around an automatically injected Render Graph pass (`UnsafePass`), **Picky Glow** requires only a single component — no manual Renderer Feature configuration — and supports multi-scale bloom pyramids, selectable **Gaussian** and **Dual Kawase** blur algorithms, HDR colors, stencil filtering, Edit Mode preview, and custom mask materials.

<p align="center">
  <img src="./Images/picky_glow_preview.jpeg" alt="Picky Glow Preview" width="800" />
</p>

## Requirements

- **Unity 6.6 (6000.6.4f1)** or newer.
- **Universal Render Pipeline (URP) 17.6.0** or newer *(natively supports Render Graph via `UnsafePass`, with all rendering steps cleanly grouped in the Frame Debugger)*.
- *Built-in Render Pipeline and HDRP are not supported.*

## Installation

1. Purchase and download **Picky Glow** from the [Unity Asset Store](https://assetstore.unity.com/packages/slug/448518) (or via short link [u3d.as/4rff](https://u3d.as/4rff)).
2. Open `Window > Package Manager`, switch to **My Assets**, and click **Import**.

## Quick Start

1. Add the **`Picky Glow`** component to any active GameObject in your scene. The URP render pass is injected automatically and previews live in both **Edit Mode** and **Play Mode** — no Renderer Feature setup is needed.
2. Assign the objects you want to highlight to a dedicated Unity **Layer** and/or URP **Rendering Layer**, then select it in **`Layer Mask`** / **`Rendering Layer Mask`**.
3. Adjust **`Scatter`** and **`Color`** (HDR supported) to dial in anything from a soft outer halo to a sharp outline contour.
4. Toggle the effect on or off at any time by **enabling or disabling the `Picky Glow` component** (in the Inspector checkbox or via `enabled` in C#).

> **Note:** Opaque and transparent objects with a compatible `UniversalForward` shader pass are included in the initial glow mask. The built-in mask pass is depth-tested (`ZTest LEqual`, `Cull Back`) and supports GPU Instancing. Transparent objects are rendered as solid geometry in the mask — alpha transparency and source material textures are not preserved unless handled via a custom **Mask Material**.

## Component Reference

### Picky Glow

<img src="./Images/picky_glow_inspector.jpg" alt="Picky Glow Inspector" width="550" />

Attach this single component (`[ExecuteAlways]`) to enable selective glow in your scene. **The effect is controlled directly by the component's enabled state** — enabling or disabling the component turns the render pass on or off.

Core settings stay compact at the top, while rendering, blur, and stencil controls are grouped under **Advanced**. All animated properties synchronize automatically with Unity's **Animation** and **Timeline** systems (`OnDidApplyAnimationProperties`).

#### Core Settings

- **Scatter (`0.0–1.0`, default `0.9`):** Controls the contribution of lower-resolution glow levels during upsampling. Higher values produce a wider, more diffuse glow; lower values keep the effect tighter.
- **Color (HDR):** Controls the glow tint and overall intensity. Glow is composited additively (`glow * Color.rgb * Color.a`), where alpha controls overall intensity and RGB supports HDR values above `1.0`.
- **Layer Mask:** Selects which Unity Layers contribute to the glow mask.
- **Rendering Layer Mask:** Selects which URP Rendering Layers contribute to the glow mask, enabling per-renderer filtering without consuming extra standard layers.

#### Advanced — Rendering

- **Render Pass Event:** Specifies when the glow pass is injected into the URP pipeline (default: `After Rendering Transparents`).
- **Down Sample Power (`1–5`, default `3`):** Controls the number of downsampling levels used to build the multi-scale glow pyramid. Higher values produce a wider glow at increased GPU cost.
- **Blur Mode:** Selects the blur algorithm used to build and reconstruct the glow pyramid:
  - **Gaussian:** Separable Gaussian blur (9-tap horizontal + bilinear-optimized 5-tap vertical) with configurable **Upsampling Mode**:
    - **Upsampling Mode (`Bilinear` / `Bicubic`):** Controls the filtering method used to reconstruct lower-resolution glow levels during upsampling. `Bicubic` produces smoother falloff; `Bilinear` is faster.
  - **Dual Kawase:** Fast 5-tap downsample and 8-tap tent upsample pyramid — ideal for performance-sensitive targets such as mobile and XR:
    - **Upsample Offset (`0.5–2.0`, default `1.0`):** Scales the sampling radius of the Dual Kawase upsampling kernel. Higher values increase glow spread.
- **Mask Material:** Optional material used exclusively for rendering the initial glow mask, replacing the built-in mask pass when assigned.

#### Advanced — Stencil

Picky Glow supports full stencil buffer configuration on its composite pass to control where the glow is applied and how overlapping silhouettes behave.

- **Compare Function:** Comparison function used for stencil filtering (default: `Disabled`).
- **Stencil ID (`0–255`, default `0`):** Reference value used for stencil comparison.
- **Stencil Operation:** Operation performed on the stencil buffer when the stencil test passes (default: `Keep`).
- **Stencil Read Mask (`0–255`, default `255`):** Bit mask applied when reading stencil values during comparison.
- **Stencil Write Mask (`0–255`, default `255`):** Bit mask specifying which stencil bits can be modified by the stencil operation.

## HDR Support & Tonemapping

Picky Glow supports High Dynamic Range (HDR) color values, allowing RGB components above the standard `0–1` range to retain brightness beyond SDR.

To use HDR colors:

1. Enable **HDR** in your URP Asset.
2. Ensure **HDR** is enabled on the Camera (or set to *Use Pipeline Settings*).
3. If rendering into a custom `RenderTexture`, use an HDR-compatible `GraphicsFormat`.
4. Use the HDR Color Picker on the **`Color`** property to set RGB values above `1.0`.

**Tonemapping:** With the default `After Rendering Transparents` injection point, Picky Glow composites its result before URP post-processing. Any subsequent tonemapping processes the glow together with the scene. Without tonemapping on SDR output, bright HDR highlights may clip.

> **Note:** HDR rendering and HDR Display Output are separate features — an HDR display is not required to use HDR glow colors.

## Custom Mask Materials

Assigning a **`Mask Material`** overrides the built-in mask pass. This is useful when glowing objects rely on custom vertex deformation (such as wind or procedural displacement) or require custom masking logic.

- The custom shader must contain a valid pass at **pass index `0`**.
- The pass must output the mask value in its **red (`R`) channel**.
- Source material properties from the scene object are not transferred automatically — any required vertex deformation or alpha clipping must be implemented directly in the custom mask shader.

When **`Mask Material`** is left as `None`, Picky Glow uses its built-in single-channel mask pass automatically.

## Scripting API

You can toggle the glow effect on or off at runtime using the standard `Behaviour.enabled` property (`_glow.enabled = true / false;`).

```csharp
using PickyGlow;
using UnityEngine;

[RequireComponent(typeof(PickyGlow.PickyGlow))]
public class GlowPulseController : MonoBehaviour
{
    [SerializeField, ColorUsage(true, true)]
    private Color _baseColor = new Color(0f, 0.8f, 2f, 1f);

    [SerializeField] private float _pulseSpeed = 2f;

    private PickyGlow.PickyGlow _glow;

    private void Awake()
    {
        _glow = GetComponent<PickyGlow.PickyGlow>();
        _glow.enabled = true; // Enable or disable the component to toggle the effect.
        _glow.BlurMode = GlowBlurMode.Gaussian;
        _glow.UpsamplingMode = GlowUpsamplingMode.Bicubic;
        _glow.DownSamplePower = 4;
    }

    private void Update()
    {
        float t = 0.5f + 0.5f * Mathf.Sin(Time.time * _pulseSpeed);

        // Smoothly pulse scatter and alpha intensity at runtime.
        _glow.Scatter = Mathf.Lerp(0.4f, 0.9f, t);

        Color color = _baseColor;
        color.a = Mathf.Lerp(0.35f, 1f, t);
        _glow.Color = color;
    }
}
```

### `PickyGlow` Properties

| Member | Range / Default | Description |
| :--- | :--- | :--- |
| `bool enabled { get; set; }` | `true` | Inherited `Behaviour` property. Enables or disables the glow effect. |
| `float Scatter { get; set; }` | `0.0–1.0` (`0.9`) | Contribution of lower-resolution glow levels during upsampling. |
| `Color Color { get; set; }` | HDR (`(0, 1, 0.5, 1)`) | Glow color tint (HDR RGB) and overall intensity (alpha). |
| `LayerMask LayerMask { get; set; }` | `~0` | Unity layers contributing to the glow mask. |
| `RenderingLayerMask RenderingLayerMask { get; set; }` | `Default` | URP rendering layers contributing to the glow mask. |
| `RenderPassEvent RenderPassEvent { get; set; }` | `AfterRenderingTransparents` | Pipeline injection point for the glow pass. |
| `int DownSamplePower { get; set; }` | `1–5` (`3`) | Number of downsampling levels in the glow pyramid. |
| `GlowBlurMode BlurMode { get; set; }` | `Gaussian` | Blur algorithm (`Gaussian` or Dual Kawase). |
| `GlowUpsamplingMode UpsamplingMode { get; set; }` | `Bilinear` / `Bicubic` | Reconstruction filter used in **Gaussian** mode. |
| `float UpsampleOffset { get; set; }` | `0.5–2.0` (`1.0`) | Sampling radius multiplier for the **Dual Kawase** upsampling kernel. |
| `Material MaskMaterial { get; set; }` | `null` | Optional custom mask material overriding the built-in mask pass. |
| `CompareFunction CompareFunction { get; set; }` | `Disabled` | Stencil comparison function (`Disabled` turns off stencil filtering). |
| `int StencilID { get; set; }` | `0–255` (`0`) | Reference value used for stencil comparison. |
| `StencilOp StencilOperation { get; set; }` | `Keep` | Stencil operation performed when the stencil test passes. |
| `int StencilReadMask { get; set; }` | `0–255` (`255`) | Bit mask applied when reading stencil values. |
| `int StencilWriteMask { get; set; }` | `0–255` (`255`) | Bit mask specifying which stencil bits can be modified. |

## Demo Scenes

The package includes **3 ready-to-use demo scenes**:

1. **Styles:** Showcases full-silhouette **Overlay**, soft outer **Masked**, and crisp **Outline** setups side by side.
2. **Transitions:** Shows how to animate glow color, scatter, and intensity dynamically at runtime via C#.
3. **Stencil Overlap:** Demonstrates clean depth and stencil behavior when multiple differently colored glowing objects overlap.

## Support

For questions, bug reports, or feature requests, contact [muviton.not.bad@gmail.com](mailto:muviton.not.bad@gmail.com).

## Credits & License

Developed by [Muviton](https://github.com/MUVITON).

Released under the Unity Asset Store EULA.