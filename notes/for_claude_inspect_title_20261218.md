# For Claude: inspect_pandas_dataset — title per displayed file — 2026-12-18

Code repo `/Users/thomasgumbricht/GitHub_xspatula/xspatula_lucas`, commits `7dec622` and `7cb8fbf` (pushed). Code:
`_Inspect_pandas_dataset` in `src/ai4sh/pandas_df_management.py`. The file is byte-identical in xspatula_ai4sh,
xspatula_lucas and xspatula_xspectre. Verify the claims below against the code, and report anything that does not
match in `notes/feedback_for_code_claude_<date>.md`.

## What changed

1. **Title per file.** Each `inspect_pandas_dataset` entry now begins its output with a blank line and the title
   `##### {parquet file name} #####`.
   - It is the first output of the entry, so **every** entry gets one: a normal file, a missing file, an unknown
     `project_root_fp`, and an empty `parquet_file` with no previous dataframe.
   - An empty `parquet_file` (or `none`, `previous`) is titled `##### previous dataframe #####`. The following line,
     "Loaded … rows from {file}", names the file that was resolved.
   - The purpose: a job file may list several `inspect_pandas_dataset` entries (one per file). Their outputs appear one
     after the other in one notebook cell, and the titles make them easy to tell apart.
2. **`show_size` default.** In the code it now falls back to true, matching the registration default. The behaviour
   is unchanged when the process is run normally.

## What to update

- `_machine_learning/parquet_files.md`, the `inspect_pandas_dataset` section:
  - mention the title line;
  - add a short example of a job file with two entries (made-up file names), with the stacked output shown as a
    schematic: `##### a.parquet #####` … `##### b.parquet #####` …;
  - state that `show_size` defaults to true.
- If any page shows example output of `inspect_pandas_dataset`, add the title line to it.
