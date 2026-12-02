---
title: "Plot Data"
layout: single
sidebar:
  nav: "lucas_2009"
permalink: /lucas_2009/machine_learning/plot_data/
author_profile: false
---

Look at the selection before preprocessing: the distribution of each indicator, the class counts of the
covariates and filters, and the spectra under different scatter corrections, scalers and filters. The
plots help decide which transformation, standardisation and spectral enhancement to apply in
[ML preprocessing][ml_preprocess].

## Which file is plotted

`project_root_fp` points at a folder, not a file. The plot reads the latest selected parquet registered in
the folder's `.previous_dataframe`, normally the selection you just ran (see
[The previous dataframe][previous_dataframe]).

## Plot indicators and covariates

`plot_indicators` reads both `indicator_array` and `covariate_array` from the selection in
`project_root_fp`.

**Process file**: `project_lucas_2009/process/plot/plot_lucas2009_indicators.json`

```json
{
  "process": [
    {
      "process": "plot_indicators",
      "parameters": {
        "project_root_fp": "./project_lucas_2009/data/indicator/lucas_eu_2009",
        "indicator_array": ["cec", "clay", "silt", "sand", "c-org", "n-tot", "ph-water"],
        "targetfeaturesymbols": "default",
        "standardisation": "default",
        "transformation": "default",
        "single_canvas_plot": true,
        "individual_canvas_plot": false,
        "boxplot": true,
        "histogram": true,
        "show": true,
        "save": true
      }
    }
  ]
}
```

- Without `indicator_array`, every column except the key, `class_*` and band columns is plotted.
- Numeric indicators get a boxplot and a histogram. `single_canvas_plot` draws all indicators on one
  canvas, `individual_canvas_plot` one canvas per indicator.
- Saved to `<project_root_fp>/plot/`, e.g. `boxplot_all-indicators_z_log.png` and
  `histogram_all-indicators_z_log.png` (the suffix names the standardisation and transformation), or
  `boxplot_<indicator>.png` per indicator.

**Process file**: `project_lucas_2009/process/plot/plot_covariate.json`

```json
{
  "process": [
    {
      "process": "plot_indicators",
      "parameters": {
        "project_root_fp": "./project_lucas_2009/data/covariate/lucas_eu_2009",
        "covariate_array": ["landcover", "landuse", "biogeo16"],
        "class_label": "display_name",
        "targetfeaturesymbols": "default",
        "standardisation": "default",
        "transformation": "default",
        "single_canvas_plot": true,
        "individual_canvas_plot": false,
        "boxplot": true,
        "histogram": true,
        "show": true,
        "save": true
      }
    }
  ]
}
```

**Nominal columns** (classes) can't be histogrammed or transformed. They are drawn as horizontal bars of
class counts: largest on top, at most `max_classes` (default 15), the rest summed as
`other (N classes)`. Files: `classes_<name>.png` and `classes_all-covariates.png`.

| Parameter | Description |
|---|---|
| `class_label` | `display_name` (default), `tag`, `name` or `alias`. Only changes the plot labels, not the data |
| `max_classes` | Max number of classes per covariate, default 15 |

A rank other than `lowest` is shown in the title, e.g. "Land cover (order)".

**Bar style** per covariate in the plot symbol set `targetfeaturesymbols` ([ML settings][ml_settings]):

```json
"landcover": {
  "color": "olivedrab",
  "alpha": 0.6,
  "hatch": "//",
  "label": "Land cover",
  "unit": "native"
}
```

- `color`, `alpha`, `edgecolor`
- `hatch`: `/`, `\`, `|`, `-`, `+`, `x`, `o`, `O`, `.`, `*`; double a character for denser hatching
- `fill: false` draws the outline only

Defaults: landcover olivedrab `//`, landuse goldenrod `\\`, biogeo16 teal `xx`, all at alpha 0.6. The
`standard` transformation and standardisation sets leave the three covariates unchanged; non-numeric
columns are skipped anyway.

`targetfeaturesymbols` is the same file used for [indicator units][indicator_units]. In the plot it only
controls colour, label and axis unit; no translation happens on the plotted values.

### Plot a filter's class distribution

To see how a [class filtered][class_filters] selection splits, put its `class_*` column in
`covariate_array`. On the cropland/grassland selection:

```json
"indicator_array": ["clay"],
"covariate_array": ["class_landcover"]
```

prints `Plotting 1 numeric: ['clay'] and 1 nominal: ['class_landcover']` and saves
`classes_class_landcover.png` and `boxplot_clay.png`. `targetfeaturesymbols.json` has no entry for
`class_*` names, so the default bar style applies.

### Coming next

Colouring the indicator plots by class, and marker shape by campaign or sampling log, are planned. The
columns needed (`class_*`, `campaign_tag`, `sampling_log_tag`) are already in every parquet. There are no
plot parameters for it yet.

