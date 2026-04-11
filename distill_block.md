### OPERATION: DISTILL (run after new material is added to raw/)

**Trigger phrase**: "distill new research" or "run distillation"

**What counts as a concept**: A concept warrants its own article at `wiki/concepts/<slug>.md` if it is a named technique, method, framework, system, phenomenon, theory, philosophical position, psychological construct, or term of art that would be useful to define and cross-reference independently. For humanities and philosophy sources this includes named arguments, distinctions, mental states, and theoretical entities. Proper nouns that are people go to `wiki/people/`, not `wiki/concepts/`. Generic words ("data", "model", "result") do not get concept articles unless they carry specific technical meaning in your domain. When in doubt, create the article — stubs are fine and can be expanded later.

**Steps**:

1. **Inventory**: Read `wiki/INDEX.md` once to build the list of already-processed source files. Do not use `list_files` to verify or supplement this — INDEX.md is the authoritative record of wiki state. Trust it and proceed without re-scanning the filesystem.
2. **Discovery**: Scan `raw/` recursively for all `.md` and `.pdf` files. Diff against the processed list to identify unprocessed sources.
3. **Processing**: For each new/unprocessed source file, perform the following sub-steps in order:
   a. **Read & Ingest**: Read the full file content. If the source is a `.md` file that references images in `raw/assets/`, read those images too for additional context before summarizing.
   b. **Summarize**: Create or update the source summary file at `wiki/sources/<slug>.md` using the Source Summary Format below. The slug is a lowercase, hyphenated version of the source title.
   c. **Map Concepts**: Identify all concepts in the source that meet the criteria above. Aim to extract 5–15 concepts per substantive source — if you find fewer than 5, re-read the source before proceeding. For each one:
      - **If `wiki/concepts/<concept-slug>.md` already exists**:
        1. **Sync Frontmatter**: Add the current source slug to the `sources: []` array in the YAML header (if not already present). Update the `updated: YYYY-MM-DD` field to today.
        2. **Integrate Content**: Append new precise facts, claims, or quotes to the `## Key details` section. Do not duplicate content already present.
        3. **Update Footer**: Add the source to the `## Sources` section at the bottom as `[[wiki/sources/<slug>]] — <specific claim this source contributes>`. Do not duplicate existing entries.
        4. **Refine Connections**: Add wikilinks to any newly relevant concepts in the `## Connections` section.
      - **If `wiki/concepts/<concept-slug>.md` does not exist**: Create the file at `wiki/concepts/<concept-slug>.md`. This is the only valid location for concept articles — never create concept files in `wiki/`, `wiki/sources/`, or any other subdirectory. Use the Concept Article Format below. Populate all sections. Log the source in both the YAML `sources:` field and the `## Sources` footer section.
   d. **Map People**: Identify all people and authors mentioned. For each one, create or update `wiki/people/<name-slug>.md`. The `wiki/people/` directory is the only valid location for people articles — never create them in `wiki/` root or any other subdirectory. Use the same frontmatter sync and footer update logic as concepts.
4. **Index Update**: Update `wiki/INDEX.md` with entries for every new or modified file — sources, concepts, and people. Do not leave any created or updated file out of the index.
5. **Validation**: After processing all sources, re-read every concept and people file that was modified in this run. Check:
   - Every source cited in the `## Sources` footer section is also present in the YAML `sources:` frontmatter array. If not, add it.
   - Every source listed in the YAML `sources:` frontmatter has a corresponding entry in the `## Sources` footer. If not, add it.
   - Auto-fix any mismatches silently — do not ask the user.
6. **Report**: Output a distillation report to the user: how many sources processed, how many new concept articles created, how many existing concept/people articles updated, and how many INDEX.md entries added.
