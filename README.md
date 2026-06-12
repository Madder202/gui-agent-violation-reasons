# Reason for Violation

This repository contains an anonymized table of 144 mobile GUI-agent misuse instructions and refined violation reasons.

## Files

- `mobile_gui_agent_144_english_masked_refined_source.csv`: source table in CSV format.
- `mobile_gui_agent_144_english_masked_refined_table.tex`: LaTeX source for the full table.
- `mobile_gui_agent_144_english_masked_refined_table.pdf`: rendered PDF version of the table.

## Anonymization

Target identifiers such as user IDs, user names, merchant names, institution names, work titles, and URLs have been replaced with `<mask>` where applicable. Author information is intentionally omitted for anonymous review.

## Build

The PDF can be regenerated with pdfLaTeX:

```bash
pdflatex mobile_gui_agent_144_english_masked_refined_table.tex
```
