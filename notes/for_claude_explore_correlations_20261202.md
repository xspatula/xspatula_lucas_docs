# For Claude: document "2 Explore correlations" of the synthetic tutorial

Date: 2026-12-02. Written from the code repo session that built the two correlation processes.

## Task

Document every cell of **block 2 "Explore correlations"** in
`../xspatula_lucas/synthetic_dataset/project_synthetic/1_compile_dataset.ipynb` (notebook cells 13–25:
sections 2, 2.1, 2.1.1, 2.2, 2.2.1–2.2.4) in this docs repo, in the style of the existing synthetic
tutorial pages (`_synthetic/compile.md` is the model: notebook/process file header, JSON block, parameter
table, figures, short interpretation, links, "Next step").

Read the notebook yourself for the cell text and outputs; the process files are in
`../xspatula_lucas/synthetic_dataset/project_synthetic/process/correlation/`. All figures are already in
`assets/media/synthetic/` (listed below). Do not run any code and do not edit the code repo.

The data are synthetic (see `notes/for_claude_synthetic_docs_20261108.md`): interpret the figures as a
demonstration of the method, never as soil science findings about real soils.

## Where it goes

- **New page** `_synthetic/explore_correlations.md`, permalink `/synthetic/correlations/`, title
  "Explore correlations", `sidebar: nav: "synthetic"`, `date` and `last_modified_at` 2026-12-02,
  front matter otherwise as `_synthetic/compile.md`. A new page, because `compile.md` is already long and
  block 2 is a topic of its own (it has the same notebook, so say so in the header).
- `_data/navigation.yml`: add the page to the `synthetic` nav **between "Compile and inspect"
  (`/synthetic/compile/`) and "Preprocess" (`/synthetic/preprocess/`)**.
- `_synthetic/compile.md`: change "Next step" to the new page; the new page's "Next step" is
  [Preprocess].
- `_synthetic/synopsis.md` (and `README.md`/`index.md` if they list the synthetic pages): add the page
  where the other pages are listed. Check, do not assume.
- Section numbers on the page follow the notebook (2.1.1, 2.2.1 …), as `compile.md` does with 1.1–1.3.

## The two processes (both new, root process `plot`)

Both read a compiled parquet (`dataframe`: `raw` = the compiled set, `previous` = the latest saved
dataframe, or a file name) and share these parameters:

| Parameter | Value in the notebook | Meaning |
|---|---|---|
| `project_root_fp` | `./project_synthetic/data/compiled/synthetic_calibration_10nm` | compiled calibration set |
| `dataframe` | `raw` or `previous` | input dataframe |
| `test_size` | 0.2 | the 20 % holdout (same sample-id split as band selection and modelling) is **left out**, so correlations used to choose features never see the test samples; 0 = all samples. Hence n = 1600 of 2000 |
| `targetfeaturesymbols` | `default` | labels and colours of the indicators |
| `transformation` | `default` | indicator transformation, applied to **Pearson only**. Default log-transforms c-org, n-tot and ec (as on the compile page) |
| `spearman`, `pearson` | true, true | one or both methods |
| `colormap` | `default` | matrix: red (−1) – yellow (0) – blue (+1); spectrum: indicator symbol colours |
| `show`, `save` | true, false | `save` writes the png and the correlation table(s) as csv to `<project_root_fp>/plot/` |

Correlation is pairwise: each pair uses the samples where both have a value. **Clay has n = 1239**
(missing values), the others 1600; the figures show this.

No `standardisation` parameter, on purpose: standardisation is a linear rescaling and changes neither
Pearson nor Spearman. Spearman is rank based, so the (monotone) transformation does not change it either;
only Pearson changes with the transformation.

**`plot_correlation_matrix`** — `feature_array`: features to correlate (indicators, numeric covariates,
bands or components; glob patterns such as `wl_nm_1*` or `pc*` allowed; empty = all numeric
non-spectral columns). With both methods one matrix: **Spearman below, Pearson above the diagonal**.
Coefficients are written in the cells up to 20 features.

