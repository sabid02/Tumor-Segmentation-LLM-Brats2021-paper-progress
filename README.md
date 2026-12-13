# Beyond Dice Score: Brain Tumor Segmentation with LLM-Based Report-Level Evaluation

**Status:** Manuscript under review at *Knowledge-Based Systems*. The PDF here is the submitted version and may differ from the final published paper.

**Code:** Will be released after full publication.

## Summary

BHA-ResUNet3D segments brain tumors from multimodal MRI (BraTS 2021, mean Dice 0.920 / 0.882 / 0.841 for WT / TC / ET, 23.0M parameters). Predicted tumors are turned into 24 quantitative biomarkers, an LLM generates structured reports from them, and two LLM judges compare these with ground-truth reports. This evaluates segmentation by its downstream impact, not only by Dice.

## Contents

- `paper/`: manuscript PDF
- Code and weights: after publication

## Citation

Rahman, S., Tamanna, S. N., Rahman, A., and Hossain, M. S. (2026). *Beyond Dice Score: An AI Framework for Brain Tumor Segmentation with LLM-Based Report-Level Evaluation.* Under review, *Knowledge-Based Systems*.

## Contact

Sabid Rahman: sabidr02@gmail.com
