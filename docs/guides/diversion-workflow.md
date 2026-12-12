🌌 Diversion Version Control Guidelines

<div class="handbook-hero">   <span class="handbook-eyebrow">STARLIGHT STUDIOS · STUDIO HANDBOOK</span>   <p class="handbook-hero-title">Our rules for branching, collaboration, reviewing and merging game development work.</p> </div>

<div class="handbook-lead" markdown>

This document establishes how Starlight Studios uses Diversion to manage the game's source files and collaborate safely.

All team members are expected to follow these guidelines. They help us maintain a stable project, keep development organised and avoid conflicts when multiple people work on the same assets.

</div>

<div class="handbook-callout" markdown>

IMPORTANT — THESE RULES ARE MANDATORY

All development work must follow this workflow. Changes that do not meet these requirements may be rejected during review and must be corrected before they can be merged.

</div>

<div class="handbook-section" markdown>

## 🌠 01 — Branch Structure

Starlight Studios uses two permanent branches: `Main` and `Dev`.

Each branch has a specific purpose and must be kept separate.

</div>

<div class="handbook-table" markdown>

| Branch | Purpose |
|---|---|
| `Main` | The stable, release-ready version of the game. |
| `Dev` | The shared development branch where approved features, fixes and content are integrated. |

</div>

### Branch hierarchy

All normal development branches must originate from the latest `Dev` branch.

```text
Main
 └── Dev
      ├── feature/player-movement
      ├── feature/combat-system
      ├── fix/interaction-bug
      └── content/forest-environment
```

**Main branch rules**
- `Main` must always represent a stable, release-ready version.
- Only the Studio Lead may merge into `Main`.
- Development branches must never be merged directly into `Main`.
- Releases are merged from `Dev` into `Main` following an approved release review.

**Dev branch rules**
- `Dev` is the starting point for normal development.
- All completed development work must be reviewed before being merged into `Dev`.
- Only the Studio Lead and Technical Lead may perform merges into `Dev`.
- The Technical Lead requires explicit approval from the Studio Lead before merging.

**Direct commits to `Main` or `Dev` are not permitted.**

<div class="handbook-section" markdown>

## 🪐 02 — Development Branches

Every meaningful, independent development task must have its own branch.

Small changes may be grouped together when they are directly related to the same task or purpose. Unrelated work must never be bundled into one branch simply to reduce the number of branches.

### Branch naming format

All development branches must follow:

```text
BranchType/short-description
```

Use lowercase letters and kebab-case for descriptions. Do not use spaces, underscores or unnecessary special characters.

### Accepted branch types

| Type | Purpose | Example |
|---|---|---|
| `feature/` | New gameplay features or functionality | `feature/player-movement` |
| `fix/` | Bug fixes and corrections | `fix/interaction-bug` |
| `content/` | New or modified game content | `content/forest-environment` |
| `refactor/` | Restructuring existing systems | `refactor/player-controller` |
| `docs/` | Documentation changes | `docs/combat-design` |
| `chore/` | Maintenance and configuration | `chore/project-settings` |
| `test/` | Testing additions or modifications | `test/combat-system` |

### Branch creation rules

1. Always start from the latest version of `Dev`.
2. Make sure your workspace is synchronised before creating the branch.
3. Choose the appropriate branch type.
4. Give the branch a short, descriptive name.
5. Keep the branch focused on its intended task.
6. Delete the branch after its changes have been successfully merged.

### Creating a branch in Diversion

1. Open the correct project and repository in Diversion.
2. Switch to `Dev`.
3. Synchronise your workspace to the latest version.
4. Open the branch menu and choose to create a new branch.
5. Enter the branch name using the required format.
6. Confirm that the new branch is based on `Dev`.

Diversion should switch your workspace to the newly created branch.

<div class="handbook-callout handbook-callout--warning" markdown>

**Before starting work, double-check your current branch.**

Working on the wrong branch can result in changes being submitted to the wrong place. Always confirm that you are on your intended development branch before editing project files.

</div>

<div class="handbook-section" markdown>

## ✨ 03 — Working and Committing

All work must be committed regularly using clear, descriptive commit messages.

Starlight Studios follows the **Conventional Commits** format described in the Git Commit Guidelines.

### Commit format

```text
type(scope): short description

Optional body explaining the changes.

Refs: SS-XXX
```

### Commit rules

- Use the correct commit type and scope.
- Keep commits focused on one logical change.
- Use clear, present-tense descriptions.
- Explain complex changes in the commit body.
- Reference the relevant Starlight Studios task ID where applicable, using the `SS-XXX` format.
- Avoid vague messages such as `updates`, `changes` or `fixed stuff`.
- Do not include unrelated changes in the same commit.

See **Git Commit Guidelines** for the accepted commit types and further examples.

### Before committing

Check that:

- You are working on the correct development branch.
- The changes relate to the intended task.
- The changes are functional and have been tested where appropriate.
- No unrelated or unnecessary files have been included.
- Your commit message follows the required format.

### Working with shared assets

Unreal Engine projects often contain assets that multiple team members may need to edit.

