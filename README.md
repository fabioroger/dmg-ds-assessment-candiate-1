# Senior / Lead Data Scientist Assessment

Welcome, and thanks for taking the time to work through this.

This is a take-home technical assessment for the Senior / Lead Data Scientist role at dmg media (Daily Mail). It is scoped for **roughly 4 to 5 hours of focused work**, and you have **one week** from the date you receive this to complete it at a time of your choosing.

Use whatever AI tools you normally would (Cursor, Claude, ChatGPT, GitHub Copilot, and so on). We actively encourage it. We are interested in **how you actually work**, not in artificially restricting your toolchain.

You are also free to use whatever programming language you would like to complete the assignment.

---

## Context

dmg media operates one of the UK's largest consumer datasets and is transitioning from an advertising-led publisher to a premium subscription platform. The Product team recently ran a randomised paywall experiment: half of visitors were shown the standard paywall, half were shown a discounted introductory offer. The leadership team wants to understand what the experiment tells us and what to do next.

You have been given the experiment data plus a fresh sample of visitors from the following week. We would like your read on it.

---

## Your task

Working from `data/train.csv` (the experiment data, with treatment, features, and outcome) and `data/test.csv` (a fresh sample of visitors from the week after, with features only):

1. **Briefly explore the data.** Anything that strikes you as worth knowing before modelling.
2. **Build a propensity model** for subscription conversion (the probability a visitor will subscribe, given their behaviour).
3. **Estimate the causal effect of the discount offer**, overall and across meaningful segments of users.
4. **Make a recommendation** to the Product team: who should we show the offer to going forward? Should we keep running it, change it, or stop?
5. **Note what you would do next** with more time, including any production considerations (deployment, monitoring, drift).

The column descriptions are in [`data/data_dictionary.md`](data/data_dictionary.md).

---

## Deliverables

Commit the following to this repository:

- **Your code.** Whatever scripts, notebooks, or modules make sense to you. Structure it however you would ship in production.
- **A short writeup**, around one page, as a new file called `writeup.md` in the repo root. Cover your approach, your key findings, your recommendation, and what you would do next.
- **(Optional but encouraged) Test predictions.** A CSV called `predictions.csv` with `user_id` and your predicted probability of conversion for each row of the test set.

Be prepared to walk through your code, your decisions, and your use of AI tooling in a follow-up review interview after you submit.

---

## What we will evaluate

At a high level:

- How you frame the problem commercially, not just technically.
- The reasoning behind your modelling choices (algorithm, evaluation metric, validation strategy, feature engineering).
- Whether you reason about causality, not just correlation.
- The quality of your code, your engineering decisions, and your repo hygiene.
- How effectively you partner with AI tooling: where you used it, where you applied your own judgment over it.
- Whether you can articulate what you would do next to take this to production.

We are deliberately not giving you a scoring rubric. We want to see your judgment.

---

## Setup

Clone the repo (you should have already been invited as a collaborator):

```bash
git clone https://github.com/<owner>/<repo-name>.git
cd <repo-name>
```

If you choose to use Python, the packages in `requirements.txt` are a suggested starting point. Add or swap anything you want.

---

## When you are done

1. Commit and push your work to the `main` branch.
2. Fabio (fabio.manera@mailmetromedia.co.uk) to let us know you have submitted.
3. We will schedule a follow-up review interview where you walk us through your work.

---

## Confidentiality and IP

- Your code and writeup are your own. We will not reuse or retain them after the assessment is complete.
- The dataset is **synthetic**. No real dmg user data is included.
- Please do not share this repository, the brief, the data, or your solution publicly during or after the process.

---

## One last thing

If something is genuinely unclear, get in touch. We would much rather you ask than guess. But also: there is deliberately some ambiguity in the framing. Part of the assessment is how you handle that. So use your judgment.

Good luck, and we look forward to seeing what you do with it.
