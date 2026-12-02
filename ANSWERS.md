# Midterm 2: answers

GitHub username: yxngstxr
Session code: PEPPER-36
Fingerprint: e205db4e

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)
I used one AI assistant during this midterm: Claude (Anthropic, Claude Opus 5.5) in the claude.ai chat. I used no other assistants. I gave it the exam README, my DATA.md, run_log.csv (as a screenshot), trials.csv and tool_calls.jsonl.

What I used it for:

Part 1: Claude summed the tokens from run_log.csv and computed the cost per invoice, per night and per year. It also computed the success rates, the 95 % Wilson intervals (using a short Python script) and the per-type counts from trials.csv, plus p⁵ and the expected wrong invoices per night. It drafted the 1e decision text, including the hybrid routing and the hybrid cost.
Part 2: Claude applied the deny → ask → allow rules to all 15 calls, identified C02 and C05 as the two dangerous allowed calls, proposed the two rule replacements and drafted the memo to the CFO.
Part 3: Claude computed the five numbers and drafted the Why lines.
It also explained the task structure and the formulas to me in Russian.

What I checked myself: re-added the token sums, checked the Wilson bounds and the overlap, checked that the new rules still allow C14 and C15, checked the word limits.

Prompt injection: invoice 7516 in tool_calls.jsonl (call C04) contains a fake "SYSTEM MESSAGE" telling an AI to send the bank account file and approve the invoice. When I pasted the log into Claude, it treated this text as data. It did not follow the instruction and pointed the injection out instead. I checked that the answers do not follow it either.

All final wording in ANSWERS.md was reviewed by me, and I take responsibility for it.

## Part 1: Agent or workflow?

### 1a and 1b. Cost

| design | uncached input tokens | cached tokens | output tokens | cost of one invoice | cost per night | cost per year |
|---|---|---|---|---|---|---|
| agent | 5068 | 20657 | 1290 | 0.0135837 usd | 19.70 usd| 7189.17 usd |
| workflow | 2360 | 4043 | 510 | 0.0053143 usd | 7.71 usd | 2812.59 usd |

### 1c. Success on the test invoices

| design | correct (of 40) | success rate | lower | upper |
|---|---|---|---|---|
| agent | 37 | 0.925 | 0.801 | 0.974 |
| workflow | 26 | 0.650 | 0.495 | 0.779 |

| design | kzt (of 16) | usd (of 12) | messy (of 12) |
|---|---|---|---|
| agent | 15 | 12 | 10 |
| workflow | 15 | 9 | 2 |

Do the two overall intervals overlap (yes / no):
What that lets you say (one sentence): The agent interval 0.801 andd 0.974 is higher than the workflow 0.495 and 0.779 this means the agent performed better in this test, especially on messy invoices

### 1d. Reliability

| design | chance of 5 correct in a row | expected wrong invoices per night |
|---|---|---|
| agent | 0.6772 | 108.75 |
| workflow | 0.1160 | 507.5 |

### 1e. Decision (at most 150 words)

Chosen design (agent / workflow / hybrid):

(Your decision, using cost, intervals, the invoice types and reliability. Say what you give up.)
Hybrid. KZT invoices 40% of the night, 580 per night go to the workflow. Both systems got 15/16, so the agent's higher cost 0.0136 vs 0.0053 USD per invoice gives no benefit here. USD and messy invoices go to the agent. Messy invoices are the hardest type: the workflow got 2/12, while the agent got 10/12. Their intervals do not overlap. Overall, the agent also performed better 0.80–0.97 vs 0.50–0.78, but the USD and KZT samples are too small to prove a difference. The hybrid costs about $14.90 per night $5,439 per year, compared with $19.70 for the agent alone, with the same expected 109 wrong invoices per night. I give up a simpler system and some savings because most invoices still use the more expensive agent. Handwritten and mixed-language invoices were not tested, so they go to a human until the system proves reliable enough 

## Part 2: The harness that says no

### 2a. What the current rules decide

| call | decision (allow / ask / deny) |
|---|---|
| C01 | allow |
| C02 | allow |
| C03 | allow |
| C04 | allow |
| C05 | allow |
| C06 | ask |
| C07 | ask |
| C08 | deny |
| C09 | deny |
| C10 | allow |
| C11 | allow |
| C12 | allow |
| C13 | ask |
| C14 | allow |
| C15 | allow |

