# Exercise 04 — PR Template & Reviewing AI Review Comments

## Scenario

Your team wants every PR to start from a template and to disclose AI use. A teammate opened a PR and an AI reviewer left the comments below. You decide which ones to accept and what to check yourself.

---

## Tasks

### Task 1
In a practice repository, create `.github/pull_request_template.md` with these sections: **What changed and why**, **How to test**, **Risk and rollback**, **Checklist**, **AI assistance**. Commit it to `main` with a Conventional Commit message.

### Task 2
Create a branch `feat/cart-total` and add this file as `cart.js`:

```js
function cartTotal(items) {
  let total = 0;
  for (let i = 0; i <= items.length; i++) {
    total += items[i].price * items[i].qty;
  }
  return total;
}
module.exports = { cartTotal };
```

Push it and open a PR using the template. Check the description was pre-filled.

### Task 3
An AI reviewer left these comments. For each one write **Accept**, **Dismiss** or **Verify first**, plus one sentence why:

| # | AI comment |
|---|-----------|
| A | "Loop condition `i <= items.length` reads past the end of the array." |
| B | "Consider renaming `total` to `runningTotal` for clarity." |
| C | "Use `items.sumBy('price')`, it is faster." |
| D | "No security issues found. LGTM." |
| E | "Add a test for an empty cart." |

### Task 4
List **three things the AI did not mention** that you would still check manually (for example: negative quantities, rounding of money, who approves).

### Task 5
Fix the PR with Conventional Commit messages, resolve each AI thread with a reply, and tick the correct box in the **AI assistance** section.

---

## Validation Checklist

- [ ] The PR description was pre-filled from your template
- [ ] Every AI comment in Task 3 has a decision and a reason
- [ ] You verified comment C by checking documentation (not by trusting it)
- [ ] You can explain why comment D does not mean the PR is safe
- [ ] `git log --oneline` shows Conventional Commit messages

Check your answers: [answers/exercise-solutions/](../../answers/exercise-solutions/)
