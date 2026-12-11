---
title: "Explore correlations"
layout: single
sidebar:
  nav: "synthetic"
permalink: /synthetic/correlations/
author_profile: false
excerpt: "Correlate the indicators with each other, and with the spectra: raw bands, first and second derivative, principal components and wavelet coefficients."
date: 2026-12-02
last_modified_at: 2026-12-02
---

**Notebook**: `xspatula_lucas/synthetic_dataset/project_synthetic/1_compile_dataset.ipynb`, block 2 (the same notebook as [Compile and inspect][compile])
**Process files**: `project_synthetic/process/correlation/`

Before modelling, look at how the indicators relate to each other and to the spectra. This block uses two processes, both under the root process `plot`:

- `plot_correlation_matrix`: every feature against every other feature.
- `plot_correlation_spectrum`: every indicator against every spectral column, drawn as a curve along the spectrum.

Remember that the data are synthetic. The figures demonstrate the method; they say nothing about real soils.

## Shared parameters

Both processes read a compiled parquet file and share these parameters:

| Parameter | Value in the notebook | Meaning |
|---|---|---|
| `project_root_fp` | `./[...]/synthetic_calibration_10nm` | the compiled calibration set |
| `dataframe` | `raw` or `previous` | `raw` = the compiled set; `previous` = the latest dataframe saved by an earlier process; or a parquet file name |
| `test_size` | 0.2 | the 20 % holdout is **left out**. It is the same sample-id split as band selection and modelling use, so the test indicator values never enter a correlation used to choose features. 0 = use all samples. Hence n = 1600 of 2000. A preprocessing step that is fitted on the data (PCA in 2.2.4) still uses all spectra; see there |
| `targetfeaturesymbols` | `default` | labels and colours of the indicators |
| `transformation` | `default` | indicator transformation, applied to **Pearson only**. `default` log-transforms c-org, n-tot and ec, as on the [compile][compile] page; `none` skips it |
| `spearman`, `pearson` | true, true | run one or both methods (process defaults: Spearman true, Pearson false) |
| `colormap` | `default` | matrix: red (−1) – yellow (0) – blue (+1); spectrum: the indicator symbol colours. Any matplotlib colormap name also works |
| `show`, `save` | true, false | `save` writes the png and the correlation table(s) as csv to `<project_root_fp>/plot/` |

Correlation is **pairwise**: each pair uses the samples where both have a value. Clay (and silt, sand) has n = 1239 because texture is missing for part of the samples; the other indicators have n = 1600. The figures print the n.

There is no `standardisation` parameter as it changes neither Pearson nor Spearman. Spearman is rank based, so a monotone transformation such as the log does not change it either. Only Pearson changes with the transformation.

## 2.1 Indicator correlations

Some indicators are directly or inversely correlated by nature. Organic carbon and nitrogen come from the same organic sources and usually go together; a sample dominated by sand cannot also be dominated by clay.

### 2.1.1 Spearman and Pearson indicator correlations

The **Spearman** rank correlation coefficient (_ρ_ or _r<sub>s</sub>_) measures the strength and direction of a monotonic relationship between two ranked variables, from −1 to +1. It is non-parametric, and the result is the same whatever transformation or standardisation the indicators have.

The **Pearson** correlation coefficient (_r_) measures the strength and direction of a linear relationship between two continuous variables, from −1 to +1. The indicator transformation changes it.

One process can correlate any number of features and return both Spearman and Pearson.

**Process file**: `process/correlation/correlate_synthetic_indicators.json`

```json
{
  "process": [
    {
      "process": "plot_correlation_matrix",
      "parameters": {
        "project_root_fp": "./project_synthetic/data/compiled/synthetic_calibration_10nm",
        "dataframe": "raw",
        "test_size": 0.2,
        "feature_array": ["c-org", "n-tot", "ec", "ph-water", "clay", "silt", "sand"],
        "targetfeaturesymbols": "default",
        "transformation": "default",
        "colormap": "default",
        "spearman": true,
        "pearson": true,
        "show": true,
        "save": false
      }
    }
  ]
}
```

| Parameter | Value | Meaning |
|---|---|---|
| `feature_array` | 7 indicators | features to correlate: indicators, numeric covariates, bands or components. Glob patterns such as `wl_nm_1*` or `pc*` are allowed. Empty = all numeric non-spectral columns. Nominal (class) covariates are skipped |

