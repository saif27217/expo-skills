# Verified command sequences (Expo SDK 58, Node 22)

## Scaffold
```bash
npm create expo@latest lab-app   # default template; --template empty is broken (bogus npm pkg)
# manual reset (what scripts/reset-project.js does):
rm -f src/app/explore.tsx src/global.css src/constants/theme.ts
rm -rf src/components src/hooks src/assets
# then rewrite src/app/_layout.tsx to ThemeProvider+StatusBar minimum
```

## Verify
```bash
npx tsc -p tsconfig.json --noEmit
npm test   # node --test --experimental-strip-types on src/utils/*.test.ts
```
tsconfig `exclude: ["src/**/*.test.ts"]` — TS6 resolves node:test types via the
package.json "types" field; without exclude the app build breaks.

## Serve
```bash
npx expo start --port 8081          # non-TTY: prints only "Waiting on http://localhost:8081"
# phone: ssh -N -L 8081:localhost:8081 sak@vps ; Expo Go Enter URL manually
# signed tour URL (anywhere):
EXPO_TOKEN=*** npx expo start --tunnel --port 8081
# URL printed: https://c-<account-slug>-<rand>.on.expo.app — verify:
curl -sL -A "Mozilla/5.0" "$URL" | head -c 400   # expect expo-reset HTML/bundle
```
Tunnel URL is ephemeral (dies when process exits / idle). Kill stale holder:
CommandError prints pid — `kill <pid>` before relaunch.

## Publish (EAS Update) — verified sequence
```bash
npm install eas-cli   # required; npx eas otherwise fails "could not determine executable"
git commit -am "..."  # clean tree required; commit HEAD must contain the fix
# 1. Access token: https://expo.dev/accounts/<acct>/settings/tokens, scope
#    "Manage projects and publish your updates". NEVER persist token values
#    in files/memory/chat — the secrets-redaction policy replaces stored copies
#    with a 3-char placeholder that fails "The bearer token is invalid"; the
#    user must re-supply it each time it is needed.
#    NEVER pass the token inline as an env assignment (`VAR=*** — this environment
#    redacts it to `***` before the process sees it; verified: len 3, EAS then
#    rejects with "The bearer token is invalid"). The user must publish from their
#    own machine or via `eas login`; hand off the exact command instead.
# 2. Verify auth WITHOUT echoing the token — and never trust a green `whoami`
#    without one more check: inline env assignment of the token is redacted to
#    literal `***` in this environment (verified: len 3, every model answers
#    "Invalid API Key"; EAS rejects the CLI's literal `***` as "bearer token is
#    invalid" even when the user's token is active). So: print whoami, and if
#    it says "The bearer token is invalid" with a freshly-pasted token, STOP —
#    do not retry or rotate blindly; the user must publish from their own side
#    (or via `eas login`). NEVER write the token to a file; never echo it.
EXPO_TOKEN=*** eas whoami   # expect "Accounts: • <acct> (Role: Developer)"
# 3. (first time only) put project on EAS:
EXPO_TOKEN=*** eas init --account drsaifbiochems-team --non-interactive
#    -> prints project URL + project UUID; writes app.json owner/id
# 4. Publish (v27 form; --channel is rejected; --environment is REQUIRED in
#    non-interactive mode; a missing --branch name is auto-created). RUN ON THE
#    USER'S MACHINE — the token never passes through this environment:
#    production channel (run on the user's side):
node node_modules/.bin/eas update -p android --environment production --branch production --message "..." --non-interactive
#    Expo Go channel (verified 2026-11-18 lab-app, created branch 'development'; user side):
node node_modules/.bin/eas update -p android --branch development --environment development --message "..." --non-interactive
# expo-cli warning "--non-interactive is not supported, use $CI=1" is harmless.
# Report from output: Update group ID, Android update ID, runtime version,
# Commit sha (MUST equal pushed HEAD sha), EAS Dashboard URL.
# Prove the branch moved (user side):
node node_modules/.bin/eas branch:list
# expect: Branch production | Group ID == printed group | fresh timestamp.
# env -i (with PATH/HOME re-exported) also works if shell env must be cleared. Phone: the
# installed production build picks the group up on next launch; an Expo Go
# session opened via dev-server URL is unaffected by eas updates.
# PITFALL: an eas update reaches ONLY clients tracking that branch. "Publish on
#    a fresh branch" leaves every device untouched (nobody tracks the new name),
#    so the user keeps seeing the old UI and reports the fix as "still there".
#    Diagnose with `eas branch:list` (the branch with the recent timestamp is
#    the one the client tracks: 'development' for Expo Go / dev-server installs,
#    'production' for standalone builds) and republish the same HEAD there. Prove
#    the move with `eas branch:view <branch>` head Message.
# PITFALL: a rejected UI redesign can damage neighbouring paths. To revert one
#    screen exactly: `git checkout <good-sha> -- src/app/<screen>.tsx`, then
#    re-add any helper the newer data layer dropped (e.g. vendorFor removed from
#    lab-search.ts) so the old imports still resolve. With bare `tsc --ignoreConfig`
#    a clean screen reports ONLY TS2307 alias errors + TS7006 implicit-any cascade.
```
Expo Go deep link: https://expo.dev/@drsaifbiochems-team/lab-app
CDN verify (multipart manifest, not JSON):
```bash
curl -s "https://u.expo.dev/<project-uuid>" \
  -H "expo-runtime-version: 1.0.0" -H "expo-channel-name: production" \
  -H "expo-platform: android" -H "Accept: multipart/mixed" | head -c 400