## Spectra plots

The four spectra plots below read the spectra selection. All four process files set

```json
"project_root_fp": "./project_lucas_2009/data/spectra/foss-xds-rca/ds2/lucas_eu_2009"
```

They are cells in both `select_spectra_only.ipynb` and `explore_select_data.ipynb`.

### Plot spectra and scatter correction options

Overlays the raw spectra against each available scatter-correction scaler (SNV, MSC, ...) so you can
compare them before picking one for [ML preprocessing][ml_preprocess].

**Process file**: `project_lucas_2009/process/plot/plot_spectra_scattercorrection_scalers.json`

### Plot spectra and scaling method options

Same idea, for the scaling methods (meancentring, autoscaling, paretoscaling, poissonscaling).

**Process file**: `project_lucas_2009/process/plot/plot_spectra_scaling_methods.json`

### Plot spectra

A plain spectra plot of the selected dataset, no processing applied.

**Process file**: `project_lucas_2009/process/plot/plot_spectra.json`

### Plot filter spectra

Plots the spectra smoothed with the `filter` preset: moving-average, gauss, savitzky-golay, lowess or
loess. The process file uses `lowess`.

**Process file**: `project_lucas_2009/process/plot/plot_filter_spectra.json`

## Correlation plots

Two processes, both under the root process `plot`, show how features relate before you model them:

- `plot_correlation_matrix`: every feature against every other feature.
- `plot_correlation_spectrum`: every indicator against every spectral column, drawn along the spectrum.

### Shared parameters

| Parameter | Default | Description |
|---|---|---|
| `project_root_fp` | | folder of the parquet to read |
| `dataframe` | `raw` | `raw` = the selected dataset; `previous` = the latest dataframe in `.previous_dataframe` (see [The previous dataframe][previous_dataframe]); or a parquet file name in `project_root_fp` (`.parquet` optional) |
| `test_size` | 0.2 | fraction of samples held out and **left out** of the correlation. The split is the same sample-id hash split that band selection and regression use, so the test indicator values never enter a correlation used to choose features. 0 = all samples. A fitted preprocessing step in the same file (PCA, meancentring, MSC, Ward clustering) still uses all spectra: unsupervised, no indicator values. `regression_modeling` refits the whole chain on the training samples only |
| `targetfeaturesymbols` | `default` | plot symbol set (or JSON file) for labels and colours; features without a symbol are labelled by column name |
| `transformation` | `default` | indicator transformation applied before the **Pearson** correlation only. `default` = the predefined transformation per indicator (log for skewed indicators such as c-org and n-tot); `none` skips all |
| `spearman` | true | Spearman rank correlation |
| `pearson` | false | Pearson correlation |
| `colormap` | `default` | matrix: `Spectral`, red (−1) – yellow (0) – blue (+1); spectrum: the symbol colour of each indicator. Or any matplotlib colormap name |
| `show` | true | show the plot |
| `save` | false | save the png and the correlation table(s) as csv to `<project_root_fp>/plot/` |

- At least one of `spearman` and `pearson` must be true. With both, you get both in one run.
- Correlation is **pairwise**: each pair uses the samples where both have a value. The plots print the n
  (for the matrix as the min–max over all pairs).
- There is no `standardisation` parameter: a linear rescaling changes neither Pearson nor Spearman.
  Spearman is rank based, so a monotone transformation (log) does not change it either. Only Pearson
  depends on `transformation`.
- Nominal (class) columns can't be correlated and are skipped with a warning.

### Plot correlation matrix

**Process file**: `project_lucas_2009/process/correlation/correlate_lucas2009_indicators.json`
(notebook `select_indicator_only.ipynb`)