With both methods on, you get one matrix: **Spearman below, Pearson above the diagonal**. The coefficients are written in the cells for up to 20 features. The cell also prints both tables.

[![Spearman (lower) and Pearson (upper) correlation of the 7 indicators]({{ "/assets/media/synthetic/2.1.1%20Spearman%20and%20Pearson%20indicator%20correlations.png" | relative_url }})]({{ "/assets/media/synthetic/2.1.1%20Spearman%20and%20Pearson%20indicator%20correlations.png" | relative_url }})

- **c-org – n-tot**: 0.91 (Spearman) / 0.92 (Pearson). Same organic source, as expected.
- **Texture**: sand – silt −0.89, sand – clay −0.78 / −0.77. Clay + silt + sand = 100 %, so the fractions are *forced* to correlate negatively. This is the closure of compositional data, a property of the numbers and not a soil process. A model of one fraction will partly carry the others.
- **pH**: pH – clay +0.58 / +0.54, pH – c-org −0.49 / −0.50.
- **ec** correlates moderately with n-tot (0.53 / 0.57).

The axis labels show `log(…)` for c-org, n-tot and ec. That applies to the Pearson (upper) triangle only; the Spearman values are the same with or without the log.

Use: strongly correlated indicators can be predicted from each other, or share the same spectral features. Check this before you trust a model of one of them: a good c-org model and a good n-tot model may be the same model twice.

## 2.2 Correlation between spectra and indicators

Indicators correlate with the spectra because different constituents absorb in different bands. The raw bands are the first place to look, but the first or second derivative, or a decomposition such as PCA or wavelets, often reveal more. Raw absorbance is dominated by overall brightness and baseline shifts; the first derivative removes the offset and the second derivative also removes the slope, leaving the absorption features.

`plot_correlation_spectrum` draws one line per indicator and one panel per method. The strongest |r| per indicator is marked with its band and printed as a table. Parameters beyond the shared ones:

| Parameter | Value in the notebook | Meaning |
|---|---|---|
| `indicator_array` | c-org, n-tot, ec, ph-water, clay | indicators to correlate with every spectral column. Empty = all numeric non-spectral columns |
| `band_min`, `band_max` | not set | limit the wavelength (or component) range; 0 = no limit |

The spectral columns can be bands (`wl_nm_*`), derivatives (`d<nm>`, plotted at the midpoint wavelength), principal components (`pc<n>`), Ward clusters (`wc<n>`) or wavelet coefficients (`wt<n>`). The figure title names the preprocessing chain of the input (`chain: d1`, `d2`, `pca10`, `wt3`), or the signal type for raw bands.

### 2.2.1 Raw spectral bands versus indicators

Cell 2.2.1 correlates the raw absorbance bands with five indicators: c-org, n-tot, ec, ph-water and clay.

**Process file**: `process/correlation/correlate_synthetic_band_spectrum.json`

```json
{
  "process": [
    {
      "process": "plot_correlation_spectrum",
      "parameters": {
        "project_root_fp": "./project_synthetic/data/compiled/synthetic_calibration_10nm",
        "dataframe": "raw",
        "test_size": 0.2,
        "indicator_array": ["c-org", "n-tot", "ec", "ph-water", "clay"],
        "targetfeaturesymbols": "default",
        "transformation": "default",
        "colormap": "default",
        "spearman": true,
        "pearson": true,
        "show": true,
        "save": false
      }
    }
  ]
}
```

[![Correlation of raw absorbance bands with five indicators]({{ "/assets/media/synthetic/2.2.1%20Raw%20spectral%20bands%20versus%20indicators.png" | relative_url }})]({{ "/assets/media/synthetic/2.2.1%20Raw%20spectral%20bands%20versus%20indicators.png" | relative_url }})

- The curves are **flat**: each indicator has roughly the same r across the whole spectrum. c-org and n-tot sit at about 0.45 everywhere, peaking at 0.56 / 0.62 around 600–610 nm; pH is about −0.3 (strongest −0.37 at 1720–1730 nm); clay about −0.25; ec about 0.2.
- A flat curve is the signature of **brightness (albedo)**, not of a specific absorption: darker samples have more organic matter.
- The dips at about 1410, 1910 and 2210 nm are the water/OH and clay-mineral absorption regions.

Raw bands tell you *that* there is information, not *where* it is. Go to the derivatives.

