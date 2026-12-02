# How to publish this package on GitHub and Zenodo

This file is written for whoever performs the upload (a person with a browser, or a
browser-driving agent logged in to both sites). Everything in the archive is ready to
publish as-is; nothing needs to be edited before upload, and three placeholders need to
be edited after.

The archive contains one top-level folder, `ustai-quality-audit/`. Its contents are the
repository root: `README.md`, `LICENSE`, `NOTICE`, `CITATION.cff`, `.gitignore`,
`.zenodo.json`, `environment.yml`, `requirements.txt`, `DEVIATIONS.md`, and the folders
`src/ scripts/ configs/ tests/ data/ results/ llm_annotator/ human_validation_materials/
docs/ notebooks/`. Do not add a second nesting level when uploading.

Two files begin with a dot (`.gitignore`, `.zenodo.json`). Some unzip tools and file
pickers hide them. Confirm both are present in the repository after upload; `.zenodo.json`
is what lets Zenodo fill the metadata automatically.

---

## Part 1 — GitHub repository

1. Sign in to github.com as the account or organisation that should own the package.
2. Create a new repository.
   - Name: `ustai-quality-audit`
   - Description: `Replication package for an empirical audit of user-story quality prediction on the UStAI dataset`
   - Visibility: **Public**
   - Do **not** tick "Add a README file", "Add .gitignore" or "Choose a license".
     The archive already contains all three; letting GitHub create them produces a
     conflicting initial commit.
3. Upload the files.
   - Browser route: on the empty repository page choose "uploading an existing file",
     then drag in the **contents** of `ustai-quality-audit/` (not the folder itself).
     GitHub's web uploader accepts nested folders but has a 100-file-per-upload limit,
     so upload in batches: first the top-level files, then one folder per batch
     (`results/` is the largest, about 14 MB across ~130 files).
     Commit message: `Initial release: replication package v1.1.0`
   - Command-line route (preferred if git is available):
     ```
     cd ustai-quality-audit
     git init -b main
     git add .
     git commit -m "Initial release: replication package v1.1.0"
     git remote add origin https://github.com/<OWNER>/ustai-quality-audit.git
     git push -u origin main
     ```
4. Repository settings (optional but useful):
   - Topics: `requirements-engineering`, `user-stories`, `empirical-software-engineering`,
     `replication-package`, `data-leakage`, `text-classification`
   - Features: disable Wikis and Projects; keep Issues enabled.
5. Record the repository URL. It is needed in Part 3.

No file in the archive contains a credential, token or private key, and no file needs to
be removed before the repository is made public. The raw UStAI data files are deliberately
absent (`data/download.py` fetches them); `.gitignore` keeps `data/raw/` out of the
repository if anyone runs the download locally.

---

## Part 2 — Zenodo deposition

There are two ways to archive on Zenodo. **Choose one.** Doing both creates two separate
records for the same software.

### Option A — GitHub integration (recommended; keeps future versions in sync)

1. Sign in to zenodo.org, ideally with "Log in with GitHub" so the accounts are linked.
2. Go to the Zenodo GitHub settings page (`zenodo.org/account/settings/github/`), find
   `<OWNER>/ustai-quality-audit` in the repository list and switch it **On**.
   If the repository does not appear, use "Sync now".
3. Back on GitHub, create a release:
   - Releases → "Create a new release"
   - Tag: `v1.1.0` (create the tag on `main`)
   - Title: `v1.1.0 — replication package for the IST submission`
   - Description: paste the first paragraph of `README.md`.
   - Publish release.
4. Zenodo picks the release up within a few minutes and creates a record, reading title,
   authors, description, keywords and licence from `.zenodo.json`. Check the record and
   correct anything the import got wrong (affiliations and ORCIDs in particular).
5. Zenodo issues **two** DOIs: a version DOI for `v1.1.0` and a concept DOI that always
   resolves to the newest version. **Use the concept DOI in the paper.**

### Option B — manual upload

1. zenodo.org → "New upload".
2. Upload file: `ustai-quality-audit-v1.1.0.zip` (the archive itself).
3. Metadata — copy from `ustai-quality-audit/.zenodo.json`:
   - Resource type: **Software**
   - Title: the `title` field of `.zenodo.json`
   - Authors: the five creators with their affiliations, in the order given
   - Description: the `description` field (it is HTML; paste it into the rich-text editor)
   - Licence: **MIT**
   - Version: `1.1.0`
   - Language: English
   - Keywords: the nine keywords listed
   - Related/alternate identifiers:
     - `10.1145/3727582.3728689` — "is derived from" — Dataset
     - `10.1007/s00766-016-0250-x` — "cites" — Publication/Article
     - the GitHub URL from Part 1 — "is supplemented by" — Software
   - Additional notes: the `notes` field
4. Optionally "Reserve DOI" before publishing if the DOI is needed in the manuscript
   before the deposition goes live.
5. Publish. Record both the version DOI and the concept DOI.

**Publishing on Zenodo is permanent.** Files cannot be changed after publication (metadata
can). Check the file list and the author order before pressing Publish.

---

## Part 3 — After both exist: replace three placeholders

The same two values appear in four places. Replace them everywhere:

| Placeholder | Replace with |
|---|---|
| `https://github.com/ORGANISATION/ustai-quality-audit` | the real repository URL |
| `10.5281/zenodo.XXXXXXX` | the Zenodo **concept** DOI |

Files to edit (all inside the repository, then commit and push):

1. `CITATION.cff` — `repository-code:` and `doi:`
2. `.zenodo.json` — add the GitHub URL under `related_identifiers` as `isSupplementTo`
3. `README.md` — the BibTeX block at the end
4. The manuscript's data availability statement, the cover letter and
   `AUTHOR_INPUT_NEEDED_IST.docx` (these are not in this archive; they are in the
   submission package).

If you edit `CITATION.cff` or `.zenodo.json` after the Zenodo record exists under
Option A, make a `v1.1.1` release so the archived copy also carries the final DOI.

---

## What this archive deliberately does not contain

- The manuscript, cover letter and highlights. They stay with the journal submission
  until acceptance; the repository is cited from the paper, not the other way round.
- The raw UStAI CSV files. They belong to the dataset authors and are fetched by
  `data/download.py`, which verifies the pinned revision's SHA-256.
- Internal correspondence drafts and working notes.
- Any human annotations. The human validation study described in
  `human_validation_materials/` has not been run. The verdicts in `llm_annotator/` come
  from a large-language-model annotator and are reported as a model condition, never as a
  reference standard — `llm_annotator/PROVENANCE_CHECK.md` explains why.
