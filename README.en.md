# 2016 HO₃ · A 3D model from Tianwen-2 imagery

[中文](README.md) · [Model releases](https://github.com/liuniutao/2016HO3/releases) · [Image source](https://nssc.cas.cn/xwdt2015/xwsd2015/202612/t20261205_8321823.html)

**(469219) Kamoʻoalewa · Independent model v1.0.0** · 14 December 2026

![One full turn of the 2016 HO3 mesh, with grayscale imagery on the left and shaded relief on the right](2016HO3.gif)

*Both views show the same mesh at the same scale. The left adds grayscale imagery to simulated lighting. The right shows relief alone. The 9-second loop illustrates the shape and does not represent the asteroid’s spin.*

## Download the 3D model

Open [Releases](https://github.com/liuniutao/2016HO3/releases) and select `2016HO3-v1.0.0.zip` under **Assets**. Extract it and open `index.html` in a current Chrome or Edge browser. The interactive viewer lets you rotate the surface, adjust lighting and inspect observational support. The repository's **Code → Download ZIP** contains the preview only.

| Model file | Size | Use |
|---|---:|---|
| `2016HO3.glb` | 67.6 MiB | Blender and glTF tools. Includes normals and vertex colors. |
| `2016HO3.ply` | 70.0 MiB | Analysis. Includes per-vertex view counts and relative support. |
| `2016HO3.html` | 74.1 MiB | Self-contained offline viewer with illumination controls. Press 1 for grayscale, 2 for geometry, 3 for support and 0 to reset. |

## Geometry and support

| Metric | Value |
|---|---:|
| Vertices / triangles | 1,266,024 / 2,532,044 |
| Principal spans, long × intermediate × short | **29.90 × 19.70 × 13.30 m** |
| PLY bounding box, X × Y × Z | 29.87 × 19.77 × 13.73 m |
| Surface area / enclosed volume | 1,236.87 m² / 2,623.28 m³ |
| Equivalent sphere diameter / sphericity | 17.11 m / 0.7437 |
| Unique edge length, P10 / median / P90 | 2.58 / 3.38 / 4.43 cm |
| At least three supporting views | 96.81% of vertices / approximately 96.76% of area |
| Topology | One closed component, Euler characteristic 2, no boundary edges or detected self-intersecting faces |
| Image reprojection RMS / range fit RMS | 0.551 px / 0.330 m |
| Median bright-region intersection over union | 0.9364 |

The two sets of dimensions use different axes. The viewer footer gives the approximate PLY bounding box.

## Image source and citation

The model uses 76 distinct epochs from the [Tianwen-2 multispectral descent rehearsal video](https://videosz.cas.cn/masvod/public/2026/12/05/20261205_1a2468c24b7_r36_1200k.mp4), released by the [National Space Science Center, Chinese Academy of Sciences](https://nssc.cas.cn/xwdt2015/xwsd2015/202612/t20261205_8321823.html) on 5 December 2026. Credit the China National Space Administration (CNSA), Tianwen-2 mission, for the imagery. The input video has a frame size of 810 × 810 pixels.

When citing this independent model, include the repository, version v1.0.0 and the original image credit. The full download includes the model file hashes, coordinate conventions and attribution details.

> Xia, T., Liu, N., Xu, F., & Jin, Y.-Q. [*2016 HO₃ (469219 Kamoʻoalewa) — 3D Surface Model from Tianwen-2 Imagery*](https://github.com/liuniutao/2016HO3) (v1.0.0). EMWlab, Fudan University.


**Produced by** [EMWlab, Fudan University](https://emwlab.fudan.edu.cn/)  
**Model creators** Tong Xia, Niutao Liu, Feng Xu and Yaqiu Jin

## Team contributions

- Reconstructed the surface of asteroid (469219) Kamoʻoalewa from 76 observations in Tianwen-2’s descent rehearsal video and mapped grayscale imagery onto the mesh.
- Measured the principal dimensions, surface area and volume, and checked mesh topology, reprojection error and observational coverage.
- Built the interactive viewer, rendered the rotating preview and exported GLB and PLY models.
- The team worked with OpenAI Codex to develop this model. 


## Limitations

- Dimensions, area and volume are estimates. **3.38 cm is the median mesh edge length.** Effective resolving power and absolute 3D accuracy remain unverified.
- Image and range residuals measure internal consistency only. Use caution in regions of low observational support. Grayscale values have no albedo calibration.
- The coordinates are local and lack registration to an official body-fixed frame. This independent model carries no mission endorsement. No reuse license is specified.

<!-- dfb1e6eac32262b348096844050c2d0f -->
