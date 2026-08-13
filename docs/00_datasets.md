# Datasets

Two public datasets are used. Neither is redistributed in this repository.

---

## 1. Figshare brain tumor dataset (primary)

The dataset published alongside Cheng et al. (2015), used for all primary
experiments in both parts of the thesis.

| Property | Value |
|---|---|
| Slices | 3064 |
| Patients | 233 |
| Classes | meningioma (708), glioma (1426), pituitary (930) |
| Modality | T1-weighted, contrast-enhanced |
| Annotations | expert tumor masks, tumor border coordinates |
| Patient identifiers | present (`PID` field) |
| Format | MATLAB v7.3 (HDF5) `.mat`, one file per slice |
| Licence | CC BY 4.0 |

**Source:** https://doi.org/10.6084/m9.figshare.1512427
**Reference publication:** J. Cheng et al., "Enhanced performance of brain tumor
classification via tumor region augmentation and partition," *PLoS ONE* 10(10),
e0140381, 2015.
**Mirror used for compute:** `ashkhagan/figshare-brain-tumor-dataset` on Kaggle.

### Why this dataset

Three properties made it the only viable choice for this work.

It carries **expert tumor masks**. Part I computes a fractal dimension over the
tumor region and separately over the brain with the tumor removed. Without a mask
the two regions cannot be separated, and the descriptor cannot be defined.

It carries **patient identifiers**. Adjacent slices from one patient are visually
near-identical, so a random slice-level split places correlated images in both
training and test sets. Yagis et al. (2021) measured this effect on brain MRI and
found that slice-level splitting inflated accuracy by 30 to 55 points relative to
subject-level splitting, and that randomly labelled scans reached about 96%
accuracy under a slice-level split against 50% under a subject-level split. The
`PID` field is what makes patient-grouped evaluation possible here.

It is the **standard benchmark** for three-class tumor-type classification, so
the classification result is directly comparable to published figures.

### File structure

Each `.mat` file contains one struct, `cjdata`, with fields:

| Field | Contents |
|---|---|
| `label` | 1 = meningioma, 2 = glioma, 3 = pituitary |
| `image` | grayscale slice |
| `tumorMask` | binary mask of the tumor region |
| `tumorBorder` | border coordinates |
| `PID` | patient identifier, stored as character codes |

Two practical notes that cost time to discover and are recorded here so they do
not have to be rediscovered:

- The files are MATLAB v7.3, which is HDF5. They must be read with `h5py`, not
  `scipy.io.loadmat`. Arrays come out **transposed** relative to the MATLAB
  orientation and must be transposed back.
- `PID` is stored as an array of character codes, not a string. It is recovered
  with `"".join(chr(int(c)) for c in raw if int(c) > 0)`.

Both behaviours are implemented in `code/shared/data_loading.py`.

---

## 2. BRISC 2025 (external validation)

Used only to test whether the federated finding holds outside the primary
dataset.

| Property | Value |
|---|---|
| Slices used | 3000 (1000 per class, drawn from the segmentation subset) |
| Classes | glioma, meningioma, pituitary (the `no_tumor` class is excluded) |
| Annotations | expert segmentation masks |
| Patient identifiers | **not distributed** |
| Format | `.jpg` images with matching `.png` masks |

**Source:** `briscdataset/brisc2025` on Kaggle.
**Reference publication:** A. Fateh et al., *Scientific Data* 12, 845, 2025.

### Structure

```
segmentation_task/{train,test}/images/*.jpg
segmentation_task/{train,test}/masks/*.png     (same basename as the image)
classification_task/{train,test}/{glioma,meningioma,pituitary,no_tumor}/*.jpg
```

Filenames follow `brisc2025_<split>_<index>_<code>_<plane>_<sequence>.<ext>`,
where the tumor code is `gl`, `me`, `pi` or `no`. In the segmentation subset the
class is therefore encoded in the **filename**, not in the parent directory, and
the loader extracts it from there.

### Two limitations that must be stated when this dataset is cited

**No patient identifiers.** Clients cannot be formed by patient, so on this
dataset they are formed by drawing slices. Slices from one patient may fall on
both sides of the train/test split. The BRISC numbers are therefore valid for
comparing methods against each other, since every method faces the same
partition, but they are not comparable in absolute terms to the patient-level
Figshare numbers.

**Partial overlap of sources with Figshare.** BRISC is assembled from an
aggregate that includes the Cheng collection. The masks are independently
annotated and the class balance differs, so the replication is a robustness
check rather than validation on an unseen population. This is stated in the
manuscript and should be stated in the thesis.

---

## Preprocessing applied to both datasets

Identical for all experiments unless a script states otherwise.

1. Grayscale, resized to 128 × 128 (bilinear for images, nearest for masks so
   that mask values stay binary).
2. Intensity scaled to [0, 1] by min-max over the individual slice.
3. Masks thresholded at 127 after resizing.
4. For Part I only: the brain region is estimated by thresholding, hole filling
   and keeping the largest connected component; the tumor region is intersected
   with it, and the complement within the brain gives the tumor-free region.

Implemented in `code/shared/data_loading.py` and `code/shared/descriptors.py`.

---

## Access

Both datasets require a free Kaggle account. In a Kaggle notebook, attach them
through **Add Input**, selecting the entry marked *Dataset* rather than one
marked *Notebook* or *Code*. The loaders in this repository search
`/kaggle/input` recursively with `os.walk`, so they locate the files regardless
of the directory depth at which Kaggle mounts them.
