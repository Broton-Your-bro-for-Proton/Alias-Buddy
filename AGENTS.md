# Agent notes

- Language for code, comments, UI source texts, commits and docs: American English.
- The UI is translated into the store's 56 languages (`LOCALES` in `src/lib/i18n.js`). English is the key in `t("...")`; each language has `src/lib/locales/<code>.js` and `src/_locales/<code>/messages.json`. Every new UI text goes through `t()` or the page's static text and gets an entry in every catalog; `npm test` fails otherwise (`scripts/i18n-keys.mjs`, `test/i18n.test.js`). Stored values such as alias notes and identity labels stay English.
- No runtime dependencies. The add-on is plain ES modules loaded by Thunderbird directly.
- Decision logic goes into `src/lib/core.js` so `npm test` covers it without Thunderbird.

## Verified for real

A change counts as checked only when:

1. `npm test` passes.
2. `npm run test:e2e` passes against the current ESR, the newest release and the beta the cap covers (CI runs all three), and with `E2E_ATN=1` for the addons.thunderbird.net build without Experiment APIs. It sends through a fake SMTP server and checks what actually left Thunderbird (envelope sender, recipients, headers, body).
3. Every touched UI (popup, settings page, compose window) was looked at in screenshots from `E2E_SCREENSHOTS=<dir> npm run test:e2e`.
4. A change to the guard comes with a counter-check: the new e2e check fails when the guard is switched off.

The fake SimpleLogin API in `test/e2e/run.mjs` follows the real one in `docs/api.md` of simple-login/app. Real SimpleLogin behavior, for example the reply-phase checks, remains a manual check with a real account.

## README style

- Centered icon on top, title, bold tagline, one badge row (at most six).
- Every `##` heading starts with an emoji. Fixed ones: ✨ Features,
  📦 Installation, 🚀 Usage, ⚙️ Configuration, 🖼️ Screenshots,
  🩺 Troubleshooting, 💬 Support, 🙏 Credits, 📄 License. Other sections get
  a fitting emoji of their own, never one twice per file.
- Install path first, features as bullets, configuration as a table, one
  screenshot when there is a UI, GitHub alerts for warnings.
- The repository is private, so badges are static shields.io badges; keep
  their values (Thunderbird version, status) in sync with the manifest.

## Releases

- Releases are automatic. A merged change to `src/` reaches users through
  the next thunderbird-update run, which builds and tests a release
  candidate, and the agent run, which publishes it through `release.yml`.
  A version set in a PR above the latest release is kept; otherwise the
  patch version goes up.
- The full build updates from `updates.json` on `main` (the manifest's
  `update_url`); `npm run build` writes it. The addons.thunderbird.net build
  carries no `update_url` and is uploaded by hand.

## Upstream automation

| Upstream | Kind | Intake | Release |
|---|---|---|---|
| Thunderbird (product-details.mozilla.org) | Dependency (host application) | `.github/workflows/thunderbird-update.yml`, daily on Windows, candidate PR from `automation/release-<version>-<commit>` to `main` when a Thunderbird release or beta is above `strict_max_version` or `src/` differs from the latest release | Automatic through `.github/workflows/release.yml` |

- No gap for users: a candidate raises the cap to the highest major whose
  e2e suite passes, the beta's first. The beta comes about four weeks before
  its release, so a version is usually supported before it ships. A major
  whose beta or release fails stays above the cap, which disables the add-on
  there instead of letting a message leave with the real address, and a
  lowered cap stays lowered. Once a major is supported, the daily CI run on
  its later betas and its release is the guard: a failure there reaches the
  agent run.
- Protected features: everything the guard and the alias flow do is proven
  by `test/e2e/run.mjs`, run on the exact candidate against the current ESR,
  the newest release and the beta the cap covers, plus the
  addons.thunderbird.net build with `E2E_ATN=1`; `npm test` covers the pure
  logic.
- CI: `.github/workflows/ci.yml` runs the same on every PR and daily on
  `main`. Its `check` job is the required status check. A PR opened with the
  workflow token starts no workflow, so thunderbird-update and the agent
  start CI with `gh workflow run ci.yml --ref <branch>`; `release.yml` waits
  for it.
- A candidate PR changes only `src/manifest.json`, `package.json`,
  `updates.json` and the tested versions in `README.md`.
- Agent run: `.github/workflows/update-agent.yml`, daily, only when a
  candidate, a failed intake or CI run, an unreleased version or a
  Thunderbird release or beta above `strict_max_version` without a candidate
  waits. It repairs add-on code, merges its own fix PRs and releases only
  through `release.yml`.
- Recovery: run `release.yml` again with the same `pr` and `run_id`.
- Pause: repository variable `UPDATE_AGENT=false`.
- Releases made by this automation need no confirmation. Everything else
  that touches the release path does.
