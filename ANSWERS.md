# Midterm 2: answers

GitHub username: yxngstxr
Session code: PEPPER-36
Fingerprint: e205db4e

> Fill in the three lines above from `my_data/DATA.md`. Do not rename headings or table columns: a script reads the numbers.
> Write only in the empty cells and lines. Rates as 0.85 or 85 %. Numbers without thousands separators, with a
> decimal point and a normal minus sign (-44000). Give costs to at least 4 significant digits.

## AI-use declaration

(About half a page: which assistants or tools you used and for what. If you used none, say so.)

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

## Part 3: Explain your own numbers

### Q1

Number:
Why (at most 40 words):

### Q2

Number:
Why (at most 40 words):

### Q3

Number:
Why (at most 40 words):

### Q4

Number:
Why (at most 40 words):

### Q5

Number:
Why (at most 40 words):