Before modifying an asset, check whether another team member is already working on it. Use Diversion's available workspace and soft-lock indicators, and communicate with the team when there is a risk of overlapping work.

If two people need to modify the same asset, coordinate who will make the changes first. Avoid making competing edits that could create unnecessary conflicts.

</div>

<div class="handbook-section" markdown>

## 🔍 04 — Reviews and Merging

All development work must be submitted through a **Diversion Review** before it can be merged into `Dev`.

Reviews allow the team to check changes, identify problems and maintain the quality of the project.

### Submitting a Review

When your task is ready:

1. Make sure your development branch is synchronised and your work is committed.
2. Open a new Review in Diversion.
3. Select your development branch as the source.
4. Set `Dev` as the target branch.
5. Give the Review a clear, descriptive title.
6. Explain what was changed and reference the relevant task ID.
7. Submit the Review for approval.

### Review requirements

- Work must be complete enough to review.
- Changes must be tested where appropriate.
- The Review must have a meaningful title and description.
- Any requested changes must be addressed before approval.
- Unfinished or untested work must not be merged.
- Review feedback must be taken seriously and resolved before merging.

### Review and merge authority

The Studio Lead retains final approval authority for all merges into `Dev`.

The Technical Lead is responsible for reviewing technical quality and may approve or request changes. However, the Technical Lead must receive explicit approval from the Studio Lead before performing a merge.

Once approved, either the Studio Lead or Technical Lead may perform the merge.

</div>

<div class="handbook-rule-grid" markdown>

<div class="handbook-rule-card" markdown>

**Studio Lead**

- Final approval for all `Dev` merges.
- May merge approved work into `Dev`.
- Sole authority to merge into `Main`.
- Oversees release decisions.

</div>

<div class="handbook-rule-card" markdown>

**Technical Lead**

- Reviews technical quality.
- May approve or request changes.
- May merge into `Dev` with explicit Studio Lead approval.
- Cannot merge into `Main`.

</div>

<div class="handbook-rule-card" markdown>

**Team Members**

- Create and work on their own development branches.
- Submit Reviews for completed work.
- Address review feedback.
- Cannot merge into `Dev` or `Main`.

</div>

</div>

<div class="handbook-callout" markdown>

**Approval and merge permission are separate.**

A Review being approved does not automatically give its author permission to merge. The merge must still be performed by an authorised team member.

</div>

<div class="handbook-section" markdown>

## 🚀 05 — Merging into Main

`Main` is reserved for stable, release-ready versions of the game.

Merging into `Main` is a controlled release process and is the sole responsibility of the Studio Lead.

### Release requirements

1. Development work must first be integrated into `Dev`.
2. The release candidate must be reviewed and tested.
3. Any outstanding critical issues must be resolved.
4. The Studio Lead must approve the release.
5. The Studio Lead creates and completes the release Review from `Dev` into `Main`.

No other team member may merge into `Main`.

</div>

<div class="handbook-section" markdown>

## 🛠️ 06 — Hotfixes

A hotfix is an urgent correction required for the stable version of the game.

Hotfixes are handled separately from normal development so that an urgent issue can be addressed without waiting for all ongoing development work to be completed.

### Hotfix workflow

1. Create a hotfix branch from the latest `Main`.
2. Use the `hotfix/` prefix followed by a short description.

Example:

```text
hotfix/game-crash-on-startup
```

3. Make only the changes required to resolve the issue.
4. Test the correction.
5. Submit a Review targeting `Main`.
6. Obtain approval from the Studio Lead.
7. The Studio Lead merges the hotfix into `Main`.
8. Submit or apply the same correction to `Dev` so that both branches remain consistent.

**Important:** Hotfixes must not leave `Dev` without the correction. The fix must be incorporated into ongoing development after the stable version has been updated.

</div>

<div class="handbook-section" markdown>

## 🌌 07 — Team Communication

Good communication is essential when several people are working in the same Unreal Engine project.

All team members are expected to:

- Keep the team informed about the tasks they are working on.
- Communicate before editing assets that another team member may be using.
- Raise potential conflicts as early as possible.
- Keep Reviews and task references up to date.
- Ask for clarification if they are unsure about the correct branch or workflow.
- Avoid making unreviewed changes to shared branches.

If you encounter a source-control issue or are unsure how to proceed, contact the Studio Lead or Technical Lead before attempting changes that could affect shared project files.

</div>

<div class="handbook-section" markdown>

## ⭐ 08 — Final Rules

These guidelines apply to every team member working on the Starlight Studios game project.

- Always work on the correct development branch.
- Never commit directly to `Main` or `Dev`.
- Use the correct branch naming format.
- Follow the Git Commit Guidelines.
- Submit completed work through Diversion Reviews.
- Obtain the required approval before merging.
- Keep branches focused and remove them after successful merges.
- Communicate with the team when working on shared assets.

Changes that do not follow these guidelines may be rejected and must be corrected before they can be merged.

</div>

<div align="center" markdown>

---

**DREAM IT. BUILD IT. BRING IT TO LIFE.**

*STAY CONSISTENT. KEEP IT COSMIC.*

**STARLIGHT STUDIOS**

</div>