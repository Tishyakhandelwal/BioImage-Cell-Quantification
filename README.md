# BioImage-Cell-Quantification

Automated fluorescence microscopy cell segmentation and quantification pipeline using Python (`scikit-image`).

### Workflow Overview
* **Otsu Thresholding (`threshold_otsu`):** Automatically separates bright fluorescent cells from dark background noise.
* **Morphological Filtering (`remove_small_objects`):** Removes background artifacts and fills cellular holes prior to quantification.
* **Connected-Component Labeling (`measure.label`):** Identifies, outlines, and counts individual dividing cells (`human_mitosis` dataset) with side-by-side visual output (`Automated_Cell_Counting_BioImage.ipynb`).
* 
