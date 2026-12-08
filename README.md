# 2D–3D Echocardiogram Analysis of the Left Ventricle

**Hanna Armstrong and Christian Waronsky**, Medical Imaging Final Project

A computational pipeline that supports echocardiogram annotation and expands analysis capacity by generating a 3D file of the left ventricle (LV) from a standard 2D echocardiogram video.

## Approaches

**2D approach.** One horizontal line through every frame is stacked over time into a pixel-by-frame image. Starting from user-supplied wall positions at frame 0, the top and bottom LV walls are traced frame to frame within a ±15 px search window. The wall-to-wall distance is converted to cm, and peaks and valleys give peak diastolic and systolic diameters. A stress test repeats the measurement with Gaussian noise added at three levels.

**3D approach.** Every frame is preprocessed (speckle reduction, CLAHE, histogram harmonization, light temporal smoothing) and stacked so the z-axis is time. MedSAM's mask decoder is fine-tuned on expert-annotated echo frames (transfer learning), then used to outline the LV on every frame. The LV-only stack is exported to VTK, inverted and cleaned, cropped with a mesh drawn in 3D Slicer, and viewed in ParaView.

## Results (sample video, 216 frames at 30 fps)

| 2D approach | Avg diastole (cm) | Avg systole (cm) | FS (%) |
|---|---|---|---|
| Original (clean) | 5.10 | 3.60 | 29.27 |
| Moderate noise (SD = 15) | 5.16 | 3.49 | 32.26 |
| High noise (SD = 35) | 5.31 | 3.61 | 31.96 |
| Extreme noise (SD = 60) | 5.22 | 3.31 | 36.54 |

| MedSAM LV segmentation (held-out test patient) | Dice | Precision | Recall |
|---|---|---|---|
| Base MedSAM | 0.898 | 0.976 | 0.832 |
| Fine-tuned MedSAM | 0.945 | 0.941 | 0.949 |

## Repository contents

```
echo_lv_2d_3d_pipeline.ipynb   full pipeline (Part A: 2D, Part B: 3D)
requirements.txt               packages for running locally
```

## Data and weights (not included)

Place these in the project folder (on Colab: `MyDrive/2340-FinalProject/2340_FinalProject_MedSAM/`):

- `sample_ECG.mov`: the echocardiogram video (https://drive.google.com/file/d/1uoo88V4zIAhvpddjuUbfxjWHDVtNSSy_/view?usp=sharing) 
- `medsam_vit_b.pth`: MedSAM checkpoint, from the [MedSAM repository](https://github.com/bowang-lab/MedSAM)
- `echo_lv_dataset/`: expert-annotated frames (`images/` and `masks/`, same filenames); (https://drive.google.com/drive/folders/15-akPB7nbBsHD1KALu6A6w0D0zIaUNnX?usp=sharing) 

## How to run

1. Open the notebook in Google Colab and select a GPU runtime.
2. Run Part A and Part B top to bottom. Part A asks for the starting wall heights (press Enter for the defaults used in the presentation).
3. Load `outputs/lv_isolated_MedSAM_cleaned.vtk` in 3D Slicer, draw the crop region, and save it as `outputs/cropmesh.vtk`. To skip the 3D slicer step (recommended for grading purposes), simply download cropmesh.vtk (https://drive.google.com/file/d/1uSAmOu5wd-QQT4WmvGrkXphlhD4rmhIy/view?usp=sharing) 
4. Run the last cell, then open `outputs/masked_LV.vtk` in ParaView.

## Next steps

Apply the methods to the right ventricle and atria, stress-test the 2D approach with other noise types, and validate the 3D volumes against ground-truth measurements.
