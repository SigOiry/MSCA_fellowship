# MSCA Fellowship

This repository is the working space for developing a Marie Sklodowska-Curie Actions fellowship proposal in Quarto.

## Project structure

- `index.qmd`: project hub and submission overview.
- `part-a-worksheet.qmd`: drafting support for the portal-only Part A form.
- `part-b1.qmd`: renderable source for the Part B-1 submission PDF.
- `part-b2.qmd`: renderable source for the Part B-2 submission PDF.
- `_quarto.yml`: project configuration for multi-document rendering.
- `docs/`: rendered HTML site output.
- `Biblio/`: bibliography files and funder documentation.
- `Biblio/MSCA_ressources/`: source documents, guides, and official forms relevant to the call.

## Workflow

Render the full submission workspace with:

```powershell
quarto render
```

The current project configuration writes all rendered outputs to `docs/`, including:

- `docs/index.html`: workspace hub
- `docs/part-a-worksheet.html` and `docs/part-a-worksheet.pdf`
- `docs/part-b1.html` and `docs/part-b1.pdf`
- `docs/part-b2.html` and `docs/part-b2.pdf`

## Notes

- `Part A` is completed online in the Funding and Tenders Portal; the worksheet exists only to prepare that content locally.
- `Part B-1` and `Part B-2` are the actual proposal PDFs that this repository is structured to produce.
- Use `Biblio/references.bib` for literature and policy references cited in the proposal.
- The official MSCA background material already present in `Biblio/MSCA_ressources/` should remain the reference base for compliance and proposal structure.
