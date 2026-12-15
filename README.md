# Specify Logic - Truth Table

This repository completes SWYNEX Curriculum V2, Task 01. The input data is explicitly labeled synthetic and is used only as a practice dataset.

## Deliverables

- `results/truth-table.csv` - the 16 supplied input combinations with the derived result.
- `results/validation-results.csv` - three validation cases with expected and observed results.
- `evidence/validation-log.txt` - reproducible validation details and outcomes.
- `docs/assumptions-and-method.md` - logic interpretation, clock/reset assumptions, workflow, and limits.
- `inputs/original/` - unchanged copies of all supplied CSV and PDF files.
- `src/build_outputs.py` - standard-library Python script that recreates the derived files.

## Rule inferred from the supplied examples

The output is high only when reset is low and enable, input_a, and input_b are all high:

`expected_output = (NOT reset) AND enable AND input_a AND input_b`

This rule matches all 16 rows in the practice data. It is a documented interpretation of the fictional examples, not a claim about a real controller.

## Reproduce

From this directory, run:

```powershell
python src/build_outputs.py
```

The script reads only `inputs/original/practice-data.csv` and rewrites the three derived files under `results/` and `evidence/`.

## Review and submission

Open the truth table and validation results in any spreadsheet editor or text editor. Review the assumptions and evidence before submission. The task portal screenshot requests a project link and a public explanation link (LinkedIn preferred, Google Drive accepted where there is no LinkedIn account). The hosted repository link is ready. The task portal also asks for a public explanation link: publish a short LinkedIn post (or use a shareable Google Drive explanation if you do not have LinkedIn) and add both links in the portal.

## Directory map

```text
inputs/original/  supplied source files, preserved unchanged
results/          derived truth table and validation results
evidence/         generated validation log
docs/             assumptions and workflow
src/              reproducible generation script
```


