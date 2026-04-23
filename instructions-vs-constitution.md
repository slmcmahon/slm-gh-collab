# Constitution vs Copilot Instructions

When teams adopt Spec-Kit alongside GitHub Copilot, a common question arises: what goes in `constitution.md` and what goes in `copilot-instructions.md`? Getting this wrong leads to duplicated rules, conflicting guidance, and wasted context-window tokens. This document explains the difference between the two files, how they relate, and how to keep them effective.

---

## Definition

**`constitution.md`** and **`copilot-instructions.md`** are two governance files that serve different layers of intent in a repository.

**`constitution.md`** defines enduring project law — the governing principles and architectural DNA that should shape specification, planning, task generation, and implementation regardless of which tool or model is in use. Spec-Kit uses it to guide all subsequent development phases. ([GitHub][1])

**`.github/copilot-instructions.md`** defines Copilot operating guidance — repository-specific preferences for how Copilot should build, test, validate, and follow conventions. GitHub also supports path-specific instruction files when different areas of the repo need different guidance. ([GitHub Docs][2])

This document covers how to separate concerns between them. It does not cover how to write a constitution or how to configure Copilot instructions from scratch; see the [Related resources](#related-resources) section for those topics.

---

## How the two files relate

The following diagram shows the governance layers, what each file owns, and how they connect at runtime.

```mermaid
flowchart TB
    subgraph Policy ["Policy Layer — constitution.md"]
        direction TB
        A1[Architectural principles]
        A2[Security & compliance]
        A3[Testing expectations]
        A4[Quality gates]
    end

    subgraph Operations ["Operations Layer — copilot-instructions.md"]
        direction TB
        B1[Build / test / lint commands]
        B2[Repo layout & folder conventions]
        B3[Naming & PR expectations]
        B4[Editing boundaries]
    end

    subgraph Managed ["Managed Section ‹SPECKIT START›...‹SPECKIT END›"]
        C1[Pointer to constitution.md]
    end

    Policy -- "referenced by" --> Managed
    Managed -- "injected into" --> Operations
    Operations -- "read at runtime by" --> Copilot([GitHub Copilot])
    Policy -. "conflicts? constitution wins" .-> Operations

    style Policy fill:#2d6a4f,color:#fff
    style Operations fill:#1b4965,color:#fff
    style Managed fill:#664d03,color:#fff
```

**Legend**

1. The **Policy Layer** (`constitution.md`) holds durable, tool-independent rules.
2. The **Operations Layer** (`copilot-instructions.md`) holds short, tactical repo guidance.
3. The **Managed Section** is the bridge — Spec-Kit injects a pointer from operations back to policy so Copilot always reads the constitution first.
4. The dashed line indicates the precedence rule: if the two files conflict, the constitution wins.

---

## Use cases

### Deciding where a new rule belongs

A team lead wants to add the rule "All new backend behavior requires automated tests." They apply the simple test:

* *Would this rule survive a switch from Copilot to another agent?* Yes — it is engineering policy. It belongs in **`constitution.md`**.

The corresponding operational detail — "Run `dotnet test src/MySolution.sln` before proposing completion" — goes in **`copilot-instructions.md`**. One is policy; the other is operationalization.

### Preventing contradictions

A developer notices two conflicting statements:

* Constitution: "Prefer incremental change."
* Copilot instructions: "Refactor freely for clarity."

Applying the separation principle, the constitution's stance on incremental change is policy. The Copilot instructions should align: "When refactoring, prefer incremental changes that are easy to review."

### Automating the linkage with Spec-Kit

As of [v0.7.3](https://github.com/github/spec-kit/releases/tag/v0.7.3), Spec-Kit automates the connection between the two files using managed-section markers. Everything between `<!-- SPECKIT START -->` and `<!-- SPECKIT END -->` is written and updated by Spec-Kit (typically via `specify init`), while everything outside those tags remains under manual control.

```markdown
<!-- your hand-authored repo guidance above -->

<!-- SPECKIT START -->
<!-- This section is managed by Spec-Kit. Do not edit manually. -->
Follow the project governance defined in `.specify/memory/constitution.md`.
<!-- SPECKIT END -->

<!-- your hand-authored repo guidance below -->
```

This keeps the constitutional reference in sync automatically as specs evolve, preventing both duplication and drift.

### Scaling across a monorepo

A team maintains an Angular frontend, a .NET backend, and Terraform infrastructure in one repository. Rather than bloating the repo-wide `copilot-instructions.md`, they use [path-specific instruction files](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/add-custom-instructions/add-repository-instructions#creating-path-specific-custom-instructions) for each subdomain and keep the repo-wide file small and referential. GitHub applies both repo-wide and path-specific files when they overlap. ([GitHub Docs][2])

---

## Comparison

| | `constitution.md` | `copilot-instructions.md` |
| :--- | :--- | :--- |
| **Purpose** | Guardrails & compliance — non-negotiables the agent must not violate | Workflow & implementation — coding styles, commands, and repo-specific task guidance |
| **Scope** | Global / organizational | Tactical / local to the repo |
| **Perspective** | The "What" and "Why" — *how we build software here* | The "How" — *how Copilot should operate in this repo* |
| **Survives a tool switch?** | Yes | No |
| **Typical size** | 8–15 durable rules at principle level | Short — build/test commands, layout, editing boundaries, pointer to constitution |
| **Owned by** | Engineering leadership / architects | Repository maintainers |
| **Precedence** | Wins on any conflict | Defers to the constitution |

### What belongs in `constitution.md`

* Architectural principles
* Non-negotiable engineering standards
* Testing expectations
* Security and compliance principles (e.g., GDPR/PII handling)
* Domain boundaries
* API/versioning philosophy
* Documentation expectations
* Quality gates that define "done"
* Decision principles, such as "prefer existing approved platform capabilities before introducing new infrastructure"

**Rule of thumb:** If ignoring it would cause a failed audit or a major security vulnerability, it goes here.

### What belongs in `copilot-instructions.md`

* An explicit directive telling Copilot to read the constitution before acting
* How to build, test, lint, and run locally
* Where key files live and which folders are source of truth
* Common commands
* Naming conventions
* PR expectations
* What not to touch unless asked
* How to format outputs for the team
* When to ask before making broad changes
* Repo-specific workflow hints, like "update OpenAPI if controller signatures change"
* Language-specific idioms (e.g., "Always use FastAPI dependency injection, never global state")

**Rule of thumb:** If it's a preference that speeds up velocity or ensures codebase consistency, it goes here.

---

## Avoiding conflicts

Conflicts happen when both files try to govern the same thing at the same level of detail.

1. **Do not duplicate whole sections across both files.** Especially avoid repeating architecture rules, testing philosophy, or security principles in both places.
2. **Let the constitution win on principle.** If something is a rule of engineering policy, it belongs there.
3. **Let Copilot instructions handle execution details.** Policy and operationalization can coexist without conflict.
4. **Avoid contradictory wording.** Mismatched language creates confusion for both people and agents.
5. **Use path-specific instructions instead of bloating the repo-wide file.** Keep each file narrowly scoped. ([GitHub Docs][2])

---

## Controlling token bloat

Over-stuffing context windows leads to "instruction drift," where the agent ignores earlier commands. Both repository-wide and path-specific instructions may be loaded together. ([GitHub Docs][2])

* **Keep the constitution concise and principle-based.** About 8–15 durable rules. Link to a central wiki for generic enterprise policies rather than copy-pasting them into every repo.
* **Keep `copilot-instructions.md` even shorter.** Aim for high-signal operational guidance only.
* **Use conditional grouping.** Instead of listing 50 rules, group them: "When working on API controllers, follow Rule Set A; when working on Database models, follow Rule Set B."
* **Prune regularly.** If a rule hasn't been relevant in three months, delete it.

### What not to put in either file

* Long explanations and rationale paragraphs
* Detailed examples for every rule
* Exhaustive folder walkthroughs
* Repeated company background
* Temporary sprint-specific instructions
* Issue-specific requirements
* Stack documentation that already exists elsewhere

Store detailed material in normal docs and point to them only when necessary.

---

## Recommended enterprise pattern

### 1. `constitution.md` — stable, cross-tool, policy-level

* Core engineering principles
* Approved architecture constraints
* Testing and quality requirements
* Security and compliance expectations
* Documentation and observability expectations
* Change-control principles

### 2. `.github/copilot-instructions.md` — short, repo-operational

* Include an explicit directive telling Copilot to read the constitution before acting
* Build/test/lint commands
* Repo layout
* What to update when making changes
* Constraints on refactoring
* Preferred response style for PRs and summaries

### 3. Optional path-specific instruction files

Use these only where the repo has genuinely different subdomains (Angular frontend, .NET backend, Infrastructure/Terraform, data scripts). That keeps the repo-wide file small and pushes specialized guidance closer to where it matters. ([GitHub Docs][2])

### Policy statement for teams

> `constitution.md` is for enduring engineering principles and governance that should apply regardless of tool or model.
> `.github/copilot-instructions.md` is for concise Copilot operating guidance specific to this repository, especially build/test commands, layout, editing expectations, and references to the constitution.
> Do not duplicate the same rules in both places. If a principle belongs in the constitution, the Copilot instructions should reference it rather than restate it.

---

## Related resources

* [Spec-Kit repository](https://github.com/github/spec-kit?wt.mc_id=DT-MVP-5004638) — toolkit for Spec-Driven Development, including constitution authoring guidance.
* [Adding repository custom instructions for GitHub Copilot](https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot) — GitHub Docs reference for `copilot-instructions.md` and path-specific instruction files.
* [Constitution vs Agent context file discussion](https://github.com/github/spec-kit/discussions/1056) — community discussion on how the two files should interact.
* [Spec-Kit v0.7.3 release](https://github.com/github/spec-kit/releases/tag/v0.7.3) — introduces managed-section markers for automated constitutional linkage.

[1]: https://github.com/github/spec-kit?wt.mc_id=DT-MVP-5004638 "GitHub - github/spec-kit: Toolkit to help you get started with Spec-Driven Development"
[2]: https://docs.github.com/copilot/customizing-copilot/adding-custom-instructions-for-github-copilot "Adding repository custom instructions for GitHub Copilot - GitHub Docs"
[3]: https://github.com/github/spec-kit/discussions/1056 "Constitution vs Agent context file (eg: copilot-instructions.md) · github spec-kit · Discussion #1056"
