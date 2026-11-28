# Developing a lesson's code and notebook

The learner-facing setup is in `STUDY-WORKSPACE.md`. This file documents the technical authoring workflow and is excluded from the reader's explicit reading list.

1. Complete the written lesson with concepts, a worked case, code explanations, alternatives, exercises and answers. Keep organisational claims distinct from implementation behaviour.
2. Place reusable code and fictional fixtures under `examples/<module>/` or `src/ai_orgdesign/`. Explain the complete implementation in the notes. Avoid copying a large implementation into several notebooks.
3. Create a draft with `uv run python scripts/new_notebook.py --lesson modules/<module>/01-topic.md --folder <module>`. The script refuses to overwrite an existing notebook. Complete the text, demonstrations, exercises and worked answers before publication.
4. Add only necessary packages with `uv add <package>`. Commit `pyproject.toml` and `uv.lock` together. Do not add credentials. Provider lessons must load the root `.env` through the shared helper and state precisely which cell sends a request.
5. Add the finished lesson/notebook pair to `study-manifest.json`, recording credential and network requirements accurately. Add the reading to `browser-reader/module-readings.json` and update curriculum status only when the complete module meets its learning objectives. Downloaded notebook filenames must be unique across modules; use module prefixes in future names if needed.
6. Run `uv run --locked pytest`, `uv run --locked python scripts/verify_notebooks.py` and `node browser-reader/scripts/check.mjs`. The notebook verifier executes every manifest entry, so later paid or network-dependent lessons need an explicit opt-in execution policy before they enter the default verification path. Never silently send paid requests during a routine check.
7. Save published notebooks with empty outputs. Keep learner edits and local results out of the shared baseline. Check public notes and notebook Markdown for personal framing, unsupported claims, complex prose and em dashes.

The setup script recreates the locked environment and kernel registration on another computer. Virtual environments, credentials, caches and generated reader files remain ignored. The existing companion edition is maintained separately on `main`; this checkout stays on the course development branch.

Each lesson needs a distinct activity, an independent attempt and a separate worked answer. Run `uv run --locked python scripts/check_learning_path.py` to check mappings and repeated activities. This structural check supports, but does not replace, human review. Model-facing examples must show usage and failure handling; their deterministic fixtures cannot be reported as model observations.

## Anchor instructions in the material a reader can see

When a teaching passage asks someone to read, compare, calculate or inspect something, put the material beside the instruction or point to it precisely. Name the table and its column, quote the relevant field, or link the section containing the example. For a notebook, identify the cell by its heading or its first distinctive line. State whether the value is visible in the lesson, appears after running the cell, or is something the learner should work out independently.

Keep the learner, the program and the person doing the business work distinct. “Now read the second sentence” leaves the location and the actor unclear. With the training table on the page, write “Compare rows 1 and 3 in the **Word after ‘the’** column. Both contain ‘order’. In the right-hand column the program raises its count from one to two.” For an exercise, give the learner the question before revealing the result.

Carry one example across changes in representation. Show the source sentence, the pair of words it supplies and the tally entry the program changes. When explaining code, substitute the actual values into one expression. When asking for a written answer, say where to record it and where to find the worked answer.

During review, open the section directly as a first-time reader would. Can the reader locate the input, tell who performs the action, complete it and recognise the result? Check the reading-only route as well as the notebook. If the instruction relies on a previous screen, an unrun cell or a remembered value, supply the missing information at the point of use.

## Research references

Maintain scholarly records in `references/catalog.json`, retaining stable keys, chapter-use mappings, version information and source-access boundaries. Run `python3 scripts/build_bibliography.py` to regenerate `reference/bibliography.md` and `references/references.bib`, then `python3 scripts/check_bibliography.py` and the reader check. Do not treat metadata retrieval as full-text inspection. Keep internal source assessments and publishing plans under ignored `.private/`; do not bundle publication PDFs.