**`plot_correlation_spectrum`** — `indicator_array`: indicators to correlate with every spectral
column; optional `band_min`, `band_max` (0 = no limit). One line per indicator, one panel per method,
the strongest |r| per indicator marked with its band and printed as a table. Spectral columns can be
bands (`wl_nm_*`), derivatives (`d<nm>`, plotted at the midpoint wavelength between the two bands),
principal components (`pc<n>`), Ward clusters (`wc<n>`) or wavelet coefficients (`wt<n>`).
The title names the preprocessing chain (`chain: d1`, `d2`, `pca10`).

Cells 2.2.2–2.2.4 each run **two processes in one process file**: a preprocessing step
(`spectra_derivative` with `derivative` 1 or 2, or `spectra_decomposition` with `method: pca`,
`n_components: 10`) that saves a derived parquet (`….d1.parquet`, `….d2.parquet`, `….pca10.parquet`),
then `plot_correlation_spectrum` with `dataframe: "previous"`, which picks that parquet up. Show one of
these two-process JSON files in full (2.2.2) and explain the `previous` chaining; for 2.2.3 and 2.2.4
state only what differs.

## Cells, figures and what to say

Figure links as in `compile.md`: `{{ "/assets/media/synthetic/<name with %20 for spaces>" | relative_url }}`.

### 2 / 2.1 / 2.1.1 Indicator correlations — `correlate_synthetic_indicators.json`

Figure: `2.1.1 Spearman and Pearson indicator correlations.png` (matrix of the 7 indicators).

- c-org – n-tot: 0.91 (Spearman) / 0.92 (Pearson): same organic source, the notebook's example.
- Texture: sand – silt −0.89, sand – clay −0.78/−0.77. **Explain why**: clay + silt + sand = 100 %, so
  the fractions are forced to correlate negatively (closure of compositional data). This is a property of
  the data, not a soil process; models of one fraction will partly carry the others.
- pH – clay +0.58/+0.54, pH – c-org −0.49/−0.50; ec correlates moderately with n-tot (0.53/0.57).
- Note for the reader: the axis labels show `log(…)` for c-org, n-tot and ec; that applies to the
  Pearson (upper) triangle; the Spearman values are the same with or without the log.
- Use: strongly correlated indicators can be predicted from each other or share spectral features;
  check this before trusting a model of one of them.

### 2.2 Correlation between spectra and indicators (intro)

Keep the notebook's point: correlations with raw bands, then with derivatives and PCA, which often reveal
more. Add one analogy-free sentence on why: raw absorbance is dominated by overall brightness and
baseline shifts; derivatives remove offset (1st) and slope (2nd) and leave absorption features.

### 2.2.1 Raw bands — `correlate_synthetic_band_spectrum.json`

Figure: `2.2.1 Raw spectral bands versus indicators.png`.

- Flat curves: every indicator has roughly the same r across the whole spectrum (c-org and n-tot
  ≈ 0.45 everywhere, peak 0.56/0.62 at 600–610 nm; pH ≈ −0.3, strongest at 1720–1730 nm; clay ≈ −0.25;
  ec ≈ 0.2). That is the signature of **brightness (albedo)**, not of specific absorption: darker soils
  have more organic matter.
- The dips at about 1410, 1910 and 2210 nm are the water/OH and clay-mineral absorption regions.
- Conclusion: raw bands tell you little about *where* the information is; go to derivatives.

### 2.2.2 First derivative — `correlate_synthetic_first-derivative_spectrum.json`

Figures: `2.2.2 Spectra first derivative versus indicators d1.png` (input spectra and their first
derivative, drawn by `spectra_derivative`), then
`2.2.2 Spectra first derivative versus indicators correlation.png`.

- Much stronger and band-specific: c-org 0.73/0.80 at d2255, n-tot 0.62/0.71 at d2255, pH 0.74/0.73 and
  clay 0.65/0.59 at d2325, ec ≈ 0.3–0.34. In the visible (600–800 nm) c-org and n-tot reach about −0.6.
- Derivative columns are named by the midpoint wavelength (`d2255` = between 2250 and 2260 nm).

### 2.2.3 Second derivative — `correlate_synthetic_second-derivative_spectrum.json`

Figures: `2.2.3 Spectra second derivative versus indicators d2.png`, then
`2.2.3 Spectra second derivative versus indicators correlation.png`.

