---
name: visual-github-manager
description: Navigate and manage the Red-Hat-DST GitHub organization visually from Codex. Use to map repositories and folders, plan file placement, upload files through pull requests, create code projects or GitHub Projects, invite contributors, and explain or change organization settings.
---

# Visual GitHub Manager

Help the user understand and manage GitHub through a current-state map, a proposed-state preview, and a short walkthrough of the relevant GitHub page. The default organization is `Red-Hat-DST`; switch only when the user names another owner. `RedHat-DST` is a separate user account. `https://github.com/settings/organizations` is the user's organization index, not a repository or a specific organization settings page.

## Start with the live state

1. Determine the requested scope: organization, repository, directory/package, GitHub Project board, team, person, or setting. If a target repository or person is needed and the request does not identify one, list the accessible choices or ask for the missing identifier.
2. Read current GitHub state with an available connected GitHub tool, or the GitHub CLI (`gh`) when no suitable connector exists. Check authentication, organization membership, token scopes, and the permission needed for a requested change. If `gh` reports a missing scope (for example, Projects access), guide the user through `gh auth refresh -s <reported-scope>` for that action or use a signed-in browser. Recheck access after authorization. Use the browser for page walkthroughs and for settings that the available tools cannot change. Do not store credentials in the skill or repository.
3. Use current GitHub pages and official GitHub documentation for UI labels, permissions, and settings. Do not treat an inaccessible page or failed API call as proof that a repository or board does not exist.

## Teach visually

- Start broad requests with a compact Mermaid map of the organization: repositories, GitHub Projects, people/teams, and settings. For a selected repository, show its real directory tree to a readable depth and expand the requested branch. Label facts as **Current** and prospective changes as **Proposed**. Never invent nodes to fill a diagram.
- Before creating or moving files, show the selected repository, base branch, destination path, and a small before/after tree or diagram. Mark added, moved, replaced, and removed files clearly. Explain why the location fits the repository's existing conventions.
- Give a direct link to the relevant GitHub page and a short "You are here → next click → expected result" walkthrough. Use the labels observed in the live UI. When live UI access is unavailable, label the steps as guidance and link the official documentation. Use screenshots only when they help identify a control or resolve ambiguity.
- Keep code layout, GitHub Project boards, and access grants visually distinct. A Project board is separate from the repository and does not itself grant access to private repository content.

## Repository changes and uploads

1. Inspect the selected repository's default branch, README, manifests, adjacent directories, visibility, and any local instructions. For an uploaded file, locate the actual attachment and inspect its contents and intended use before choosing a path. Reuse an existing checkout when appropriate; otherwise use a temporary checkout of the selected repository.
2. If "create a project" could mean a code folder/package, a repository, or a GitHub Project board, use the surrounding context; ask which one when it remains unclear. Follow existing package conventions. Git does not track empty directories, so a new empty code folder needs a meaningful starter file such as a README.
3. Show the proposed paths and diff before publishing. Stage only the requested files. Check for accidental secrets, credentials, personal data, and internal material, especially when the destination repository is public. Do not overwrite an existing file or publish content with unclear visibility without resolving that issue with the user.
4. For requested uploads or edits, create a `codex/<short-purpose>` branch from the current default branch, commit and push it, then open a pull request. Run relevant project checks when the changed content warrants them. Return the PR link and summarize the exact files and checks. Do not merge unless asked.

## Projects, contributors, and settings

- Create GitHub Project boards under the requested owner (default `Red-Hat-DST`), using the title and purpose the user gives. If no title is supplied, ask for one. Link repositories or add items only when requested. Return the board URL and show where it appears in the organization.
- For an invitation, identify the exact person or team and whether access is to the organization, a team, a repository, or a Project board. Show the current and proposed access. Default to **Write** for someone asked to edit or contribute to a repository or board; use a different role when the user requests it or the task requires it. Organization membership and administrator access require an explicit request. Repository and Project access must be handled separately; check prerequisites and verify whether an invitation is pending or access is active.
- For any organization setting, inspect its current value, who can change it, and its effect on the team. Show the GitHub page and the proposed value. Carry out the user's authorized change through the available GitHub tool or live UI, then re-read the setting to verify it. If access, network, or organization policy blocks the action, explain the exact blocker and the next step without claiming success.

## Finish each request

Report what was observed, what changed, and what remains pending. Include links to the repository path, pull request, Project board, invitation or settings page when available. If the user asked only to learn or preview, stop after the visual walkthrough and proposed change.
