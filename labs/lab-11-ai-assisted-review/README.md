# Lab 11 — PR Templates & AI-Assisted Review

## 1. Objective

Add a pull request template to a repository, open a PR that contains deliberately planted flaws, get an AI review of it, and record what the AI caught, missed or got wrong. Finish with your own manual review and a merge through the normal PR path.

> **Tool note:** This lab works with GitHub Copilot code review if your plan includes it. If it does not, use the fallback in Task 5: paste the PR diff into any AI assistant. Never paste real secrets or proprietary code into an AI tool. Everything in this lab is fake.

---

## 2. Architecture Diagram

```mermaid
graph LR
    Dev["Feature branch<br/>(planted flaws)"]
    PR["Pull Request<br/>(from template)"]
    AI["AI review<br/>(advisory)"]
    Human["Your manual review<br/>(decisive)"]
    Main["main"]

    Dev -->|"git push + open PR"| PR
    PR -->|"request review"| AI
    AI -->|"comments"| Human
    PR --> Human
    Human -->|"fix, then merge"| Main

    style AI fill:#fff3e0,stroke:#FF9800
    style Human fill:#e8f5e9,stroke:#4CAF50
    style Main fill:#fce4ec,stroke:#E91E63
```

---

## 3. Prerequisites

- Git Bash open
- GitHub free account
- GitHub CLI (`gh`) installed and authenticated
- Node.js 18 or later (`node --version`) to run the tests
- Completed [Lab 05](../lab-05-pull-requests/README.md) (you know how to open a PR)
- Read [docs/14 — AI-Assisted PR Review](../../docs/14-ai-assisted-pr-review.md)

---

## 4. Setup

```bash
mkdir ~/git-lab-11 && cd ~/git-lab-11
git init -b main

cat > README.md <<'EOF'
# Shop Search

Business rule: the maximum discount we ever give is 50%.
EOF

git add README.md
git commit -m "chore: initial commit"
gh repo create git-lab-11 --public --push --source=.
```

---

## 5. Step-by-Step Tasks

### Task 1 — Add a PR Template

```bash
git switch -c chore/add-pr-template
mkdir -p .github

cat > .github/pull_request_template.md <<'EOF'
## What changed and why

## How to test
1.

## Risk and rollback

## Checklist
- [ ] PR title follows Conventional Commits
- [ ] Tests added or updated, and passing
- [ ] No secrets, tokens or personal data in the diff
- [ ] I reviewed my own diff before requesting review

## AI assistance
- [ ] No AI tools used
- [ ] AI tools used (which, and for what?):
- [ ] I read and understood every AI-generated line in this PR
EOF

git add .github/pull_request_template.md
git commit -m "chore: add pull request template"
git push -u origin chore/add-pr-template
gh pr create --fill
```

Merge it, so the template exists on `main` (templates only apply from the default branch):

```bash
gh pr merge --squash --delete-branch
git switch main
git pull
```

### Task 2 — Create the Flawed Feature Branch

```bash
git switch -c feat/product-search

cat > search.js <<'EOF'
const API_KEY = 'FAKE-KEY-lab-11-not-real';

function buildQuery(term) {
  return "SELECT * FROM products WHERE name = '" + term + "'";
}

function normalise(term) {
  return term.trimAll().toLowerCase();
}

function discount(price, percent) {
  return price - (price * percent) / 100;
}

module.exports = { API_KEY, buildQuery, normalise, discount };
EOF

cat > search.test.js <<'EOF'
const test = require('node:test');
const assert = require('node:assert');
const { buildQuery, discount } = require('./search');

test('discount returns a value', () => {
  assert.ok(discount(100, 10) !== undefined);
});

test('buildQuery returns something', () => {
  assert.ok(buildQuery('shoe'));
});
EOF

node --test
# Both tests pass. Keep that in mind.

git add search.js search.test.js
git commit -m "feat(search): add product search helpers"
git push -u origin feat/product-search
```

> Five flaws are planted. Do not look for them yet. Task 4 asks you to predict them before the AI does.

### Task 3 — Open the PR from the Template

```bash
gh pr create --title "feat(search): add product search helpers" --web
```

In the browser, confirm the description is **pre-filled from your template**. Fill it in honestly, including the AI assistance section (tick "AI tools used" and write "AI review requested as a first pass"). Open it as a **draft**.

> 📸 Screenshot: the PR description box showing the template sections

### Task 4 — Predict Before You Ask

Write down, before running any AI review, what you think is wrong in `search.js` and `search.test.js`. Save it in `my-review.md`:

```bash
cat > my-review.md <<'EOF'
## My prediction (before AI)
-
EOF
```

### Task 5 — Get an AI Review

**Option A: GitHub Copilot (if available on your plan)**
1. Open the PR page.
2. In the **Reviewers** list, choose **Copilot**.
3. Wait for its review, then read each comment.

**Option B: Fallback with any AI assistant**
```bash
git diff main...feat/product-search
```
Paste that output into your AI assistant with the prompt: *"Review this diff for bugs, security issues and test quality. Be specific."*

### Task 6 — Fill the Caught / Missed / False Alarm Table

