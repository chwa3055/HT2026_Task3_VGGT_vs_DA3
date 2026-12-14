# VGGT vs Depth Anything 3: 3D from phone photos

We compare two feed-forward dense geometry models, **VGGT** and **Depth Anything 3 (DA3)**, on our own phone photos. Both models take a handful of uncalibrated images and predict depth, camera poses and a 3D point cloud in one forward pass. Everything runs on a free Kaggle T4 GPU (16 GB).

## Models

| | VGGT | Depth Anything 3 |
| --- | --- | --- |
| From | Oxford VGG + Meta AI | ByteDance Seed |
| Paper | CVPR 2025 (Best Paper) | ICLR 2026 |
| Checkpoint used | `facebook/VGGT-1B` | `depth-anything/DA3-LARGE-1.1` (0.35B) |
| Input size in our runs | 518 px | 504 × 378 |
| Max views on a T4 (our sweep) | 32 (about 37 s, 10.6 GiB) | 8 (16 views ran out of memory) |

DA3-NESTED-GIANT-LARGE-1.1 (1.4B) ran out of memory on the T4 even with 8 views, so we used DA3-Large.

## Data

- **Main scene**: 53 photos of a lounge table with a laptop and course books.
- **Hard case**: 26 photos of a small coffee table with a potted plant, a metal thermos and a striped rug.

Both models get the same 8 images for the main comparison.

## What we observed

These are observations on our two scenes, not general conclusions.

- **Depth**: DA3 gives sharper object edges. VGGT's confidence is high on textured areas.
- **Point clouds**: DA3 gives cleaner, denser near surfaces (tabletop, laptop). VGGT keeps more of the whole room (chairs, table legs, floor) but has more floating points. DA3's floor bends away from the table.
- **Plant (hard case)**: DA3's leaves are dense but appear in several offset layers. VGGT's leaves are sparser but cleaner. Our hypothesis is that DA3's per-view depths do not line up exactly across views. We have not tested this.
- **Compute**: VGGT scales to 32 views on 16 GB. DA3-Large stops at 8.

## Files

| File | What it is |
| --- | --- |
| `notebooks/geometry_compare_kaggle.ipynb` | Full comparison: depth maps, point clouds, rotating 3D views, camera pose agreement, runtime/memory sweep |
| `notebooks/demo_app_kaggle.ipynb` | Live demo app: upload photos or a short video, optionally type an object name (SAM 3), get both 3D reconstructions side by side |
| `results/` | Figures, turntable GIFs/MP4s and interactive HTML views |

## How to run (Kaggle)

1. Import a notebook into Kaggle (File → Import Notebook).
2. Settings: Accelerator **GPU T4**, Internet **on**.
3. For the demo app's SAM 3 text prompt: add a Hugging Face token as the Kaggle secret `HF_TOKEN` (SAM 3 is gated on Hugging Face).
4. Run All. The demo notebook prints a public `gradio.live` link at the end.

For the comparison notebook, set `IMAGE_DIR` in the first cell to a folder of your own photos.

## References

1. J. Wang, M. Chen, N. Karaev, A. Vedaldi, C. Rupprecht, D. Novotny. *VGGT: Visual Geometry Grounded Transformer.* CVPR 2025. [arXiv:2503.11651](https://arxiv.org/abs/2503.11651) · [code](https://github.com/facebookresearch/vggt)
2. H. Lin, S. Chen, J. Liew, D. Y. Chen, et al. *Depth Anything 3: Recovering the Visual Space from Any Views.* ICLR 2026. [arXiv:2511.10647](https://arxiv.org/abs/2511.10647) · [code](https://github.com/ByteDance-Seed/Depth-Anything-3)
3. SAM 3 (Segment Anything with Concepts), used through Hugging Face `transformers` (`facebook/sam3`).
