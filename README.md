# Quantum Classical Multiplication

Research repository for quantum classical multiplication under [umd-quantumquest](https://github.com/umd-quantumquest).

## Structure

```
SAH/
├── Code/          # All source code, scripts, and notebooks
└── bibliography/  # Papers, references, and reading materials
```

## Conventions

### `Code/`

- One subdirectory per distinct project, experiment, or script, named in `kebab-case` (e.g. `qaoa-benchmarks/`).
- Each subdirectory should contain its own `README.md` explaining what it does and how to run it.
- Prefer self-contained, reproducible environments: include a `requirements.txt`, `pyproject.toml`, or `environment.yml` where applicable.
- Keep notebooks and scripts under the relevant project subdirectory rather than loose in `Code/`.
- Document any external data dependencies or configuration needed to run.

### `bibliography/`

- Store papers and references as PDFs or as BibTeX entries (e.g. `.bib` files).
- Name files using a consistent, searchable convention: `AuthorYear_Title.pdf` or `AuthorYear.bib`.
- Prefer BibTeX entries over bare PDFs when possible, so references can be reused in manuscripts.
- Keep one master `.bib` file (e.g. `references.bib`) up to date with any newly added references.

### General

- Write commit messages in the imperative mood (`Add quantum annealing benchmark script`).
- Never commit secrets, API keys, or large binary files. Use `.gitignore` and [Git LFS](https://git-lfs.com) for large datasets if needed.
- Pull before you push; keep `main` in a working state.
- Open a pull request for non-trivial changes so the work can be reviewed.

## Adding to the Repo

1. Clone the repository: `git clone https://github.com/umd-quantumquest/SAH.git`
2. Create a branch for your work: `git checkout -b <your-topic>`
3. Add your code under `Code/` or references under `bibliography/` following the conventions above.
4. Commit and open a pull request against `main`.
