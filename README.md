# Analyzing fMRI scans of PTSD patients

**Author:** Alexandros Despotidou

**Date of Completion:** 19th of December

**Course:** Programming For Psychologists

**Neurosynth concept:** PTSD (https://neurosynth.org/analyses/terms/ptsd/)

# Project description

This project explores brain regions that are activated in individuals suffering from PTSD, using functional and anatomical data that was taken from a meta-analysis in Neurosynth. Using Python and the nilearn package, the functional data was overlayed on the anatomical data, creating an fMRI visualization. Additionally, a histogram was created to examine the distribution of positive functional MRI z-scores, also known as voxels.

# Table of contents

- **README.md:** Project description, table of contents and list of python packages
- **analysis.ipynb:** The notebook where the analysis was conducted
- **functional.nii.gz:** The functional data that was used in the analysis
- **structural.nii.gz:** The anatomical data that was used in the analysis
- **MRI_PTSD.png:** The fMRI visualization saved as an image
- **histogram.png:** The histogram of the distribution of voxels saved as an image
- **Pull_request.png:** A screenshot of the feedback I gave to another student, through a pull request

# Python packages

- glob
- os
- nibabel
- matplotlib
- nilearn
