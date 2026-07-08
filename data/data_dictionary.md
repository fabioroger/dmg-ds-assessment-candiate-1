# Data Dictionary

Two files in this directory:

- `train.csv` — the experiment data, 10,000 rows. Includes treatment, features, and the binary outcome `converted`.
- `test.csv` — a fresh sample of visitors from the week after the experiment, 2,000 rows. Includes features only (you predict `converted`).

---

## Columns

| Column | Type | Description |
| --- | --- | --- |
| `user_id` | string | Unique user identifier. |
| `recency_days` | float | Days since the user's last visit at the time of paywall exposure. |
| `session_count` | int | Total sessions in the prior 90 days. |
| `pages_per_session` | float | Average pages viewed per session in the prior 90 days. |
| `is_mobile` | int (0 or 1) | 1 if the user's primary device is mobile, 0 otherwise. |
| `source_channel` | string | Traffic source. One of: `organic`, `direct`, `social`, `referral`, `search`. |
| `content_section_id` | int | Identifier for the content section the user mostly engaged with prior to paywall exposure. 100 unique values. |
| `engagement_score_90d` | float | A composite engagement score derived from prior 90-day activity. **Note: this may be missing for some rows of `test.csv`** (reflecting real-world cold-start gaps for new visitors). |
| `treatment` | int (0 or 1) | **train.csv and test.csv both have this.** 1 if shown the discounted introductory offer, 0 if shown the standard paywall. |
| `converted` | int (0 or 1) | **train.csv only.** 1 if the user subscribed within 7 days of paywall exposure, 0 otherwise. |

---

## Notes

- Treatment was assigned with a fully randomised 50/50 split at paywall exposure.
- All feature values are observed at the time of paywall exposure (no leakage from future activity).
- Conversion is measured in a 7-day window after paywall exposure.
- The dataset is synthetic, constructed to resemble a paywall experiment at a subscription-led publisher. It is not real dmg user data.
