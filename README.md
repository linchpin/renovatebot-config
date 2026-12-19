<table width="100%">
	<tr>
		<td align="left" width="70%">
			<strong>Linchpin Renovate Config</strong><br />
			The shared Renovate (Mend) presets used across the WordPress projects Linchpin builds and maintains. One source of truth for dependency grouping, commit prefixes and package routing.
		</td>
		<td align="center" width="30%">
			<a href="https://docs.renovatebot.com/config-presets/"><img src="https://img.shields.io/badge/Renovate-presets-1A1F6C?logo=renovate&logoColor=fff" alt="Renovate presets" /></a>
			<a href="https://github.com/linchpin/renovatebot-config"><img src="https://img.shields.io/badge/Maintained%3F-yes-green.svg" alt="Maintained: yes" /></a>
		</td>
	</tr>
	<tr>
		<td>
			A <strong><a href="https://linchpin.com">Linchpin</a></strong> preset · <em>Actively maintained</em>
		</td>
		<td align="center" width="30%">
			<img src="https://assets.linchpin.com/linchpin-logo-primary.svg" width="100" alt="Linchpin" />
		</td>
	</tr>
</table>

## Available presets

This repository hosts two base presets and two add-ons. Extend **one** base preset —
`automerge` already pulls in everything from `default`, so extending both is redundant — and
optionally **one** add-on **after** it: rolling maintenance or the maintenance window, never both.