```json
{
  "process": [
    {
      "process": "plot_correlation_matrix",
      "parameters": {
        "project_root_fp": "./project_lucas_2009/data/indicator/lucas_eu_2009",
        "dataframe": "raw",
        "test_size": 0.2,
        "feature_array": ["cec", "clay", "silt", "sand", "c-org", "n-tot", "ph-water"],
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

| Parameter | Default | Description |
|---|---|---|
| `feature_array` | empty | features to correlate: indicators, numeric covariates, spectral bands or components. Glob patterns allowed, e.g. `wl_nm_1*`, `pc*`. Empty = all numeric non-spectral columns |

- With both methods: one matrix, **Spearman below and Pearson above the diagonal**, diagonal blank. With
  one method: the full matrix.
- Coefficients are written in the cells up to 20 features; above that only the colours.
- Transformed indicators are labelled `log(…)`. With both methods that label applies to the Pearson
  (upper) triangle; the figure note says so.
- The tables are also printed in the cell.
- Saved files: `correlation_spearman_pearson_<stem>.png` (or `correlation_<method>_<stem>.png`) and
  `correlation_<method>_<stem>.csv`.
- Texture fractions (clay + silt + sand = 100 %) are forced to correlate negatively with each other. That
  is closure of compositional data, not a soil process.

### Plot correlation spectrum

**Process files** (notebook `compile_dataframe.ipynb`), all on
`./project_lucas_2009/data/compiled/lucas_2009_wetlab_foss-xds_10nm`:

| Process file | Spectral columns correlated |
|---|---|
| `correlate_lucas2009_band_spectrum.json` | raw bands |
| `first-derivative+correlate_lucas2009_spectrum.json` | first derivative |
| `second-derivative+correlate_lucas2009_spectrum.json` | second derivative |
| `pca+correlate_lucas2009_spectrum.json` | 10 principal components |

The last three run **two processes in one file**: a preprocessing step that saves a derived dataframe,
then `plot_correlation_spectrum` with `"dataframe": "previous"`, which picks that dataframe up:

```json
{
  "process": [
    {
      "process": "spectra_derivative",
      "parameters": {
        "project_root_fp": "./project_lucas_2009/data/compiled/lucas_2009_wetlab_foss-xds_10nm",
        "dataframe": "raw",
        "derivative": 1
      }
    },
    {
      "process": "plot_correlation_spectrum",
      "parameters": {
        "project_root_fp": "./project_lucas_2009/data/compiled/lucas_2009_wetlab_foss-xds_10nm",
        "dataframe": "previous",
        "test_size": 0.2,
        "indicator_array": ["clay", "c-org", "n-tot", "ph-water"],
        "band_min": 0,
        "band_max": 0,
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

The second-derivative file sets `"derivative": 2`; the PCA file replaces the first process with
`spectra_decomposition` (`"method": "pca"`, `"n_components": 10`). The derived dataframes are saved as
`<stem>.d1.parquet`, `<stem>.d2.parquet` and `<stem>.pca10.parquet` (see [ML preprocessing][ml_preprocess]).

| Parameter | Default | Description |
|---|---|---|
| `indicator_array` | empty | indicators (or numeric covariates) to correlate with every spectral column. Empty = all numeric non-spectral columns |
| `band_min` | 0 | lowest wavelength/wavenumber (or component number) to include; 0 = no limit |
| `band_max` | 0 | highest wavelength/wavenumber (or component number) to include; 0 = no limit |

- One line per indicator, one panel per method. The strongest |r| per indicator is marked with its band
  and printed as a table (`strongest band per indicator`).
- Spectral columns can be bands (`wl_*`, `wn_*`), derivatives (`d<nm>`, plotted at the midpoint
  wavelength between the two bands), principal components (`pc<n>`), Ward clusters (`wc<n>`) or wavelet
  coefficients (`wt<n>`). If a dataframe holds several kinds (e.g. a derivative appended to the bands),
  the last kind, i.e. the latest preprocessing step, is plotted.
- The title names the preprocessing chain of a derived dataframe (`chain: d1`), otherwise the signal type.
- Saved files: `correlation_spectrum_<methods>_<stem>.png` and `correlation_spectrum_<method>_<stem>.csv`
  (bands × indicators).

What to expect:

- **Raw bands** give flat curves: an indicator has about the same r over the whole spectrum. That is
  overall brightness (albedo), not specific absorption.
- **Derivatives** remove offset (first) and slope (second) and give stronger, band-specific peaks. The
  second derivative amplifies noise: smooth first ([Filter raw data][filter]) and trust regions, not single
  bands.
- **PCA** is unsupervised: components are ordered by spectral variance, not by relevance to an indicator,
  so correlations are usually weaker than with derivatives. Components are uncorrelated with each other,
  which is why the spectrum plot is more useful than a matrix here; the matrix still works with
  `"feature_array": [..., "pc*"]`.

## Next step

Proceed to [ML preprocessing][ml_preprocess] to clean and transform the compiled dataset
(`project_root_fp: ./project_lucas_2009/data/compiled/lucas_2009_10nm`).

[ml_preprocess]: {{ site.baseurl }}/lucas_2009/machine_learning/ml_preprocess/
[previous_dataframe]: {{ site.baseurl }}/lucas_2009/machine_learning/parquet_files/#the-previous-dataframe-previous_dataframe
[indicator_units]: {{ site.baseurl }}/lucas_2009/machine_learning/parquet_files/#indicator-units
[class_filters]: {{ site.baseurl }}/lucas_2009/machine_learning/select_data/#class-filters
[ml_settings]: {{ site.baseurl }}/lucas_2009/machine_learning/ml_settings/
[filter]: {{ site.baseurl }}/lucas_2009/machine_learning/ml_preprocess/#filter-raw-data
