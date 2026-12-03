# DTS AI Skills

Codex skills for navigating and managing the Red-Hat-DST GitHub organization. This repository is public so teammates can open it in Codex and use the skills in `.agents/skills/`.

## Visual GitHub Manager

Open this repository in Codex and ask for `$visual-github-manager`. The skill maps repositories and folders in chat, shows where new files would go, and gives links and visual walkthroughs for the relevant GitHub pages. When asked to make a change, it can upload files through a branch and pull request, create code folders or GitHub Project boards, and manage contributor access and organization settings within your GitHub permissions.

Example requests:

- `$visual-github-manager show me the Red-Hat-DST repositories and where a new package should go`
- `$visual-github-manager put my attached files in the right folder of Red-Hat-DST/REPO and open a pull request`
- `$visual-github-manager create a GitHub Project board for our next release`
- `$visual-github-manager show me how to invite a teammate to edit Red-Hat-DST/REPO, then do it`
- `$visual-github-manager explain this organization setting and help me change it`

Sign in to GitHub when prompted. Actions require the corresponding organization, repository, or Project permission; GitHub may ask for an additional token scope for Projects or administration. Review files before asking the skill to publish them to a public repository.