### 2.2.2 Spectra first derivative versus indicators

Cell 2.2.2 extracts the first derivative of the raw spectra and correlates it with the same five indicators.

**Process file**: `process/correlation/correlate_synthetic_first-derivative_spectrum.json`

This file runs **two processes** in sequence:

```json
{
  "process": [
    {
      "process": "spectra_derivative",
      "parameters": {
        "project_root_fp": "./project_synthetic/data/compiled/synthetic_calibration_10nm",
        "dataframe": "raw",
        "derivative": 1
      }
    },
    {
      "process": "plot_correlation_spectrum",
      "parameters": {
        "project_root_fp": "./project_synthetic/data/compiled/synthetic_calibration_10nm",
        "dataframe": "previous",
        "test_size": 0.2,
        "indicator_array": ["c-org", "n-tot", "ec", "ph-water", "clay"],
        "targetfeaturesymbols": "default",
        "transformation": "default",
        "colormap": "default",
        "spearman": true,
        "pearson": true,
        "show": true,
        "save": false
      }
    }
  ]
}
```

1. `spectra_derivative` (`derivative: 1`) reads the raw compiled set and saves the derivative as a new dataframe, `synthetic_calibration_10nm.d1.parquet`.
2. `plot_correlation_spectrum` with `dataframe: "previous"` picks up the dataframe the previous process saved, here the `.d1` file. The cell output confirms it: `Previous: spectra_derivative — synthetic_calibration_10nm.d1.parquet`.

This `previous` chaining is how all preprocessing steps pass data on; see [How output is saved and chained][lucas_chain].

The derivative process first plots the input spectra and their first derivative:

[![Input spectra and their first derivative]({{ "/assets/media/synthetic/2.2.2%20Spectra%20first%20derivative%20versus%20indicators%20d1.png" | relative_url }})]({{ "/assets/media/synthetic/2.2.2%20Spectra%20first%20derivative%20versus%20indicators%20d1.png" | relative_url }})

Then the correlation spectrum:

[![Correlation of the first derivative with five indicators]({{ "/assets/media/synthetic/2.2.2%20Spectra%20first%20derivative%20versus%20indicators%20correlation.png" | relative_url }})]({{ "/assets/media/synthetic/2.2.2%20Spectra%20first%20derivative%20versus%20indicators%20correlation.png" | relative_url }})

- The correlations are **much stronger and band-specific**: c-org 0.73 / 0.81 and n-tot 0.62 / 0.71 at d2255; pH 0.74 / 0.73 and clay 0.65 / 0.59 at d2325; ec only 0.30–0.34.
- In the visible (600–800 nm) c-org and n-tot reach about −0.6.
- Derivative columns are named by the midpoint wavelength: `d2255` lies between the 2250 and 2260 nm bands.

### 2.2.3 Spectra second derivative versus indicators

Cell 2.2.3 does the same with the second derivative.

**Process file**: `process/correlation/correlate_synthetic_second-derivative_spectrum.json`. Identical to 2.2.2 except `"derivative": 2`; the saved dataframe is `synthetic_calibration_10nm.d2.parquet`.

[![Input spectra and their second derivative]({{ "/assets/media/synthetic/2.2.3%20Spectra%20second%20derivative%20versus%20indicators%20d2.png" | relative_url }})]({{ "/assets/media/synthetic/2.2.3%20Spectra%20second%20derivative%20versus%20indicators%20d2.png" | relative_url }})

[![Correlation of the second derivative with five indicators]({{ "/assets/media/synthetic/2.2.3%20Spectra%20second%20derivative%20versus%20indicators%20correlation.png" | relative_url }})]({{ "/assets/media/synthetic/2.2.3%20Spectra%20second%20derivative%20versus%20indicators%20correlation.png" | relative_url }})

- Peaks: c-org −0.74 / −0.75 at 1720–1730 nm, n-tot −0.67 / −0.71 at 2050–2060 nm, pH 0.73 / 0.63 at 2270–2310 nm, clay 0.60 at 1450 nm (Spearman) but −0.54 at 1910 nm (Pearson), ec 0.37 / 0.44.

<div class="notice--warning" markdown="1">
**Do not trust single-band peaks of the second derivative.** The curves flip sign between neighbouring bands. The second derivative amplifies noise, and these 10 nm spectra were not smoothed first. The result is fragile: Spearman and Pearson pick different bands for n-tot, pH and clay. Smooth before you derive (see [Filter raw data][lucas_filter]) and trust regions, not single bands.
</div>

