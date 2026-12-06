# 🧠 Medical Imaging MRI — NIfTI Processing & Tissue Segmentation

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Codieye/medical-imaging-mri/blob/main/imageriemedtp1_CheikhouDieye_NoellyNtempe.ipynb)

> MRI data analysis pipeline: exploratory statistics on a multi-site cohort, NIfTI image loading, skull stripping, and tissue segmentation (CSF / White Matter / Grey Matter).

---

## 📋 Project Overview

Practical work on structural MRI processing using Python. The pipeline covers:

1. **Cohort statistics** — demographics (age, sex, hospital distribution)
2. **NIfTI loading** — `nibabel` for 3D volumetric data (`t1w.nii.gz`, `segmentation.nii.gz`)
3. **Skull stripping** — brain extraction using segmentation mask
4. **Tissue segmentation** — CSF (label 1), White Matter (label 2), Grey Matter (label 3)
5. **Visualization** — slice display, intensity histograms per tissue class

---

## 🔬 Pipeline

```python
import nibabel as nib
import numpy as np

# Load NIfTI volumes
image = nib.load('t1w.nii.gz').get_fdata()
segmentation = nib.load('segmentation.nii.gz').get_fdata()

# Skull stripping
skullstripped = np.where(segmentation == 0, 0, image)

# Tissue masks (label convention: 1=CSF, 2=WM, 3=GM)
csf = segmentation == 1
white_matter = segmentation == 2
grey_matter = segmentation == 3
```

---

## 📊 Outputs

- Patients per hospital (countplot)
- Age distribution per hospital (boxplot)
- Original / Segmentation / Skull-stripped slices (side-by-side)
- Intensity histograms: global + overlaid per tissue class

---

## 📦 Dependencies

```
nibabel
numpy
pandas
matplotlib
seaborn
```

---

## 🏫 Context

Practical work for the **Ingénierie Médicale et Santé** program at **JUNIA** (Hauts-de-France).  
Developed by **Cheikhou Ousmane Dieye** & **Noelly Ntempe** — [LinkedIn](https://www.linkedin.com/in/codieye) · [GitHub](https://github.com/Codieye)