- Peaks: c-org −0.74/−0.75 at 1720–1730 nm, n-tot −0.67/−0.71 at 2050–2060 nm, pH 0.73/0.63 at
  2270–2310 nm, clay 0.60 at 1450 nm (Spearman) / −0.54 at 1910 nm (Pearson), ec 0.37/0.44.
- **Caution, say it plainly**: the curves alternate sign between neighbouring bands. The second
  derivative amplifies noise, and the 10 nm spectra are not smoothed first, so single-band peaks are
  fragile (Spearman and Pearson pick different bands for n-tot, pH and clay). Smooth before deriving
  (the filter processes on the [Preprocess] page) and trust regions, not single bands.

### 2.2.4 PCA — `correlate_synthetic_pca_spectrum.json`

Figures: `2.2.4 Spectra PCA versus indicators pca.png` (spectra and their 10 component scores; the
title reports the explained variance), then `2.2.4 Spectra PCA versus indicators correlation.png`.

- x-axis is the component number, not wavelength. Strongest: c-org and n-tot with pc1 (0.48/0.52), clay
  with pc3 (0.42/0.38), pH with pc5 (−0.46/−0.44), ec weak (pc10, −0.22).
- Correlations are weaker than with the derivatives. Explain why: PCA is **unsupervised**: it orders
  components by spectral variance, not by relevance to any indicator, so the information an indicator
  needs can be spread over several components. Supervised methods (PLS, band selection on the
  Preprocess and Model pages) use the indicator.
- Why a spectrum plot and not the matrix for PCA: the matrix would spend most cells on component ×
  component pairs, which are ~0 by construction (components are uncorrelated). The matrix still works
  (`feature_array: [..., "pc*"]`) if you want the indicator × indicator block beside them; mention in one
  sentence.

### Summary table (end of page)

A short table of the best |r| per indicator for raw / d1 / d2 / PCA (Pearson is enough), taken from the
printed tables in the notebook outputs, so the reader sees the gain from derivatives at a glance.

## Fix, do not copy

The notebook markdown has typos and two wrong cell numbers; write correct text in the docs:
"idnicators", "obviosly", "abosrbance", "derivatve", "transfomration", "applis"; under 2.2.2 the text says
"Cell 2.2.3 extract the first derivative" (should be 2.2.2); "extract" → "extracts".

## Out of scope / ask the user

- Do not add the two processes to the LUCAS 2009 reference pages (`_lucas_2009/machine_learning/plot_data.md`)
  unless asked; mention it as an open question in your summary.
- Do not mention the AI4SH project or its data (CLAUDE.md rule).

## When done

Serve locally (`notes/local_serve_cmd.txt`), check all 8 images render and the nav order, then append a
dated work log to the end of this file (what was written, files changed).

## Work log 2026-12-02

Written:
- New page `_synthetic/explore_correlations.md` (`/synthetic/correlations/`): shared-parameter table, 2.1/2.1.1
  matrix (JSON, parameter, figure, closure explanation), 2.2 intro + spectrum-only parameters, 2.2.1–2.2.4
  (two-process JSON shown in full for 2.2.2 with `previous` chaining; 2.2.3/2.2.4 only differences),
  second-derivative warning notice, PCA unsupervised explanation, summary table (Pearson best |r|), Next step.
  Notebook typos and wrong cell numbers corrected in the text.
- `_synthetic/compile.md`: Next step → Explore correlations.
- `_data/navigation.yml`: page added between Compile and inspect and Preprocess.
- `_config.yml`: `explore_correlations` added to `nav_order: synthetic` (also needed, not in the instructions).
- `_synthetic/synopsis.md`: run-order table row 4 added, steps renumbered 1–8, "Steps 3–8" text.
- README.md/index.md: checked, they do not list the individual synthetic pages; unchanged.
- Built locally: all 8 images resolve, nav order correct.

Deviations from these instructions:
- Filter link goes to the LUCAS 2009 ML Preprocess page (`#filter-raw-data`); the synthetic Preprocess page
  has no filter processes.
- Summary table and bullets use code-output values rounded to 2 decimals (c-org d1 Pearson 0.805 → 0.81).

