Job: bring the Kyrgyz (ky) edition of omarchy.org up to date with English. You are in a checkout of omacom/omarchy-site. This run is unattended: make sensible calls yourself and do not wait for answers.

Read the README's translation paragraph, scripts/translate-site.py and scripts/translate-news.py (how a translation is validated and saved), and compare src/i18n/messages/ky.json, src/i18n/ky/blocks.json and src/i18n/ky/news.json with another edition such as uz.

The jobs below come from `node scripts/check-translations.mjs --pending-site ky` and `--pending-news ky`:
- `kind: "messages"`: the English `source` is a key of src/i18n/messages/ky.json; its value is the Kyrgyz.
- `kind: "blocks"`: the English `source` HTML is a key of src/i18n/ky/blocks.json; its value is the Kyrgyz HTML, with the same tags, attributes, links and numbers.
- news jobs (`slug`, `sourceHash`): the English article is in src/data/news-posts.json. Write the Kyrgyz body HTML to src/i18n/ky/news/<slug>.html and set src/i18n/ky/news.json[<slug>] to {"title": <Kyrgyz title>, "sourceHash": <the job's sourceHash>}, exactly as translate-news.py's save_translation does. Keep the HTML structure, links, code and numbers.

Rules:
- Edit only src/i18n/messages/ky.json and src/i18n/ky/. Keep the files' existing formatting and key order conventions.
- When done, `node scripts/check-translations.mjs ky` must pass, and `--pending-site ky` / `--pending-news ky` must no longer list the jobs you did.
- Do not run git commands that write, and do not run npm install.

End with: the jobs you did, any you skipped and why, and any strings you were unsure about.