| Preset | Extend with | File | Use when |
| --- | --- | --- | --- |
| Default | `github>linchpin/renovatebot-config` | [`default.json`](default.json) | Every update waits for a human to merge it |
| Automerge | `github>linchpin/renovatebot-config:automerge` | [`automerge.json`](automerge.json) | Non-major updates should merge themselves |
| Maintenance window *(add-on)* | `github>linchpin/renovatebot-config:maintenance-window` | [`maintenance-window.json`](maintenance-window.json) | Non-majors should batch into one monthly window and majors get their own PRs. **Opt-in**; see below |
| Rolling maintenance *(add-on)* | `github>linchpin/renovatebot-config:rolling-maintenance` | [`rolling-maintenance.json`](rolling-maintenance.json) | Non-majors go to one permanent `maintenance` branch that Sisyphus tests nightly and promotes by snapshot PR. Replaces the window. **Opt-in**; see [Rolling maintenance](#rolling-maintenance) |

`automerge.json` extends `github>linchpin/renovatebot-config` and changes **only** the automerge
behaviour. Grouping, commit prefixes, labels and package routing are defined once in
`default.json` and inherited, so the two presets can never drift apart.

### Usage

A project's own `renovate.json` extends the preset and adds only what is specific to that
project — credentials, ignored paths, and local overrides:

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "config:recommended",
    "github>linchpin/renovatebot-config:automerge"
  ],
  "ignoreTests": true,
  "rebaseWhen": "conflicted",
  "rangeStrategy": "bump",
  "hostRules": [
    {
      "hostType": "packagist",
      "matchHost": "packagist.linchpin.com",
      "authType": "Basic",
      "username": "{{ secrets.SATISPRESS_USER }}",
      "password": "{{ secrets.SATISPRESS_PASSWORD }}"
    }
  ]
}
```

> [!IMPORTANT]
> For the `automerge` preset to actually merge anything, the consuming repository must allow it:
> **Repo → Settings → General → "Allow auto-merge"**. Without that setting Renovate opens the
> PRs and they sit there waiting.

### Maintenance window (hybrid routing)

The base presets route **every** update into the monthly `maintenance/YYYY-MM` window, majors
included. One breaking major then strands the whole batch, and a window left unmerged collects
a copy of every update. The add-on splits the traffic:

| Update | Raised against | Merged by |
| --- | --- | --- |
| Minor, patch, pin, digest, lock-file maintenance | The `maintenance/YYYY-MM` window | Automerge into the window, then one review of the window PR |
| Major | The default branch, one PR each | A human, after reading the changelog |

It is **routing only** and deliberately extends nothing: extending `default` from inside it
would re-apply the default rules (every group `automerge: false`) after `automerge`'s, and
silently switch automerge off. List it last:

```json
{
  "extends": [
    "config:recommended",
    "github>linchpin/renovatebot-config:automerge",
    "github>linchpin/renovatebot-config:maintenance-window"
  ]
}
```

What the consuming repository needs for it to work:

- **No `baseBranchPatterns` (or `baseBranches`) of its own.** A repo-level value replaces the
  preset's, and the routing is lost.
- **Exactly one open window.** Renovate raises updates against every branch the pattern
  matches, so an unmerged older window collects its own copy of each non-major. Merge a window
  before the next one fills, or collapse to one — the `maintenance-window` skill in
  [`linchpin/skills`](https://github.com/linchpin/skills) owns that procedure.
- **Something to open and merge windows** — the `maintenance.yml` and `auto-merge-maintenance.yml`
  callers from [`linchpin/actions`](https://github.com/linchpin/actions), or the `automerge`
  preset with `ignoreTests: true` where no checks run on PRs into the window.
- **A merge method that keeps one commit per group** — merge commits, or rebase merges. A
  squash collapses the month into one commit, and release-please drops it from the changelog.

**Linchpin's own packages skip the window.** Anything Linchpin publishes (discovery,
linchpin-blocks, hive, mantle, psst, the docs plugins, docspress-blocks, coding-standards and
`@linchpinagency/*`) goes straight to the default branch, because each release was already
reviewed in its own repository. The list lives in [`maintenance-window.json`](maintenance-window.json)
and is explicit, since `linchpin/**` also covers third-party plugins mirrored on
packagist.linchpin.com, which stay in the window. Add a Linchpin package there the first time a
repository consumes it.

Security fixes are raised per base branch like any other update, and the window's
`enabled: false` rules apply to them too: Renovate raises a fix for a dependency a `packageRules`
entry disables only when `vulnerabilityAlerts.enabled` is `true`, which these presets do not set.
A non-major security fix therefore lands in the window, not on the default branch. See
[Security fixes](#security-fixes).

### Rolling maintenance

The rolling add-on replaces the monthly window with one permanent `maintenance` branch.
linchpin/actions `rolling-maintenance.yml` keeps it level with the default branch and merges
green updates into it; Sisyphus on packagist.linchpin.com copies production to dev each night,
deploys `maintenance` there and tests it; a passing night becomes a snapshot PR a person merges.
`bin/convert-repo` in [`linchpin/actions`](https://github.com/linchpin/actions) moves a
repository onto it.

```json
{
  "extends": [
    "config:recommended",
    "github>linchpin/renovatebot-config",
    "github>linchpin/renovatebot-config:rolling-maintenance"
  ]
}
```

- **No `baseBranchPatterns` of its own**, as with the window, and no maintenance-window add-on.
- **Non-majors and lock-file maintenance** go to `maintenance` only, labelled `automerge-safe`,
  which the rolling job merges once green. PHPStan never carries the label, so it waits for a
  person's approval, as does every major Renovate raises there.
- **Third-party majors** are their own PRs against the default branch.
- **Linchpin's dev tools and libraries** (coding-standards, docspress-blocks,
  `@linchpinagency/*`) go to `maintenance`, majors included, so the two branches never both move
  `composer.json`.
- **Linchpin's own plugins** go to the default branch. Where Linchpin Governing raises them
  instead, disable exactly the packages it watches in a rule after the preset, as linchpin.com does.

The former `github>linchpin/renovatebot-automerge-config` repository is **deprecated** and now
forwards to `github>linchpin/renovatebot-config:automerge`. Point new and existing projects at
the preset above.

## Security fixes

Renovate applies security fixes; Dependabot only reports them. Keep Dependabot **alerts** on —
they are the feed `vulnerabilityAlerts` reads — and switch off Dependabot **security updates**,
the PR opener, on every repository that uses these presets. A Dependabot security update edits
only the lock file, which lock-file maintenance already rewrites, so it lands stale and fights
Renovate:

```bash
gh api -X DELETE repos/linchpin/<repo>/automated-security-fixes   # alerts unaffected
```

Where a fix lands depends on where the vulnerable package is named:

| The vulnerable package is | Renovate's fix |
| --- | --- |
| A direct dependency | Bumps its range in `package.json` or `composer.json` |
| Transitive, and an `overrides` entry names it | Bumps the override value. This is the only update Renovate raises for an override |
| Transitive, with no override | Nothing. Renovate only updates what a manifest names. Add a scoped override that names the parent bringing it in — even when lock-file maintenance would reach the fix, because a lock-file-only fix leaves the manifest admitting the vulnerable version. From then on Renovate moves the override only for a later advisory. The [`security-updates`](https://github.com/linchpin/skills/tree/main/skills/security-updates) skill in `linchpin/skills` has the recipe and when an override comes out |

`vulnerabilityAlerts.rangeStrategy` is `bump` because Renovate's own default for security fixes
is `update-lockfile`: a fix inside the current range would change only the lock file and leave
the override, or the direct range, still admitting the vulnerable version.

One blind spot: Renovate reads an override's locked version only from the top-level
`node_modules/<name>` lock entry. When npm nests the overridden copy under its parent (because
another copy of the same package sits at the top level), Renovate assumes the newest version the
override's range allows, so it raises nothing for a fix that range already admits. Lock-file
maintenance would eventually resolve a safe version, but that is the lock-file-only fix the
standard rejects: raise the override's floor to the patched version by hand. The Dependabot
alert stays open until someone does.

Security fixes skip schedules and PR limits, but not base branches. The default preset targets
only `maintenance/*`, so a repository with no open window gets no fixes at all. The
`maintenance-window` add-on does not change that for non-major fixes, which it keeps off the
default branch. A repository that should get fixes without a window sets
`"baseBranchPatterns": ["$default"]` of its own.

Renovate raises an override only for a security fix. An override is a security floor, not a
dependency to keep current, so routine updates to `overrides` entries are switched off
(`enabled: false` on `depType: overrides`). An in-range update would change only the lock file,
and a newer release is no reason to move a floor. What an override needs instead is a periodic
check that its parent still admits the vulnerable version, and removal once it doesn't.
Lock-file maintenance still refreshes overridden packages along with everything else, inside
each override's range.

Security fixes still get through because `vulnerabilityAlerts.enabled` is `true`. Renovate
applies `vulnerabilityAlerts` to the vulnerable dependency as `force`, which re-enables a
disabled one. Renovate's own `security:only-security-updates` preset works the same way. A
side effect: a dependency a repository switches off with its own `enabled: false` rule also
gets security fixes.

Each override fix is its own `[SECURITY]` PR labelled `overrides`, and none automerges, in the
`automerge` preset too. An override forces a package past the range its parent asked for, so
each bump earns a look at whether the parent still works.

## Commit prefixes

Every prefix these presets emit is a valid [`@linchpinagency/commitlint-config`](https://github.com/linchpin/commitlint-config)
type and scope, and maps to a changelog section in
[`@linchpinagency/release-please-config`](https://github.com/linchpin/release-please-config):

| Header | Covers | Changelog section |
| --- | --- | --- |
| `update(wp-plugin): Update Plugins from wordpress.org` | Public plugins via `wp-packages` or `wpackagist` | Changes to Existing Features 💅 |
| `update(wp-plugin): Update Plugins from Packagist` | Plugins from `packagist.linchpin.com` | Changes to Existing Features 💅 |
| `update(wp-theme): Update Themes from wordpress.org` | Public themes via `wp-packages` or `wpackagist` | Changes to Existing Features 💅 |
| `update(wp-theme): Update Themes from Packagist` | Themes from `packagist.linchpin.com` | Changes to Existing Features 💅 |
| `build(npm)` | npm packages inside custom themes and plugins | *hidden* |
| `build(composer)` | Composer packages inside custom themes and plugins | *hidden* |
| `build(deps)` | Project-level build and platform dependencies | *hidden* |

`wp-plugin` and `wp-theme` are **scopes**, not types. The type says what happened — `update` for a
bump — and the scope says what it happened to. `Update`/`Add` is Renovate's own action word, and a
package's registry travels in the header topic as `from wordpress.org` or `from Packagist`.

release-please groups changelog sections strictly by commit type — `changelog-sections[].type` is the
only key its schema offers, there is no scope key — so WordPress updates share the section `update`
maps to rather than getting one of their own. The scope renders as the bold prefix on each bullet,
which is what keeps plugin and theme lines apart inside it, and the source stays visible in the text:

```markdown
### Changes to Existing Features 💅

* **wp-plugin:** Update Plugins from wordpress.org
* **wp-plugin:** Update Plugins from Packagist
* **wp-theme:** Update Themes from wordpress.org
```

`commitBody` carries the same `type(scope):` prefix as its rule's header. release-please parses those body lines
into their own changelog bullets, so a body labelled with a different type scatters one grouped
update across two sections.

Each body line names the package and its version change as `old => new`:

```
build(npm): @wordpress/block-editor 12.26.0 => 13.0.0
update(wp-plugin): plugin/akismet 5.2 => 5.3
```

The old version and the arrow are conditional. Renovate leaves `currentValue` empty for a pin, a
digest, or a newly added dependency, and a line reading `akismet  => 5.3` looks like a template
bug rather than an update — so those render as just `akismet 5.3`. Keeping the line short matters:
`body-max-line-length` is inherited from `config-conventional` at **error** level, capping every
body line at 100 characters.

Changing a prefix here means changing the type list in `commitlint-config` and the section list in
`release-please-config` — the latter's test suite asserts the two lists are identical, so a
mismatch fails CI rather than silently dropping commits from a changelog.

## Goals of this configuration file

### General Config
- With the `maintenance-window` add-on: non-majors batch into the window, majors get their own PRs against the default branch
- With the `maintenance-window` add-on: Linchpin's own packages skip the window and go straight to the default branch
- Group all pull requests into a `maintenance/MM-YYYY` named branch

### Project Build Config

#### npm
- Group all [minor, patch, bump] **build** related `npm` packages into a single grouped pull request
- Create individual [major] **build** related `npm` packages into single pull requests

#### composer 
- Group all [minor, patch, bump] **build** related `composer` packages into a single grouped pull request
- Create individual [major] **build** related `composer` packages into single pull requests

### wordpress.org, wp-packages, wpackagist, packagist.linchpin.com maintenance config

> Public wordpress.org plugins and themes may be sourced from either
> [wp-packages](https://wp-packages.org) (`wp-plugin/*`, `wp-theme/*`) or the older
> [wpackagist](https://wpackagist.org) (`wpackagist-plugin/*`, `wpackagist-theme/*`).
> Both vendor prefixes are routed identically, so a project can migrate between them
> without changing its Renovate config.

#### WordPress Plugins
- Group all [minor, patch, bump] **plugin** updates from `wp-packages` or `wpackagist` (wordpress.org) and `packagist.linchpin.com` into a single pull request
- Create individual pull requests for any [major] **plugin** updates from `wp-packages` or `wpackagist` (wordpress.org) and `packagist.linchpin.com` reviewed by a human before merging

#### WordPress Themes
- Group all [minor, patch, bump] **theme** updates from `wp-packages` or `wpackagist` (wordpress.org) into a single pull request, headed `Update Themes from wordpress.org`
- Group all [minor, patch, bump] **theme** updates from `packagist.linchpin.com` into a single pull request, headed `Update Themes from Packagist`
- Create individual pull requests for any [major] **theme** updates from either source, reviewed by a human before merging

Themes are split by source so each group can carry an honest `from wordpress.org` or `from Packagist` header. Note that
`linchpin/**` matches Linchpin themes as well as plugins, so the plugin rules exclude
`!linchpin/**theme` — without that exclusion the plugin rules sit later in `packageRules` and would
win, routing Linchpin themes into the plugin group.

### Linchpin Built Custom WordPress Plugins

#### npm
- Group all [minor, patch, bump] **plugin** related `npm` packages into a single grouped pull request
- Create individual [major] **plugin** related `npm` packages into a single group pull request

#### composer
- Group all [minor, patch, bump] **plugin** related `composer` packages into a single grouped pull request
- Create individual [major] **plugin** related `composer` packages into a single group pull request

### Linchpin Built Custom WordPress Themes 
#### npm
- Group all [minor, patch, bump] **theme** related `npm` packages into a single grouped pull request
- Create individual [major] **theme** related `npm` packages into a single group pull request

#### composer
- Group all [minor, patch, bump] **theme** related `composer` packages into a single grouped pull request
- Create individual [major] **theme** related `composer` packages into a single group pull request

## Changing a preset

Both presets are consumed live off `main` by every project that extends them, so a merge here
reaches all of them on Renovate's next run. There is no version pinning.

- Keep grouping, prefixes and routing in `default.json`. `automerge.json` should only ever
  contain automerge behaviour.
- Renovate resolves `github>owner/repo` to `default.json` and `github>owner/repo:name` to
  `name.json` at the repo root, so renaming a file changes the public preset name — and breaks
  every project still extending the old one.

Every pull request runs
[`validate-renovate-presets.yml`](.github/workflows/validate-renovate-presets.yml), which checks:

| Check | Catches |
| --- | --- |
| `jq empty` on each file | Trailing commas and malformed JSON. Renovate's own validator parses JSON5 and accepts these |
| `renovate-config-validator --no-global` | Unknown options, wrong types, invalid `matchPackageNames` patterns |
| Preset resolution via the GitHub API | A moved, renamed or typo'd `extends` reference. The validator does not fetch remote presets, so these otherwise fail only at runtime |
| `--strict` migration report | Deprecated options Renovate still auto-migrates. **Non-blocking** — reported, not enforced |

There are currently two pending migrations in `default.json`, both auto-migrated by Renovate at
runtime: `lockFileMaintenance.rebaseStalePrs` → `rebaseWhen`, and `baseBranches` →
`baseBranchPatterns`.

![Linchpin an award winning digital agency building immersive, high performing web experiences](https://assets.linchpin.com/github/linchpin-github-repo-banner.jpg)