### 2.2.4 Spectra PCA versus indicators

Cell 2.2.4 applies Principal Component Analysis (PCA) to the raw spectra and correlates the components with the five indicators.

**Process file**: `process/correlation/correlate_synthetic_pca_spectrum.json`. Same structure as 2.2.2, but the first process is:

```json
{
  "process": "spectra_decomposition",
  "parameters": {
    "project_root_fp": "./project_synthetic/data/compiled/synthetic_calibration_10nm",
    "dataframe": "raw",
    "method": "pca",
    "n_components": 10
  }
}
```

It saves `synthetic_calibration_10nm.pca10.parquet`. The figure shows the input spectra and their 10 component scores; the title reports the share of the spectral variance the components capture: 99.97 %, nearly everything, because the synthetic spectra are mixes of a few source spectra.

The correlation is computed on the training samples only, but the PCA itself is fitted on all 2000 spectra, test samples included. That is harmless here: PCA is unsupervised and uses no indicator values. The final model refits the PCA on the training samples only (see [Model][model]).

[![Input spectra and their 10 principal component scores]({{ "/assets/media/synthetic/2.2.4%20Spectra%20PCA%20versus%20indicators%20pca.png" | relative_url }})]({{ "/assets/media/synthetic/2.2.4%20Spectra%20PCA%20versus%20indicators%20pca.png" | relative_url }})

[![Correlation of the principal components with five indicators]({{ "/assets/media/synthetic/2.2.4%20Spectra%20PCA%20versus%20indicators%20correlation.png" | relative_url }})]({{ "/assets/media/synthetic/2.2.4%20Spectra%20PCA%20versus%20indicators%20correlation.png" | relative_url }})

- The x-axis is the **component number**, not wavelength.
- Strongest: c-org and n-tot with pc1 (0.48 / 0.52), clay with pc3 (0.42 / 0.38), pH with pc5 (−0.46 / −0.44); ec is weak (pc10, −0.22).
- The correlations are **weaker than with the derivatives**. PCA is unsupervised: it orders components by spectral variance, not by relevance to any indicator, so the information an indicator needs can be spread over several components. Supervised methods (PLS, band selection; see [Preprocess][preprocess] and [Model][model]) use the indicator.

Why a spectrum plot and not a matrix for PCA? The matrix would spend most cells on component × component pairs, which are ~0 by construction because principal components are uncorrelated. If you want the indicators and components side by side anyway, `plot_correlation_matrix` with `"feature_array": ["c-org", "n-tot", "ec", "ph-water", "clay", "pc*"]` and `"dataframe": "previous"` does it.

### 2.2.5 Spectra wavelet versus indicators

Cell 2.2.5 compresses the raw spectra with a discrete wavelet transform and correlates the wavelet coefficients with the five indicators.

**Process file**: `process/correlation/correlate_synthetic_wavelet_spectrum.json`. Same structure as 2.2.2, but the first process is:

```json
{
  "process": "spectra_wavelet",
  "parameters": {
    "project_root_fp": "./project_synthetic/data/compiled/synthetic_calibration_10nm",
    "dataframe": "raw",
    "mode": "coefficients",
    "wavelet": "db4",
    "level": 3,
    "details": 0
  }
}
```

| Parameter | Value | Meaning |
|---|---|---|
| `mode` | `coefficients` | `denoise` (the default) keeps the bands and only removes noise (suffix `.wd<level>`, e.g. `.wd3`); `coefficients` replaces the bands with wavelet coefficients (suffix `.wt<level>`, plus `d<details>` when details are kept, e.g. `.wt3`, `.wt4d1`). A wavelet other than `db4` is appended, e.g. `.wt3-sym8`, so runs with different settings do not overwrite each other |
| `wavelet` | `db4` | a discrete PyWavelets wavelet; default `db4` (Daubechies 4), also e.g. `sym8`, `coif3`, `haar` |
| `level` | 3 | decomposition levels, default 3. Each level halves the number of approximation coefficients: 211 bands → 32 at level 3, 19 at level 4. Level 4 is the maximum for 211 bands with `db4`; higher values are capped |
| `details` | 0 | coefficients mode only: the number of detail levels kept next to the approximation, coarsest first. 0 (default) = approximation only |

