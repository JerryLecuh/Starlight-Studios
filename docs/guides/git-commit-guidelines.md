# 🔀 Git Commit Guidelines

<div class="handbook-hero" markdown>

<span class="handbook-eyebrow">STARLIGHT STUDIOS · STUDIO HANDBOOK</span>

# Git Commit Guidelines

**A clean history. Clear communication. Better collaboration.**

Every commit should tell a clear story about how the project is evolving. These guidelines keep our version history organised, readable and easy for the whole team to understand.

</div>

<div class="handbook-lead" markdown>

All commits within Starlight Studios must follow the **Conventional Commits** format. This gives our team a consistent way to describe changes, track work and understand the development history.

</div>

<div class="handbook-section" markdown>

## 🌠 01 — Commit Format

Every commit must follow this structure:

</div>

<div class="handbook-example" markdown>

<div class="handbook-example-title">STANDARD COMMIT FORMAT</div>

```text
type(scope): short description

Optional body explaining the changes.

Refs: SS-XXX
```

</div>

| Component | Purpose | Example |
|---|---|---|
| `type` | Describes the kind of change | `feat`, `fix`, `docs` |
| `scope` | Identifies the affected system | `combat`, `player`, `ui` |
| `description` | Briefly explains the change | `implement quick punch` |
| `body` | Optional details about the changes | Explains implementation details |
| `Refs` | Links the commit to its task | `SS-030` |

<div class="handbook-callout" markdown>

**Remember:** Use the official Starlight Studios task prefix `SS` when referencing a task.

</div>

<div class="handbook-section" markdown>

## ✨ 02 — Accepted Commit Types

Use one of the following types at the beginning of every commit message.

</div>

<div class="handbook-table" markdown>

| Type | Purpose |
|---|---|
| `feat` | New features or functionality |
| `fix` | Bug fixes |
| `content` | New or modified game content, such as levels, environments, characters or other game assets |
| `refactor` | Code restructuring without changing functionality |
| `docs` | Documentation changes |
| `test` | Test additions or modifications |
| `perf` | Performance improvements |
| `style` | Formatting and code style changes |
| `chore` | Maintenance and configuration changes |
| `wip` | Work in progress |

</div>

<div class="handbook-section" markdown>

## 🪐 03 — Commit Rules

Every team member is expected to follow these rules when creating commits.

</div>

<div class="handbook-rule-grid" markdown>

<div class="handbook-rule-card" markdown>

**🎯 Keep commits focused**

Each commit should contain one logical change. Avoid combining unrelated work.

</div>

<div class="handbook-rule-card" markdown>

**✍️ Use present tense**

Describe what the commit does, rather than what was done.

</div>

<div class="handbook-rule-card" markdown>

**📏 Keep titles concise**

Commit titles should be short, clear and descriptive.

</div>

<div class="handbook-rule-card" markdown>

**📝 Explain complex changes**

Use the commit body to provide additional context when necessary.

</div>

<div class="handbook-rule-card" markdown>

**🔗 Reference tasks**

Include the relevant Starlight Studios task ID where applicable.

</div>

<div class="handbook-rule-card" markdown>

**🚫 Avoid vague messages**

Messages such as `updates`, `fixes` or `changes` do not explain what was actually modified.

</div>

</div>

<div class="handbook-section" markdown>

## 🚀 04 — Commit Examples

Use these examples as a reference when writing your own commit messages.

</div>

<div class="handbook-example" markdown>

<div class="handbook-example-title">FEATURE</div>

```text
feat(combat): implement Pak Sao mechanic
```

<div class="handbook-example-title">BUG FIX</div>

```text
fix(combat): prevent attacks during recovery
```

<div class="handbook-example-title">GAMEPLAY SYSTEM</div>

```text
feat(ai): implement aggressive enemy behaviour
```

<div class="handbook-example-title">DOCUMENTATION</div>

```text
docs(combat): update defensive mechanics
```

<div class="handbook-example-title">TESTING</div>

```text
test(combat): add attack interruption tests
```

</div>

<div class="handbook-section" markdown>

## 🌌 05 — Detailed Commit Example

For larger changes, include a commit body describing the work completed.

</div>

<div class="handbook-example" markdown>

<div class="handbook-example-title">COMPLETE COMMIT MESSAGE</div>

```text
feat(combat): implement basic quick punch attack

- Add player quick punch input using Square.
- Create the initial punch attack animation trigger.
- Add basic attack hit detection.
- Apply damage when an enemy is hit.
- Prevent attacks from starting during recovery.

Refs: SS-030
```

</div>

<div class="handbook-callout handbook-callout--success" markdown>

**✅ Before committing**

Check that your commit has the correct type, scope and description. Make sure the changes belong together and reference the relevant task where applicable.

</div>

---

<div align="center" markdown>

**KEEP IT CLEAR. KEEP IT CONSISTENT. KEEP IT COSMIC.**

*Starlight Studios — Studio Handbook*

</div>