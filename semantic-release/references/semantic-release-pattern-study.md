# Semantic release usage: intent-skill and brain-skill

Study of how semantic-release is used in sibling skill repos to replicate the pattern.

## ai-resource-spec

- **No semantic-release.** The repo is a specification (schema + docs + examples). No `.releaserc`, no release workflow, no `package.json` with release scripts.

## intent-skill and brain-skill (shared pattern)

Both repos use the same structure and tooling.

### Repo layout

- Repo name: `intent-skill` | `brain-skill`
- Skill content lives in a **subdirectory** whose name matches the skill `name` in frontmatter: `intent/` | `brain/`
- That subdirectory contains `SKILL.md` and any skill assets (templates, etc.). It is the **single asset** published by semantic-release.

### .releaserc.json

```json
{
  "branches": [
    "main",
    { "name": "rc", "prerelease": "rc" },
    { "name": "alpha", "prerelease": "alpha" },
    { "name": "beta", "prerelease": "beta" }
  ],
  "plugins": [
    ["@semantic-release/commit-analyzer", { "preset": "conventionalcommits" }],
    ["@semantic-release/release-notes-generator", { "preset": "conventionalcommits" }],
    [
      "@semantic-release/github",
      {
        "assets": [
          { "path": "<skill-dir>", "label": "<skill-dir>" }
        ]
      }
    ]
  ]
}
```

- **Branches:** `main` for stable releases; `rc`, `alpha`, `beta` for prereleases.
- **No @semantic-release/npm** — skills are not npm packages; only GitHub release assets are published.
- **Assets:** one entry: the directory containing the skill (`intent` or `brain`). That directory is zipped and attached to the GitHub release.

### .github/workflows/release.yml

1. **commitlint job**
   - Runs on push and pull_request to `main`, `rc`, `alpha`, `beta`.
   - Sets base ref: for PRs use `pull_request.base.sha`; for push use `event.before` or merge-base with `origin/main` / `origin/rc` or `HEAD~1`.
   - Runs `npx commitlint --from <base> --to <head>` to validate conventional commits in the range.

2. **release job**
   - Runs only on **push** to `main`, `rc`, `alpha`, or `beta` (not on PRs).
   - Depends on commitlint (so PRs must pass commitlint before merge).
   - Uses `cycjimmy/semantic-release-action@v4`.
   - Needs `contents: write` and `GITHUB_TOKEN` to create releases and upload assets.

### package.json

- `"private": true` — not published to npm.
- Scripts: `"semantic-release": "semantic-release"`, `"commitlint": "commitlint --edit"`, `"prepare": "husky"`.
- DevDependencies: `@commitlint/cli`, `@commitlint/config-conventional`, `conventional-changelog-conventionalcommits`, `husky`, `semantic-release`.

### commitlint.config.js

- Extends `@commitlint/config-conventional`.
- `header-max-length`: 100.
- `type-enum`: feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert.

### Husky

- `.husky/commit-msg` runs: `npx --no-install commitlint --edit "$1"` so every commit is checked locally.

### Conventional commits

Releases are driven by commit messages:

- `feat:` → minor release (or prerelease on rc/alpha/beta).
- `fix:` → patch.
- `BREAKING CHANGE:` or `feat!:` → major.
- docs, style, refactor, perf, test, build, ci, chore → no new release by default.

## Summary for a new skill repo

1. Create skill directory `<skill-name>/` with `SKILL.md` (and optional `scripts/`, `references/`, `assets/`).
2. Add `.releaserc.json` with branches and plugins (commit-analyzer, release-notes-generator, github with `assets: [{ path: "<skill-name>", label: "<skill-name>" }]`).
3. Add `.github/workflows/release.yml` with commitlint job and semantic-release job.
4. Add `package.json` (private, scripts, devDependencies), `commitlint.config.js`, and `.husky/commit-msg`.
5. Use conventional commits so semantic-release can determine versions and release notes.
