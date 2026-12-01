Job: finish a merge. This checkout is the Kyrgyz pull request branch `add-kyrgyz`, and upstream has just been merged into it; the files listed below still hold conflict markers. This run is unattended: make sensible calls yourself and do not wait for answers.

The pull request adds Kyrgyz (`ky`, Кыргызча): its catalogs and manual, its registry entries, the language counts in the docs and manual, and a `"community": true` flag that keeps Kyrgyz out of the Muse translation sync. Upstream's side is everyone else's work since the branch last caught up.

For each conflicted file:
- Find out which side really changed each conflicting line by comparing both with the merge base: `git show :1:<file>` is the base, `:2:<file>` the pull request, `:3:<file>` upstream. A line the pull request left as it was in the base is not a pull request change: take upstream's version of it whole.
- Write the result a person merging by hand would: every upstream change kept, and only the pull request's own changes re-applied on top of it.
- Where the conflict is a count (languages, translations), recount from the registry (`default/i18n/locales.json` or `src/i18n/locales.json`) rather than picking a side.
- Remove every conflict marker. Keep the file's formatting.

Rules:
- Edit only the conflicted files listed below. Do not stage, commit or run any other git command that writes; the caller checks your result, runs the tests and commits.
- If a conflict cannot be resolved with confidence, leave that file's markers in place and say why; the merge is then left for a person.

End with: each file and what you kept from each side.

