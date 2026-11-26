# Nuclear translocation image analysis

Part of a bioscience PhD computing portfolio (biochemistry, molecular biology, cell biology).

Quantifying PI3K inhibitor induced nuclear translocation of FKHR (FoxO1) from a 96 well microscopy screen, using a classical segmentation pipeline in Python.

**[View the full notebook](https://github.com/FMontgomerie/Nuclear_translocation_image_analysis/blob/main/nuclear_translocation_analysis.ipynb)**

![Dose response curves](results/figures/dose_response_fitted.png)

## Question

FKHR is kept in the cytoplasm by PI3K/AKT signalling. When PI3K is inhibited, FKHR accumulates in the nucleus. This project measures that shift in single cells and turns it into dose response curves and assay quality metrics for two PI3K inhibitors, Wortmannin and LY294002.

## Data

[BBBC013](https://bbbc.broadinstitute.org/BBBC013) from the Broad Bioimage Benchmark Collection (Ljosa et al., 2012): U2OS cells expressing FKHR-EGFP, imaged in two channels (GFP reporter and DRAQ DNA stain) across a 96 well plate with 4 replicates of a 9 point, 2 fold dilution series per drug. The notebook downloads the images and platemap automatically.

## Approach

1. Build a sample table linking every image to its well, drug, replicate and dose, checked against the published plate layout.
2. Segment nuclei from the DNA channel with Otsu thresholding, then separate touching nuclei with a distance transform and watershed.
3. Define a cytoplasmic ring around each nucleus and measure the nuclear to cytoplasmic GFP ratio per cell.
4. Validate on control wells before running all 96 wells.
5. Fit four parameter logistic (Hill) curves to estimate EC50 values.
6. Assess assay quality with the Z′ factor and V factor, and compare with published values.

Classical methods were chosen deliberately, so that every step of the pipeline is transparent rather than relying on a pretrained model.

## Results

| | Wortmannin | LY294002 |
| --- | --- | --- |
| EC50 | 10.9 nM | 4.7 µM |
| Z′ factor | 0.85 | 0.73* |
| V factor | 0.87 | 0.86 |
| Published V factor (BBBC013) | 0.86 | 0.84 to 0.88 |

\*LY294002 has no separate positive control on this plate, so its highest dose was used instead.

Wortmannin is roughly 400 fold more potent than LY294002 in this assay, consistent with their known pharmacology. Both Z′ values are well above the 0.5 threshold for an excellent screening assay, and the V factors closely match published values for this dataset.

Two checks shaped the analysis: the LY294002 rows turned out not to follow the same plate layout as the Wortmannin rows, and the platemap gives doses without units, so the LY294002 series was interpreted as micromolar based on its published potency. Both are explained in the notebook.

## Running it

```
pip install -r requirements.txt
jupyter notebook nuclear_translocation_analysis.ipynb
```

## Files

- `nuclear_translocation_analysis.ipynb`: the full analysis, with discussion and limitations
- `results/well_summary.csv`: per well cell counts and translocation ratios
- `results/figures/`: example images and fitted dose response curves

## Related projects

This is one part of a broader bioscience PhD computing portfolio. The other projects are in their own repositories:

- [RNA-seq differential expression analysis — hypoxia and mTOR inhibition](https://github.com/FMontgomerie/rnaseq_hypoxia_mtor_portfolio)

Freya Montgomerie