# expect: boundary + manifest JSON with launchAsset.url
```
Robot token limits: cannot set project icon (ProfileImageUploadSessionEntity 401 — cosmetic).
Iterating: edit → git commit → eas update again (runtime version bumps automatically
when code changes; SDK 58 uses expo runtime-version:query policy `SDK_VERSION`).

## Data pipeline: Google Sheet → committed JSON (new app, sheet-backed)
Read the source via Composio MCP (session first — reuse `session_id` on every later call):
- 1. `COMPOSIO_SEARCH_TOOLS` (queries: "read values from a Google Sheets spreadsheet range", generate_id) → returns session + tool plan. Use `GOOGLESHEETS_GET_SPREADSHEET_INFO` for title/sheet names, then `GOOGLESHEETS_BATCH_GET` with `ranges: ["<Sheet>!A1:Z200"]`. Rows past the last non-empty one come back empty — stop at first fully-empty range.
- 2. Snapshot raw rows to `scripts/sheet_dump.json` in the new repo (COMMITTED — it is the durable regeneration input; scratch dirs prune ~24h). The sheet itself is not a repo artifact.
- 3. Extractor (`scripts/extract_drugs.py`-style): parse dump → `src/data/<x>.json` + auto-generated TS constant module (`src/utils/<x>Data.ts`) so node --test and Metro both work without JSON import attributes; validation report committed alongside (exact-name dups, route variants kept distinct, empty cells, paediatric "not recommended" rows preserved verbatim — NEVER auto-merge or fill prose). Human reviews the report before final data is committed; keep route variants as separate records (route-aware ids).
- 4. node --test on the utils layer must stay green after every data change; tsc + npm test both pass before commit.
- In the app: in-app counts computed at runtime from the same dataset constant (never hardcoded); display full system strings, not split buckets.

## Dev-speed scaffolding from a sibling app (e.g. lab-app → drug-doses-app)
```bash
cp -r <sibling>/assets ./assets
python3  # copy package.json (rename + description), tsconfig.json verbatim; drop EAS owner/projectId
ln -s <sibling>/node_modules node_modules   # Metro + tsc + node --test work immediately
```
Symlink is a dev convenience ONLY — run `npm install` before any EAS deploy so the lockfile is real; never publish with a symlinked/missing node_modules. `.gitignore` the symlink (pattern `node_modules` without trailing slash — a trailing-slash pattern does NOT match the symlink itself).