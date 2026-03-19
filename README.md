# semantic-release-skill

Agent Skill for setting up and using [semantic-release](https://github.com/semantic-release/semantic-release) with conventional commits. The skill content lives in the `semantic-release/` directory and is published as a GitHub release asset.

- **Skill spec:** [Agent Skills](https://agentskills.io/specification)
- **Conventions:** Conventional Commits, commitlint, GitHub Actions release workflow (same pattern as intent-skill and brain-skill)

After cloning, run `npm install` to install devDependencies and set up the commit-msg hook (husky + commitlint). Use conventional commit messages so semantic-release can version and create releases from pushes to `main` or prerelease branches (`rc`, `alpha`, `beta`).