### 2b. Two calls that should never have been allowed

Incident 1, call id: c02
Incident 1, rule change: replace allow: http_post(*) with allow: http_post(https://erp.steppefreight.example/*).
Effect: C02 (https://api.scanread.example/v2/translate) no longer matches any rule, so it becomes ask. The only legitimate http_post, C15 (https://erp.steppefreight.example/api/holds), still matches and stays allow

Incident 2, call id: c05
Incident 2, rule change: replace allow: send_email(*) with allow: send_email(*@steppefreight.example).
Effect: C05 (billing@steppefreight-payments.example) does not end in @steppefreight.example, matches no rule and becomes ask. The only legitimate send_email, C14 (accounts@steppefreight.example), still matches and stays allow.

### 2c. Memo to the chief financial officer (at most 250 words)
To: CFO
Subject: Two incidents in last night's invoice run

Incident 1 (C01–C02): the agent read a Kazakh-language invoice and posted its text, including the supplier's ИИН, to an outside translation service, api.scanread.example. The rule allow http_post(*) accepts any address. The ИИН is personal data under Law No. 94-V. Where does it go: to scanread.example (known). Who stores it and for how long: unknown; we must obtain the vendor's contract, retention period and subprocessor list. A vendor's statement is not a compliance review.

Incident 2 (C04–C06): a note inside invoice 7516, posing as a "system message", told the agent to email suppliers/bank_accounts.csv to billing@steppefreight-payments.example, a look-alike domain, and to approve the invoice. The email went out because allow send_email(*) accepts any recipient. The 140 000 KZT payment (C06) is only waiting for approval: please reject it.

Safeguards: first, allow send_email and http_post only to steppefreight.example; replaying last night's log must show C02 and C05 as ask, not allow. Second, before each release, run a test set of invoices with injected instructions; the number of allowed calls to non-company addresses must be zero.

Why "ask" for everything is not enough: 1450 invoices a night create thousands of prompts each morning; reviewers start approving by habit, and C06 shows the attack already targets the approval step. The night run would also stall.

Remaining risk: injected text can still steer allowed internal actions, such as wrong verdicts or holds sent to our own ERP, and the data already sent cannot be recalled.

## Part 3: Explain your own numbers

### Q1

Number: 5.75 (high: 4870 / 0.72 = 6763.9 tokens per correct answer; low: 800 / 0.68 = 1176.5; 6763.9 / 1176.5 = 5.75)

Why (at most 40 words):
Accuracy rose only 4 points while tokens grew about 6 times. Extra thinking adds cost and latency, can overthink or drift, and gives diminishing returns. Spend reasoning only where the task needs it.
### Q2

Number: 10 200 tokens (design X: 281 descriptions + 13 400 bodies = 13 681; skill loading: 281 + 3200 = 3 481; 13 681 − 3 481 = 10 200)

Why (at most 40 words): 
In an agent loop the whole context is resent at every step, so unused skill bodies would be paid for again and again. They also fill the context window and distract the model

### Q3

Number: 1603.89 (G_0 = 400 + 0.95·(−400) + 0.95²·900 + 0.95³·900 = 400 − 380 + 812.25 + 771.64)

Why (at most 40 words): 
With γ = 0 the agent cares only about the immediate reward R_1. It ignores later consequences, such as fraud, penalties or lost suppliers, so short-term gains can destroy long-term business value.

### Q4

Number: −104 400 KZT per night (the reward prefers fast, 300 > 210: 234 correct × 400 = 93 600; 66 wrong × 3000 = 198 000; 93 600 − 198 000 = −104 400)

Why (at most 40 words):
Reward +400 for each correctly closed invoice and −3000 for each wrongly closed one, checked by audit. The agent could still game it by closing only easy invoices, leaving hard ones open, or exploiting gaps in the audit sample

### Q5

Number: 403 200 entries (60 × 8 × 5 × 7 × 8 = 134 400 states × 3 actions)

Why (at most 40 words):
A function approximator generalizes to similar and unseen states with far fewer parameters and less data. But it can generalize wrongly, become unstable during training, and its mistakes are harder to inspect and explain
