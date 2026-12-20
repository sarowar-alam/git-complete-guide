# AI-Assisted Pull Request Review

AI tools can now summarise a pull request, point out likely bugs and suggest fixes in seconds. That is useful, but the output is confident-sounding text produced by a model, not a verified fact. This guide covers where AI review helps, where it cannot be trusted, and how to use it without weakening the controls from [Branch Protection](08-branch-protection-security.md).

> Examples use GitHub Copilot because it is built into pull requests. The same rules apply to any AI reviewer, including ones you paste a diff into. Features and plan availability change often, so check your own GitHub settings.

---

## Where AI Fits in the PR Flow

```mermaid
flowchart LR
    A["Author opens<br/>draft PR"] --> B["AI pre-review<br/>(summary + comments)"]
    B --> C["Author triages:<br/>fix, dismiss, or ask why"]
    C --> D["Mark ready for review"]
    D --> E["Human review<br/>(required)"]
    E --> F["Branch protection:<br/>approvals + CI + CODEOWNERS"]
    F --> G["Merge"]

    style B fill:#fff3e0,stroke:#FF9800
    style E fill:#e8f5e9,stroke:#4CAF50
    style F fill:#e3f2fd,stroke:#2196F3
```

AI works as a **first pass before** the human reviewer. It never replaces the human step or the protection rules.

---

## What AI Review Can Do

| Capability | Typical use |
|------------|-------------|
| PR summary | Generate a first-draft description of what changed |
| Review comments | Inline remarks and one-click suggested changes on the diff |
| Explain code | "What does this function do?" for unfamiliar files |
| Suggest tests | Point out untested branches or edge cases |

With GitHub Copilot, you can request it as a reviewer from the **Reviewers** menu of a PR, or generate a description summary from the description box. Copilot reviews are posted as plain **comments**. They do not approve or request changes, and they do not count toward the required number of approvals.

---

## What to Trust (Verify Lightly)

These are areas where AI review is usually reliable and cheap to check:

- **Summaries of what changed**: good for orientation. Skim the real diff to confirm.
- **Style, naming and readability nits**: low risk, easy to accept or ignore.
- **Obvious local bugs**: null dereference, off-by-one, unclosed resource, typo in a variable name.
- **Missing edge-case tests**: "what if the list is empty?"
- **Plain-language explanations** of code you did not write.

Even here, you are still the one pressing merge.

---

## What to Check Manually (Never Delegate)

| Area | Why AI is weak here |
|------|---------------------|
| **Security** | Misses logic flaws such as broken authorisation, injection paths across files, and unsafe defaults. It may also approve code containing a leaked secret. |
| **Business logic and requirements** | The model does not know the ticket, the customer promise or the unwritten rules of your domain. |
| **Hallucinated APIs and packages** | It can recommend functions, flags or dependencies that do not exist (or typo-squatted package names). Confirm in official docs. |
| **Test quality** | Generated tests often assert nothing meaningful or mirror the bug. A green test run is not proof. |
| **Migrations, infra and config** | Context lives outside the diff (data volume, cloud limits, rollout order). |
| **Licensing and provenance** | Large generated blocks may resemble licensed code. Check your organisation's policy. |
| **Cross-file impact** | Review is often limited to the diff and nearby context, so effects on distant callers can be missed. |
| **False negatives** | **No comments does not mean no problems.** Silence is not approval. |

### Verification Table

| AI says | Verify by |
|---------|-----------|
| "This looks correct" | Run it: check out the PR and run the tests (`git fetch origin pull/42/head:pr-42`) |
| "Use `lib.fastParse()`" | Look it up in the official docs and the installed version |
| "Tests cover this change" | Break the code on purpose and confirm a test fails |
| "No security issues found" | Check authentication, input handling, secrets, and dependencies yourself |
| "Safe to refactor" | Search for callers (`git grep`) and read the old behaviour |

---

## Using AI Inside the Controls

1. **AI is a reviewer, never the approver.** Keep "Require approvals" and "Require review from Code Owners" on. A human must approve.
2. **Keep CI required.** Tests, linters and secret scanning are deterministic. AI comments are not.
3. **Keep PRs small.** Both people and models miss more in 1,000-line diffs.
4. **Triage every AI comment.** Apply, dismiss with a reason, or ask a human. Do not bulk-accept suggestions.
5. **Disclose AI use** in the PR template ("AI assistance" section) so reviewers know to look harder.
6. **Do not paste secrets or proprietary code** into tools your organisation has not approved.
7. **Own what you submit.** If AI wrote it and you opened the PR, you are the author who must explain it.

```
Branch protection (docs/08)      AI review (this guide)
-------------------------------  ------------------------------
Enforced by GitHub               Advisory only
Deterministic                    Probabilistic, can be wrong
Blocks merge                     Cannot block or approve merge
```

---

## Recommended Workflow

```bash
# 1. Work on a branch and push as a DRAFT PR
git switch -c feature/add-search
git push -u origin feature/add-search
# open PR as draft, fill in the PR template (including AI assistance)

# 2. Ask for AI review, then triage each comment
# 3. Push fixes (Conventional Commit messages)
git commit -am "fix(search): handle empty query"
git push

# 4. Self-review your diff, mark Ready for review, request a human reviewer
```

As a **human reviewer**, read the AI comments as hints, then review the diff yourself. Resolve each AI thread explicitly so the history shows what was accepted and why.

---

## Knowledge Check

1. Can an AI review satisfy a "Require 1 approval" branch protection rule? Why or why not?
2. An AI reviewer leaves no comments on a PR. What should you conclude?
3. Name three things you must always check manually in an AI-reviewed PR.
4. An AI suggests calling a function you have never seen. What do you do before accepting?
5. Why is a small PR better for both human and AI review?
6. Where in the PR template can reviewers learn that AI helped write the code?

---

Previous: [Deploying with Git →](13-deployment.md)  
Next: [Glossary →](glossary.md)
