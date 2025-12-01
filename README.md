# **3D Reconstruction - Structure from Motion**

Reconstruct 3D scenes from unordered images using incremental SfM with Bundle Adjustment and dense stereo.

---

## **Quick Start**

```bash
pip install opencv-python numpy scipy pillow pillow-heif matplotlib tqdm
```

```python
from image_sequencer import ImageSequencer
from incremental_sfm import IncrementalSfM
import numpy as np

# Camera intrinsics
K = np.array([[fx, 0, cx], [0, fy, cy], [0, 0, 1]], dtype=np.float32)

# Sequence images
sequencer = ImageSequencer(K)
ordered_paths, _ = sequencer.sequence_images(image_paths, cache_file='cache.pkl')

# Reconstruct
sfm = IncrementalSfM(K, ordered_paths, feature_cache=sequencer.feature_cache)
sfm.reconstruct()
```

**Output:** `sfm_output/final_reconstruction.ply` (open in MeshLab)

---

## **Features**

- **Auto image ordering** - Handles unordered datasets
- **Feature caching** - Saves SIFT features to disk
- **Bundle Adjustment** - Toggle with `use_bundle_adjustment=True/False`
- **Dense stereo** - Toggle with `use_dense_stereo=True/False`
- **Multi-threaded** - Fast parallel processing
- **Crash recovery** - Incremental saves

---

## **Pipeline**

1. **SIFT feature extraction** (cached)
2. **Image sequencing** (finds best order)
3. **Bootstrap** (Essential Matrix on first pair)
4. **Incremental PnP** (add cameras one-by-one)
5. **Triangulation** (grow 3D map)
6. **Bundle Adjustment** (reduce drift)
7. **Dense stereo** (optional)

---

## **Key Parameters**

```python
IncrementalSfM(
    K,                          # Camera intrinsics
    ordered_image_paths,
    use_bundle_adjustment=True, # Toggle BA
    use_dense_stereo=False,    # Toggle dense reconstruction
    ba_interval=10,            # Run BA every N images
    visualization_interval=10   # Save plots every N images
)
```

---

## **Outputs**

- `final_reconstruction.ply` - 3D point cloud
- `camera_poses.json` - Camera R, t
- `statistics.json` - Reprojection errors
- `visualizations/` - 3D plots

---

## **Components**

| File | Purpose |
|------|---------|
| `image_sequencer.py` | Smart image ordering |
| `incremental_sfm.py` | Main SfM pipeline |
| `pnp_solver.py` | PnP + Bundle Adjustment |
| `dense_stereo.py` | SGBM dense matching |
| `essential_matrix.py` | Essential matrix estimation |
| `pose_detection.py` | Pose recovery |
| `triangulation.py` | 3D triangulation |

---

## **Tips**

- **Good overlap** (60-80% between images)
- **Textured scenes** (plain walls are hard)
- **Test with 10-20 images** before full dataset
- **Use BA** for accuracy, disable for speed

---

## **Troubleshooting**

| Issue | Solution |
|-------|----------|
| Bootstrap fails | Check first 2 images have overlap |
| High reprojection error | Enable Bundle Adjustment |
| Memory issues | Disable dense stereo |

---

**License:** MIT  
**Built for:** CV coursework 🚀