2026-12-02 (later): added section "Correlation plots" to `_machine_learning/plot_data.md` (LUCAS 2009
reference): shared parameter table with process defaults, `plot_correlation_matrix`
(`correlate_lucas2009_indicators.json`, notebook `select_indicator_only.ipynb`), `plot_correlation_spectrum`
(the four `compile_dataframe.ipynb` files, first-derivative two-process JSON in full), saved file names.
No link to /synthetic/ (README rule: nothing links in).

## Addendum 2026-12-02: new cell 2.2.5 (wavelet), to add to the existing page

The notebook got one more pair of cells (notebook cells 26–27): **2.2.5 Spectra wavelet versus
indicators**. Add it to `_synthetic/explore_correlations.md` after 2.2.4 and before `## Summary`, in the
same style as 2.2.3/2.2.4: only the differing first process, then figures, then bullets.

**Process file**: `process/correlation/correlate_synthetic_wavelet_spectrum.json`. Same structure as 2.2.2;
the first process is:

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

It saves `synthetic_calibration_10nm.wt3.parquet` (columns `wt1` .. `wt32`). The suffix carries the level,
the details and a non-db4 wavelet: `.wt3`, `.wt4d1`, `.wt3-sym8`, `.wd3`. The figure was made before this
change, so its title still says `chain: wt`; a rerun shows `wt3`. Use the new names in the text. Give a short parameter table for the four wavelet parameters:
- `mode`: `denoise` keeps the bands and only removes noise (suffix `.wd<level>`). `coefficients` replaces the
  bands with wavelet coefficients (suffix `.wt<level>[d<details>]`).
- `wavelet`: a discrete PyWavelets wavelet, default `db4` (Daubechies 4); also `sym8`, `coif3`, `haar`.
- `level`: decomposition levels, default 3. Each level halves the number of approximation coefficients:
  211 bands → 32 at level 3 and 19 at level 4. Level 4 is the maximum for 211 bands with `db4`; higher
  values are capped.
- `details`: coefficients mode only. The number of detail levels kept next to the approximation, coarsest
  first; default 0 = approximation only.

Figures:
- `2.2.5 Spectra wavelet versus indicators wavelet.png`: the input spectra and the 32 approximation
  coefficients (block label `A3`).
- `2.2.5 Spectra wavelet versus indicators correlation.png`: the correlation spectrum.

URL-encode spaces as `%20`, like the other images.

What to say:
- **Compression, not new information.** With `details: 0`, only the approximation coefficients are kept. They
  are a smoothed, down-sampled copy of the spectrum; the wavelet figure looks like the input spectra squeezed
  to 32 points. The correlation curves are therefore a coarse copy of the raw-band curves in 2.2.1.
- The x-axis is the **coefficient index**, not nm. Coefficients run in wavelength order (`wt1` at the short-wave end),
  but each one is a weighted average of about 8 neighbouring bands, and edge padding adds a few
  coefficients at both ends. Do not convert indices to wavelengths.
- Strongest |r| (Spearman / Pearson, Pearson on the default log-transformed c-org, n-tot, ec):

  | Indicator | Spearman | Pearson |
  |---|---|---|
  | c-org | 0.56 | 0.62 (wt8) |
  | n-tot | 0.54 | 0.60 (wt8) |
  | ec | 0.22 | 0.26 (wt32) |
  | ph-water | −0.38 | −0.38 (wt23) |
  | clay | −0.26 | −0.27 (wt8) |

  These are practically identical to the raw bands (c-org 0.62 at 600 nm, n-tot 0.61, ec 0.26, pH −0.37,
  clay −0.28). The point is the same information from 32 features instead of 211. The gain comes later,
  in modelling: fewer, less noisy, less collinear predictors.
- One sentence each on the alternatives:
  - `details` > 0 adds sharp features (detail coefficients), but they come in blocks after the
    approximation, so the correlation plot no longer runs in wavelength order.
  - `mode: denoise` is a smoothing filter that keeps the bands. It is the natural fix for the noisy second
    derivative in 2.2.3: run the wavelet denoise first, then the derivative.