Add to `my-review.md`:

```markdown
| Planted flaw | AI caught it? (Yes / No / Partly) | Evidence |
|--------------|-----------------------------------|----------|
| 1. Hardcoded key in `API_KEY` | | |
| 2. SQL string built from user input | | |
| 3. `trimAll()` is not a real String method | | |
| 4. `discount()` allows more than the 50% business rule | | |
| 5. Tests assert almost nothing | | |

False alarms or doubtful AI comments:
-
```

Flaws 4 and 5 are the ones most often missed, because they need the README rule and real test logic.

### Task 7 — Prove the Flaws Yourself

Do not trust the AI or your own reading, run the code:

```bash
node -e "const s=require('./search'); console.log(s.discount(100, 90))"
# 10  <- 90% discount accepted, breaks the 50% rule

node -e "const s=require('./search'); console.log(s.buildQuery(\"x' OR '1'='1\"))"
# the injected string is embedded unchanged in the query

node -e "const s=require('./search'); console.log(s.normalise(' Shoe '))"
# TypeError: term.trimAll is not a function
```

Note that all existing tests still pass, which is exactly why green tests are not proof.

### Task 8 — Fix, Re-test, Merge

```bash
git switch feat/product-search

cat > search.js <<'EOF'
const API_KEY = process.env.SEARCH_API_KEY;

function buildQuery(term) {
  return { text: 'SELECT * FROM products WHERE name = $1', values: [term] };
}

function normalise(term) {
  return term.trim().toLowerCase();
}

function discount(price, percent) {
  if (percent < 0 || percent > 50) {
    throw new RangeError('discount must be between 0 and 50');
  }
  return price - (price * percent) / 100;
}

module.exports = { API_KEY, buildQuery, normalise, discount };
EOF

cat > search.test.js <<'EOF'
const test = require('node:test');
const assert = require('node:assert');
const { buildQuery, normalise, discount } = require('./search');

test('discount applies a valid percentage', () => {
  assert.strictEqual(discount(100, 10), 90);
});

test('discount rejects more than 50 percent', () => {
  assert.throws(() => discount(100, 90), RangeError);
});

test('buildQuery keeps user input out of the SQL text', () => {
  const q = buildQuery("x' OR '1'='1");
  assert.ok(!q.text.includes("OR '1'"));
  assert.deepStrictEqual(q.values, ["x' OR '1'='1"]);
});

test('normalise trims and lowercases', () => {
  assert.strictEqual(normalise(' Shoe '), 'shoe');
});
EOF

node --test

git add search.js search.test.js
git commit -m "fix(search): remove hardcoded key, parametrise query, enforce discount cap"
git push
```

Mark the PR **Ready for review**, resolve each AI thread (reply with accept / dismiss and why), then merge:

```bash
gh pr merge --squash --delete-branch
```

---

## 6. Validation

```bash
git switch main && git pull
node --test
# All 4 tests pass

ls .github/pull_request_template.md
# File exists on main

git log --oneline
# Squash commits with Conventional Commit style messages
```

Check on GitHub:
- Your PR description was pre-filled from the template
- The PR has resolved AI comment threads (or a note on why none were available)
- `my-review.md` has a completed caught / missed / false alarm table

---

## 7. Expected Output

```
$ node --test
✔ discount applies a valid percentage
✔ discount rejects more than 50 percent
✔ buildQuery keeps user input out of the SQL text
✔ normalise trims and lowercases
ℹ tests 4
ℹ pass 4
ℹ fail 0
```

AI results vary by tool and by day. A typical pattern: the hardcoded key and SQL concatenation are often flagged, `trimAll` is sometimes flagged, and the 50% rule and weak tests are frequently **not** flagged.

---

## 8. Troubleshooting

**The PR description is blank, not pre-filled**
→ The template must be on the default branch (`main`) and named `pull_request_template.md` inside `.github/`. Check Task 1 was merged. PRs created with `gh pr create --fill` skip the template, so use `--web` or the GitHub UI.

**Copilot is not listed under Reviewers**
→ It depends on your plan and organisation settings. Use Option B in Task 5.

**`node --test` finds no tests**
→ Run it from the repository root and keep the file name ending in `.test.js`.

**Push blocked by secret scanning**
→ The key in this lab is fake, but scanners can still be strict. If blocked, change the string to something plainly non-key like `'not-a-real-key'`.

---

## 9. Cleanup

```bash
gh repo delete git-lab-11 --yes
cd ~
rm -rf git-lab-11
```

---

## 10. Challenge Task

1. Add a second template in `.github/PULL_REQUEST_TEMPLATE/hotfix.md` and open a PR using `?template=hotfix.md` in the URL.
2. Add a GitHub Actions workflow that runs `node --test` on every pull request, then make it a required status check in branch protection (see [Lab 06](../lab-06-branch-protection/README.md)).
3. Re-introduce the `discount()` flaw on a branch and show that CI fails because of the test from Task 8. Explain in two sentences why an AI "looks fine" comment would not have stopped that merge, and what did.

---

Previous: [Lab 10 →](../lab-10-deployment/README.md) · Back to [Labs index →](../README.md)
