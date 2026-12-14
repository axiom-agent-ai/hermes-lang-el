# hermes-lang-el — Ελληνικά (Greek) for Hermes Desktop

A complete Greek (Ελληνικά) language pack for the **Hermes Desktop** app. Once
installed and enabled, pick **Ελληνικά** under *Settings → Appearance →
Language* and the whole desktop UI switches to Greek — every pane, dialog,
settings page, palette entry and status-bar label.

## What it covers

- **Desktop** — 7,456 of 7,480 keys of the Hermes v1.0.3 catalog (settings, composer, sidebar, redesigned shell, skills, messaging, profiles, cron, onboarding, updates, dialogs and toasts).
- **TUI** — 1,465 of 1,465 keys (`locales/el.tui.yaml`).
- **Core CLI / gateway** — 3,577 of 3,586 keys: slash descriptions, CLI, gateway replies, platform text and tips.

Anything the pack leaves out falls back to English per key, never to a broken UI.

## Deliberately omitted keys (fall back to English)

Some keys are left out because they cannot be written correctly as one static string: array-valued entries, the `approval.*inputs` keyword lists (they must match typed input), and strings whose English text branches on a count, a flag or an empty value (e.g. `freePlanLimit.body`, `notifications.voice.subscriptionRefused`, `redesign.agentOverview.bulkDone`). The earlier list for v0.23.5:

A pack string is static text, so a key that cannot be written correctly in one
form is left out instead of shipping a broken sentence:

- Array-valued or object-returning keys the YAML format cannot express:
  `composer.followUpPlaceholders`, `composer.newSessionPlaceholders`,
  `settings.backup.keeps`, `settings.backup.replaces`, `intro.custom`,
  `sidebar.projects.branchOff`.
- Strings whose English text changes shape when an optional value is empty
  (a dangling colon or an empty commit hash would result):
  `cron.control.lastCancelled`, `promptNotices.desktopCommands.restored`,
  `settings.plugins.installModal.partialInstall`,
  `settings.plugins.installModal.reviewedPin`,
  `settings.plugins.installModal.sourceMoved`,
  `shell.statusbar.planUsageTitle`.

## Translation conventions

- Technical terms stay in English, per the Hermes desktop convention:
  *plugin, skill, gateway, provider, endpoint, webhook, OAuth, token, MCP,
  hook, middleware, cron, worktree, manifest, toolset, SDK, SSH, TTS/STT, LLM,
  JSON, YAML, git, commit, branch, repo, PR, CI/CD, WAL, PII, OIDC, VRAM*.
- Function-formatted strings use positional placeholders (`{0}`, `{1}`) in
  argument order, e.g. `Αναζήτηση {0} εφαρμογών`.
- Consistent glossary across all sections: *Cancel = Ακύρωση, Save =
  Αποθήκευση, Delete = Διαγραφή, Settings = Ρυθμίσεις, Session = Συνεδρία,
  Profile = Προφίλ, Model = Μοντέλο, Connect = Σύνδεση, Error = Σφάλμα*.

## Install

```bash
hermes plugins install axiom-agent-ai/hermes-lang-el
hermes plugins enable hermes-lang-el
hermes config set display.language el
```

Then in the Desktop app: **Settings → Appearance → Language → Ελληνικά**.

## Update policy

This plugin contains no self-updating code. Updates ship as new commits to
this repository; the catalog pin moves via a SHA-bump PR here, and installed
copies update with `hermes plugins update hermes-lang-el`.

## Disclosure

- No network calls beyond the Hermes gateway's own `i18n.catalog` delivery.
- No reads outside the plugin's own data.
- No shell commands, no background processes, no stored credentials.
- The pack is pure translation data plus a no-op Desktop entrypoint.

## License

MIT