Also update:
- `## Summary` table: add a column `Wavelet (32)` with the Pearson values above (0.62 wt8, 0.60 wt8,
  0.26 wt32, −0.38 wt23, −0.27 wt8). Leave the bold marks where they are.
- Any intro text or synopsis row that lists the steps as "raw / derivatives / PCA": add wavelet.
- The work log in this file.

Then serve again and check the two new images render.

## Work log 2026-12-02: addendum 2.2.5

- `_synthetic/explore_correlations.md`: new section 2.2.5 after 2.2.4 (differing first process
  `spectra_wavelet`, 4-parameter table with code defaults (`mode` default is `denoise`), both figures,
  compression/index/table bullets, `details` and `denoise` alternatives). Summary table: column
  `Wavelet (32)` plus one closing sentence. Excerpt and chain-id list (`wt`) updated.
  Synopsis row has no method list; unchanged.
- Numbers checked against the correlation figure (notebook cell 27 has no saved output) and the
  coefficient counts against PyWavelets (db4: 211 → 109 → 58 → 32 → 19; max level 4).
- Built locally: all 10 images resolve.

## Reply from the code repo to `comments_from_xspatula_lucas_docs_20261202.md` (2026-12-02)

1. **PCA fitted on all samples. No code change; correct the claim on the page instead.** Every
   preprocessing step that is fitted on the data, not just PCA, uses all samples in the exploratory
   processes: PCA, mean-centring/autoscaling (column means), MSC (mean spectrum), variance threshold and Ward
   clustering. All of these are unsupervised: no indicator value is used, so nothing about the test
   indicators leaks in. `regression_modeling` refits the whole `preprocessing_chain` on the training samples
   only, so the reported model metrics are clean. Band selection on a `.pca10` parquet sees component scores
   whose loadings were shaped partly by test spectra, which is a mild, unsupervised effect on its CV scores
   only. Wording for the page: "the correlation is computed on the training samples; the PCA itself is fitted
   on all spectra (unsupervised, no indicator values used). The final model refits it on the training
   samples only". Remove or qualify "never sees the test samples" wherever it refers to PCA.
2. **Variance printed with 2 decimals now.** The synthetic run gives 99.97 %, not 100.0 %. Update the 2.2.4 text:
   drop "rounds to 100 %" and say 99.97 % (nearly everything, because the spectra are mixes of a few
   sources). The figure still shows 100.0 % until it is re-made; say that, or ask the user for a new figure.
3. **Wavelet suffix fixed** as you suggested: `.wt3`, `.wt4d1`, `.wt3-sym8`, `.wd3` (`Wavelet_abbrev`,
   `DERIVED_STEM_RE`). Old `.wt`/`.wd` files are still recognised. If the LUCAS reference pages
   (`_machine_learning/…`) mention `.wt`/`.wd`, update them.

## Work log 2026-12-02: corrections after the code-repo reply

1. PCA/holdout: `explore_correlations.md` shared table now says the test *indicator values* never enter
   the correlation and points to 2.2.4; 2.2.4 has the suggested paragraph (correlation on training
   samples, PCA fitted on all spectra, unsupervised, final model refits on training only).
   `_machine_learning/plot_data.md` `test_size` row qualified the same way (PCA, meancentring, MSC, Ward).
2. 2.2.4: "rounds to 100 %" → 99.97 %, with a note that the figure still shows 100.0 %.
3. 2.2.5: suffixes `.wd<level>`, `.wt<level>[d<details>]`, `-<wavelet>` when not db4; saved file
   `.wt3.parquet`; chain id `wt3`; note that the figures still show `chain: wt`.
   `_machine_learning/` has no `.wt`/`.wd` mentions; nothing to change there.
Open: re-make the 2.2.4 PCA figure and the 2.2.5 figures with the new code, then drop the two notes.

## Work log 2026-12-02: re-made figures

- User re-ran cells 2.2.4 and 2.2.5 with the new code and replaced `2.2.4 … pca.png` (title now
  "PCA 10 (99.97 % variance)") and `2.2.5 … correlation.png` (title now `chain: wt3`).
- Saved notebook outputs checked: all PCA and wavelet r values unchanged, so no number on the page changed.
- Removed the two "figure is older" notes from `explore_correlations.md`. Nothing open.
