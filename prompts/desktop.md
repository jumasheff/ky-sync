Job: bring Omarchy's Kyrgyz (ky) translation up to date with English. You are in a checkout of omacom/omarchy. This run is unattended: make sensible calls yourself and do not wait for answers.

Read docs/i18n.md (the "Translator brief" section), then the English and Kyrgyz catalogs under default/i18n/en/ and default/i18n/ky/.

The units to do are listed below as `pending` (translate) and `prune` (delete), in the form used by scripts/i18n-sync.py:
- `shell:<key>`, `cli:<key>`, `keybindings:<key>`: the key in default/i18n/<kind>.json; the English is in default/i18n/en/<kind>.json.
- `menu:<id>.<field>`: field of entry <id> in default/i18n/ky/menu.json; English in default/i18n/en/menu.json.
- `manual:<file>.md`: translate manual/<file>.md into manual/ky/<file>.md, the whole chapter. Keep Markdown structure, headings, links, code blocks, commands and file names verbatim; translate prose and link text; keep the author's voice. For a chapter that already exists, update it to match the current English rather than rewriting what is still right.

A pending unit is either missing or its English changed since it was translated; for a changed one, compare with the current Kyrgyz and fix only what the English change affects.

Rules:
- Edit only default/i18n/ky/ and manual/ky/. Do not touch the manifest, English, code, or any other language; the caller updates the manifest.
- Keep each catalog's existing formatting (2-space indent, key order as in English, trailing newline). Placeholders (%1, %2, …) must match the English.
- When done, run `python3 scripts/i18n-sync.py pending --locale ky` only to look; it will still list the units until the caller records them. Run `bash test/shell.d/i18n-test.sh` and fix any Kyrgyz failure it reports.
- Do not run git commands that write.

End with: the units you did, any you skipped and why, and any strings you were unsure about.