It saves `synthetic_calibration_10nm.wt3.parquet`, with columns `wt1` … `wt32`. The first figure shows the input spectra and the 32 approximation coefficients (block `A3`):

[![Input spectra and their 32 wavelet approximation coefficients]({{ "/assets/media/synthetic/2.2.5%20Spectra%20wavelet%20versus%20indicators%20wavelet.png" | relative_url }})]({{ "/assets/media/synthetic/2.2.5%20Spectra%20wavelet%20versus%20indicators%20wavelet.png" | relative_url }})

[![Correlation of the wavelet coefficients with five indicators]({{ "/assets/media/synthetic/2.2.5%20Spectra%20wavelet%20versus%20indicators%20correlation.png" | relative_url }})]({{ "/assets/media/synthetic/2.2.5%20Spectra%20wavelet%20versus%20indicators%20correlation.png" | relative_url }})

- **Compression, not new information.** With `details: 0` only the approximation coefficients are kept. They are a smoothed, down-sampled copy of the spectrum: the wavelet figure looks like the input spectra squeezed to 32 points, and the correlation curves are a coarse copy of the raw-band curves in 2.2.1.
- The x-axis is the **coefficient index**, not nm. The coefficients run in wavelength order (`wt1` at the short-wave end), but each is a weighted average of about 8 neighbouring bands, and edge padding adds a few coefficients at both ends. Do not convert indices to wavelengths.
- Strongest |r|:

  | Indicator | Spearman | Pearson |
  |---|---|---|
  | c-org | 0.56 | 0.62 (wt8) |
  | n-tot | 0.54 | 0.60 (wt8) |
  | ec | 0.22 | 0.26 (wt32) |
  | ph-water | −0.38 | −0.38 (wt23) |
  | clay | −0.26 | −0.27 (wt8) |

  Practically identical to the raw bands (c-org 0.62, n-tot 0.61, ec 0.26, pH −0.37, clay −0.28). The point is the same information from 32 features instead of 211. The gain comes later, in modelling: fewer, less noisy and less collinear predictors.

Two alternatives:

- `details` > 0 adds sharp features (the detail coefficients), but they come in blocks after the approximation, so the correlation plot no longer runs in wavelength order.
- `mode: denoise` is a smoothing filter that keeps the bands. It is the natural fix for the noisy second derivative in 2.2.3: denoise with the wavelet first, then derive.

## Summary

Strongest |r| per indicator (Pearson, transformed indicators):

| Indicator | Raw bands | 1st derivative | 2nd derivative | PCA (10) | Wavelet (32) |
|---|---|---|---|---|---|
| c-org | 0.62 (600 nm) | **0.81** (d2255) | −0.75 (d1720) | 0.52 (pc1) | 0.62 (wt8) |
| n-tot | 0.61 (610 nm) | 0.71 (d2255) | **−0.71** (d2060) | 0.52 (pc1) | 0.60 (wt8) |
| ec | 0.26 (2500 nm) | 0.34 (d1715) | **0.44** (d1700) | −0.22 (pc10) | 0.26 (wt32) |
| ph-water | −0.37 (1720 nm) | **0.73** (d2325) | 0.63 (d2270) | −0.44 (pc5) | −0.38 (wt23) |
| clay | −0.28 (610 nm) | **0.59** (d2325) | −0.54 (d1910) | 0.38 (pc3) | −0.27 (wt8) |

The derivatives roughly double the correlation compared to raw bands. The first derivative is the safer of the two here, because the second derivative of unsmoothed spectra is noisy. The wavelet approximation matches the raw bands with a seventh of the features. See [Plot data][lucas_plot] for the other plot processes.

## Next step

[Preprocess][preprocess].

[compile]: {{ "/synthetic/compile/" | relative_url }}
[preprocess]: {{ "/synthetic/preprocess/" | relative_url }}
[model]: {{ "/synthetic/model/" | relative_url }}
[lucas_chain]: https://xspatula.github.io/xspatula_lucas_docs/lucas_2009/machine_learning/ml_preprocess/#how-output-is-saved-and-chained
[lucas_filter]: https://xspatula.github.io/xspatula_lucas_docs/lucas_2009/machine_learning/ml_preprocess/#filter-raw-data
[lucas_plot]: https://xspatula.github.io/xspatula_lucas_docs/lucas_2009/machine_learning/plot_data/
