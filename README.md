# ky-sync

Keeps the Kyrgyz translation of Omarchy and omarchy.org up to date without Muse.

Every morning at 06:00 Bishkek time, `.github/workflows/ky-sync.yml` checks what changed in English in omacom/omarchy and omacom/omarchy-site since Kyrgyz was last translated. Claude Code translates it, following `prompts/` and the Kyrgyz style in `prompts/style.md`. The result is pushed to the forks as `ky-sync/desktop` and `ky-sync/site`, and the "Kyrgyz sync" issue gets a comment with links. Nothing reaches a pull request until it has been reviewed.

Until Kyrgyz is merged upstream, each run works on upstream's tip with the open `add-kyrgyz` branch merged in.

## Secrets

- `CLAUDE_CODE_OAUTH_TOKEN` (from `claude setup-token`, uses a Claude subscription) or `ANTHROPIC_API_KEY`: what Claude Code signs in with. Set one.
- `KY_SYNC_PUSH_TOKEN`: a fine-grained token with Contents read and write on `jumasheff/omarchy` and `jumasheff/omarchy-site` only.

## By hand

Actions > Kyrgyz sync > Run workflow runs it now, optionally for one target or as a dry run. The script also runs locally: `./ky-sync --dry-run`, with clones in `~/Projects`.
