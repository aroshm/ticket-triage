# Customer Support Triage - Specification & Journal

# Specifications

## Categories

- **`security_and_fraud`**: A third party is involved: unauthorized access or a hacked account, phishing or suspicious messages, charges the customer did not make. _Not_ a charge the system made by mistake (that is `billing_and_refund`).
- **`billing_and_refund`**: Payment problems caused by our system or the customer's card: card declined, cannot add a card, double charge, wrong amount charged. _Not_ a refund request that comes from a failed delivery (that stays in `orders_and_shipping_updates`).
- **`features_broken`**: A feature that should work does not work and blocks the customer from doing something: checkout, cart, product pages. _Not_ a visual-only problem (that is `cosmetic_bugs`).
- **`orders_and_shipping_updates`**: Anything about an order after it is placed: missing or late delivery, delivery email but no package, missing order confirmation, tracking problems, and refund requests caused by these.
- **`account_access_and_management`**: The customer cannot get into their account: login problems, forgotten password, 2FA failures or setup problems. Also: the customer wants to change their own account details (address, phone number, email, name) and nothing is broken. This includes how-to questions about changing those details (e.g. "how do I change my phone number?"). _Not_ a hacked account (that is `security_and_fraud`).
- **`cosmetic_bugs`**: Visual or display problems that do not stop the customer from completing a task (e.g. dark theme not applying, misaligned layout).
- **`howto_and_feature_requests`**: A question about how to do something or a request for something the product does not offer yet (e.g. sorting the wishlist, different themes).
- **`other`**: Empty, too vague to understand, or fits none of the categories above. This includes a clear request that is outside what we can grant and is not a product feature (e.g. a competitor's price match).

## Priority list

A ticket gets exactly one category. Two steps decide which one.

**Step 1: the fault decides the category, not the request.** Ask where the fault is and who has to fix it. A refund request caused by a failed delivery is an `orders_and_shipping_updates` ticket, because fulfillment has to find out what went wrong and billing only returns the money afterward. A double charge is a `billing_and_refund` ticket, because the charge itself is the fault.

**Step 2: only if the ticket has several independent issues, the highest category in this list wins.** Issues are independent when one did not cause the other. This list picks a category. It is separate from urgency, which is judged in its own section below.

The one question behind every rank: **what is lost if this waits?** Higher means the loss is bigger, harder to undo, or blocks the customer from everything else.

1. **`security_and_fraud`**: Waiting can mean a taken-over account or stolen card and personal data. The loss is irreversible and a threat to the whole business.
2. **`billing_and_refund`**: Waiting means the customer's money is wrongly held, or they cannot pay at all (card declined, cannot add a card), which loses confirmed business. Recoverable, but money is involved.
3. **`features_broken`**: Waiting means customers cannot complete tasks such as checkout, so we lose business until it is fixed.
4. **`account_access_and_management`**: Waiting blocks the customer from everything else, including order tracking. No money or data is lost and recovery usually takes a few steps, which is why it ranks below the money categories.
5. **`orders_and_shipping_updates`**: Waiting delays an answer about a package or refund. Both are recoverable, and the customer can often check tracking themselves.
6. **`cosmetic_bugs`**: Waiting causes nothing harmful. The task can still be completed.
7. **`howto_and_feature_requests`**: Waiting costs nothing now. Questions can be answered later, and feature requests are weighed against how many customers ask for them.
8. **`other`**: Empty or too vague to act on, so there is nothing to lose by waiting. It also needs a human to read it.

**Worked examples (my test cases)**

- **#1:** The customer cannot log in and also asks about a delayed order. The two are independent, and the login failure blocks the tracking page that might explain the delay. `account_access_and_management` outranks `orders_and_shipping_updates`, so the category is `account_access_and_management`.
- **#2:** The customer got a possibly phishing "privacy protection" email and also has a 2FA problem. We check whether the email is phishing before helping with 2FA. `security_and_fraud` ranks first, so the category is `security_and_fraud`.
- **#6:** The customer was charged twice and also did not get an order confirmation. The double charge did not cause the missing confirmation, so they are independent. `billing_and_refund` outranks `orders_and_shipping_updates`, so the category is `billing_and_refund`.
- **#9 and #20 (Step 1, not Step 2):** Refund requests caused by a failed delivery. There is one fault, in fulfillment, so no ranking is needed and the category is `orders_and_shipping_updates`.
- **Lost phone (candidate eval case):** "I lost my phone, I have no backup codes, I can't log in." Category `account_access_and_management`, urgency `medium`, `needs_human: true`. No money or data is lost and there is no sign of takeover, so not `critical`. A person has to verify identity before restoring access, so it is flagged.
- **#25:** The customer asks why there is no font-size option. The product does not offer it, so this is a feature request, not a visual bug. The category is `howto_and_feature_requests`.

## Urgency

Urgency is determined strictly by **operational and business impact**, completely independent of the customer's emotional tone.

- **`critical`**: Customer is being charged double payments, the wrong amount was charged, a payment was made that the customer did not authorize, Account is hacked or taken over (including a lockout with signs of takeover, e.g. the account email or password was changed by someone else).
- **`high`**: Customer got the delivery email but didn't receive the package, shipping delay, missing order confirmation with no charge shown (the order may have failed, so possible lost business), A product page doesn't work for a region, Checkout and cart features doesn't work, Card is declining, cannot add a card to the account, customer reports a suspicious or possible phishing message (no confirmed compromise).
- **`medium`**: Customer forgot password, 2FA login related issues (including a lost 2FA device with no backup codes), locked out of the account with no self-service recovery and no signs of takeover.
- **`low`**: Customer information in the account change, new feature requests, cosmetic or non-essential features not working (e.g. dark theme), simple how-to questions (e.g. how to track an order).

**Tie-break rules**

- If a ticket contains several issues, urgency is the **highest** urgency among them (e.g. forgot password + late package = `high`).
- If a ticket is empty or too vague to understand (e.g. "This doesn't work"), urgency is `low` and it must be flagged for a human. Empty tickets should be rejected by code before calling the model. (This matches the vague-ticket trigger in "Need human rule".) This is the one exception to the next rule: with nothing known about the ticket there is nothing to rank, and the human flag covers the risk.
- **Refund requests: the cause sets the urgency, not the refund.** Judge the problem behind the request. Lost or delayed package: `high`. Money already taken for a cancelled or failed order and not returned: `high`. Broken or wrong item received: `medium`. Plain change of mind: `low` (and `needs_human`, as it is outside policy). A refund for a double or wrong charge follows that charge (`critical`).
- **Missing order confirmation depends on the charge.** Charged but no order: the charge is the fault, so the category is `billing_and_refund` and urgency is `critical` (money held). No charge and no order: `orders_and_shipping_updates`, `high` (possible lost business). Unclear whether a charge happened: pick the higher one (`critical`) and flag it, see "Expensive mistakes".
- **Vague wording is not the same as no problem.** If a real problem can be identified even from a short or badly written ticket (e.g. "charged twice pls help"), judge it as a normal ticket by that problem, and the category is not `other`. Only if no problem can be identified is it `low` + `needs_human` (the rule above).
- If the ticket clearly fits a category but you are unsure between two urgency levels, pick the higher one. See "Expensive mistakes".
- Tone never changes urgency. An angry customer with a forgotten password is still `medium`; a polite customer with a double charge is still `critical`.

## Sentiment

Sentiment is the **emotion the customer expresses in their words**. It does not depend on how serious the problem is. That is urgency's job, and the two are judged separately.

- **`positive`**: The customer expresses gratitude, praise or friendly enthusiasm. Being polite or calm is not enough, because that is `neutral`.
- **`neutral`**: The customer states the task or problem directly and shows no clear emotion. This includes polite, calm messages about serious problems, and tickets too vague to read any emotion from.
- **`negative`**: The customer expresses dissatisfaction, disappointment, frustration or impatience, but stays civil (e.g. "this is the third time I'm asking"). This includes civil statements of what they will do if it is not fixed (e.g. "I'll cancel my account", "I'll dispute this with my bank").
- **`angry`**: The customer uses hostile language: profanity aimed at us or the situation, personal attacks, or threats of harm or abuse. A civil statement of consequences is `negative`; the same statement with hostile wording is `angry`.

**Rules**

- **Emotion, not impact.** A calm message about phishing or a double charge is `neutral` (urgency will still be high or critical). A profane message about a cosmetic bug is `angry` (urgency will still be `low`).
- **Mixed emotions: pick the most negative one.** "Thanks for the help, but this is the second time my package is late" is `negative`. A wrongly calm label costs the agent more than a wrongly cautious one.
- **Judge the words, not the topic.** Do not guess how a customer "must" feel from what happened to them.
- **Describing a problem is not an emotion.** A plain report of a problem ("the picture is blurry") is `neutral`. Only expressed dissatisfaction, frustration or impatience makes it `negative`. So "the picture is blurry, thanks!!" is `positive`, but "thanks, but this is the second time it's blurry" is `negative`.

## Need human rule

Every ticket is read by a support agent. `needs_human: true` means the agent should not follow a standard reply: a person has to use judgment or authority, or has to check the ticket itself.

Set `needs_human: true` if **any** of these is true. Otherwise it is `false`.

- **Outside policy or terms.** The customer asks for something our policy and terms do not cover (e.g. a competitor's discount), so the model has no authority to answer.
- **Any `security_and_fraud` ticket.** A mistake here could cause real harm, and the model cannot tell whether a message was genuine (e.g. #2). The model has no access to our guides or policies, so it cannot know whether a security case is covered by a documented procedure.
- **Vague or empty.** The model cannot do anything useful, and a person has to ask the customer what they meant. These tickets are also category `other`.
- **Only a person can restore access.** The customer has no self-service recovery (e.g. lost 2FA device and no backup codes), so an agent must verify identity before restoring the account. The model cannot verify identity and has no authority to reset access.

**When unsure, set `true`.** See "Expensive mistakes".

## Expensive mistakes

- **Urgency:** A double charge labeled `low` sits at the bottom of the queue while the customer's money is held. A forgotten password labeled `critical` costs an agent a minute of attention. Calling a serious ticket "low" is much worse than calling a minor one "high". When unsure, pick the higher urgency.
- **Human flag:** A phishing report with `needs_human = false` might get a standard reply, which could cause real harm. A plain how-to question with `needs_human = true` costs one agent a few seconds. Missing a needed flag is worse than adding an unneeded one. When unsure, flag it.

## Who uses the output

Three consumers read every result, and each needs different fields.

- **Automated routing (code).** Reads the structured fields and acts without a person: `category` picks the team or queue, `urgency` sets the position in that queue, and `needs_human` decides whether the ticket goes to an agent for judgment instead of getting a standard reply. These fields must be exact values from the allowed lists, because code cannot interpret a near miss. This is why the output is validated.
- **Support agent (person).** Reads the ticket in their daily queue. `summary` lets them understand it without reading the full text, `next_action` tells them where to start, and `sentiment` tells them how to approach the customer. These fields are free text or soft signals, so a person can handle a small wording error, but they should still be short and accurate.

- **The eval (code).** Compares the output against the labeled tickets in `data/`, field by field. Fields with a fixed set of values (`category`, `urgency`, `needs_human`, `sentiment`) can be scored by exact match. Free text (`summary`, `next_action`) cannot, so it can't be measured the same way. This is why the fixed-value fields need precise definitions in this spec: if the right label can't be stated, the model can't be scored either.

Sentiment is for the agent's approach only. It must never feed into urgency or routing (see "Urgency").

### Output schema

Two layers. The **model** returns only the six triage fields. The **code** wraps that in a result with a `status` field, because only the code knows whether the API call, the validation or the input failed. The model never produces `status`, error codes or `retryable`.

Every result is one of two shapes, told apart by `status` (always present):

- **Success result** (`status: "success"`)

```json
{
  "status": "success",
  "ticket_id": "T-1042",
  "triage": {
    "category": "account_access_and_management",
    "urgency": "medium",
    "sentiment": "neutral",
    "needs_human": false,
    "summary": "User forgot password and cannot track their package's shipping status.",
    "next_action": "Trigger password reset link."
  }
}
```

- **Error result** (`status: "error"`)

```json
{
  "status": "error",
  "ticket_id": "T-1042",
  "error_code": "rate_limited",
  "retryable": true,
  "message": "The API rate limit was hit."
}
```

An error result has no `triage` object. A failed ticket has no category or urgency, and invented values would look like real routing data.

**Error codes** (my own fixed list, not HTTP codes; proposal, edit freely):

| `error_code`       | `retryable` | Meaning                                                              |
| ------------------ | ----------- | -------------------------------------------------------------------- |
| `rate_limited`     | `true`      | Too many requests. Retry after a wait.                               |
| `timeout`          | `true`      | No answer in time.                                                   |
| `api_unavailable`  | `true`      | Server error or overloaded.                                          |
| `invalid_output`   | `true`      | Model output failed the table below. Retry at most 2 times, then stop. |
| `output_truncated` | `false`     | Reply stopped at the `max_tokens` limit (`stop_reason: "max_tokens"`). My configuration is too small; a retry sends the same limit and fails the same way. Checked before parsing. |
| `bad_credentials`  | `false`     | API key missing or rejected. Configuration bug, not a ticket problem. |
| `model_not_found`  | `false`     | Wrong model ID. Configuration bug; retrying cannot help.             |
| `empty_ticket`     | `false`     | Code rejects the ticket before calling the model.                    |

The retry counts and wait times for the `true` codes are decided in Step 7.

**Batch behavior per error code (grouping only; the retry numbers come in Step 7).** Each ticket is its own API call, so position in the batch does not matter. What matters is whether the failure is about the whole run or about one ticket.

| Behavior | Codes | Why |
| -------- | ----- | --- |
| Stop the whole batch | `bad_credentials`, `model_not_found` | Every call will fail the same way. Continuing wastes calls and gives N identical error results. |
| Pause, retry, then continue | `rate_limited`, `timeout`, `api_unavailable` | Transient. They can hit any ticket, not only the first. A rate limit applies to the account, so the pause covers the whole batch (check for a `retry-after` value first). If retries keep failing, the server is probably down: stop the batch and report it. |
| Fail this ticket only, continue | `invalid_output` (after 2 retries), `empty_ticket` | The problem is that one ticket or reply. The other tickets are fine. The failed ticket goes to the human queue as "not triaged". |

Tickets that succeeded keep their results. A failed ticket gets an error result with no `triage` object, even if some of its fields were valid (see above).

`output_truncated` is not placed yet: it fails per ticket, but a flood of them means the config is wrong. See Open questions.

**Result vs. log.** The result is for code and the queue: this ticket failed, here is the code, and whether it is retryable. The log is for me, later: when it happened, `ticket_id`, `error_code`, `failed_fields`, and which retry attempt it was. That lets me spot patterns, e.g. "`urgency` fails often" means the prompt needs work. The same safety rule applies to the log: no ticket text, no model output, no secrets, because logs get copied and shared more easily than results. The full logging design is Step 13; for now the log is only noted to carry these fields. Not built yet.

An `invalid_output` error result also carries `failed_fields`:

```json
{
  "status": "error",
  "ticket_id": "T-1042",
  "error_code": "invalid_output",
  "retryable": true,
  "message": "The model output failed validation.",
  "failed_fields": ["urgency", "sentiment"]
}
```

**Rules for the error result**
- `message` is written by the code from a fixed text per code. It never contains ticket text, model output or secrets, because ticket text is untrusted and may hold personal data.
- `ticket_id` is always present, so a failure can be matched to its ticket.
- `failed_fields` is a list of field names that failed validation. It is a list because the model can get several fields wrong in one reply. It covers both a missing field and a wrong value, which is why it is not called `missed_field`.
- `failed_fields` exists **only** on `invalid_output`. On every other error code it is **omitted** (not an empty list), so the field's presence means "validation failed" and the schema stays predictable. On `invalid_output` it is always present. If the output was not parseable JSON at all (e.g. the model replied in plain prose), no field can be named and the list is empty.
- A reply cut off by the token limit is **not** `invalid_output`. The code checks `stop_reason` before parsing; if it is `max_tokens`, it returns `output_truncated` and never tries to parse the partial JSON. Truncation is a configuration fault, so it is not retried, and it has no `failed_fields`. A constant stream of `output_truncated` in the log means `max_tokens` is too low; an occasional one may be the model rambling.
- `failed_fields` holds only field names from the output schema below, never the bad value the model returned. A value such as `"urgent"` is model output and stays out, the same as `message`.

**What happens to a failed ticket (proposal).** It is never dropped or left unrouted. It goes to the human queue marked "not triaged", the same "when unsure, flag it" principle as `needs_human`. A silent failure is the expensive mistake.

The values in the JSON examples are examples only. The model returns exactly the six fields below inside `triage` and nothing else. Anything outside the rules below is invalid.

| Field         | Type    | Allowed values / limits                                                                                                                                                                               |
| ------------- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `category`    | string  | Exactly one of: `security_and_fraud`, `billing_and_refund`, `features_broken`, `orders_and_shipping_updates`, `account_access_and_management`, `cosmetic_bugs`, `howto_and_feature_requests`, `other` |
| `urgency`     | string  | Exactly one of: `critical`, `high`, `medium`, `low`                                                                                                                                                   |
| `sentiment`   | string  | Exactly one of: `positive`, `neutral`, `negative`, `angry`                                                                                                                                            |
| `needs_human` | boolean | `true` or `false` (a real boolean, not a string)                                                                                                                                                      |
| `summary`     | string  | 1-2 sentences, at most 200 characters, not empty. Facts from the ticket only.                                                                                                                         |
| `next_action` | string  | One concrete first step, at most 150 characters, not empty. Never promises a refund or an outcome.                                                                                                    |

Near misses (`"urgent"`, `"Critical"`, `"true"`) are invalid. Code does not fix them, because routing cannot interpret a near miss (see "Who uses the output").

# Journal

## Open questions (undecided, need my call)

- **Where does `output_truncated` go in batch behavior?** It is not retried and is a config fault, but a scattered few (model rambling) differ from a flood (`max_tokens` too low). Options to weigh: fail that ticket and continue, or stop the batch after N of them. Decide when designing the batch runner.

## Decisions

### Sentiment: "I'll cancel" and "I'll dispute this" are `negative`, not `angry`

- **Decision.** A civil statement of consequences ("I'll cancel my account", "I'll dispute this with my bank") is `negative`. It becomes `angry` only when the wording is also hostile (profanity, personal attack, threat of harm or abuse).
- **Why.** Sentiment measures the emotion in the words. A customer calmly saying what they will do next is dissatisfied, not hostile. If every "threat" counted as `angry`, the label would also catch civil messages and stop telling the agent how to approach the customer.
- **What it does not change.** A chargeback or cancellation threat does not raise urgency. Urgency comes from the impact of the problem itself.

### Security tickets and `needs_human`

- **Every `security_and_fraud` ticket is flagged `needs_human: true` for now.** My first idea was to flag only phishing and cases not covered by our guides, so the model could follow documented steps for the rest. But the project has no guides or policy documents, and the model cannot know a case is "covered" if it never sees the document. Building mock policies would be a new feature the guide does not ask for, and I would be testing against rules I invented.
- **Why this is safe:** a missed flag costs far more than an extra one (see "Expensive mistakes").
- **Revisit if** the project ever gives the model reference documents. Then the rule can be narrowed to phishing and uncovered cases.
- **Same weakness in "Outside policy":** the model has no policy text either, so it judges by common sense (e.g. a competitor's discount is obviously not ours to give). Fine for a first version; the eval will show how reliable it is.
- **Urgency is separate.** A hacked account is still `critical` whether or not it is flagged.

### #2 and #16: account-privacy / "lose your account" messages

- **#2 = `high`.** The customer got an email about "privacy protection" that may be phishing. Nothing is confirmed lost, so not `critical`. But a possible phishing report should not sit in the same queue as a forgotten password, and a human (security) should look at it, because the model cannot tell if the email was genuine. Added "suspicious or possible phishing message" to `high`; the highest-urgency-wins tie-break lifts the 2FA problem (`medium`) to `high`.
- **#16 = `medium`.** The site's own notice says "update your password or lose the account". Losing the account is a consequence of doing nothing, not something happening now, and a self-service fix exists (forgot-password flow).
- **Why not `critical` for #16 (reputation argument):** almost every ticket carries some reputation risk, so if that alone made something `critical`, the label would stop telling us what to handle first. Test I'm using for `critical`: harm is happening now, or it is irreversible and the customer cannot fix it themselves. #16 fails that test (no deadline given).
- **Spec change:** reworded "losing the account" to "locked with no self-service recovery" so it no longer matches #16. (Superseded: see "Lockouts and 2FA are `medium`" below.)

### Urgency for cases the first draft left out (2026-11-19)

- **Wrong amount charged: `critical`.** Same reason as a double charge: money is wrongly held.
- **Refund requests: the cause sets urgency.** The refund is only the request; the fault behind it is what matters, consistent with "the fault decides the category". Lost or delayed package `high`, money held after a cancelled or failed order `high`, broken or wrong item `medium`, change of mind `low`. The `medium` and `low` values are my own proposal and untested; the eval will show if they hold.
- **Missing order confirmation: `high`, or `critical` if charged.** I first wrote `critical` for every case, but my `critical` test (harm now, or irreversible and the customer cannot fix it) fails when no money is taken. No charge and no order means possible lost business, like a broken checkout, so `high`.
- **Vague but real problem.** If the problem can be identified, judge by it. Only if nothing can be identified is the ticket `low` + `needs_human`.

### Friend-test fixes (2026-11-23)

I had Claude label 8 invented tickets from the written spec only. We agreed on 3 of 8. The misses showed three spec gaps and one habit problem.

- **Account details how-to goes to `account_access_and_management`.** "How do I change my phone number?" fits both that category and `howto_and_feature_requests`. I chose account because the fault-and-owner test fits: it is an account matter. Also fixed a misplaced comma in the definition that made the inclusion read like part of the exclusion.
- **Clear but out-of-policy requests (e.g. price match) are `other`.** `other` said only "empty, vague, or fits none", but a price match is clear. It is not a product feature, so it is not `howto_and_feature_requests`. It is also `needs_human: true` under "Outside policy".
- **Mild complaint plus thanks.** A plain problem report is not an emotion, so it stays `neutral`, and gratitude can make the ticket `positive`. The "most negative wins" rule applies only when the customer expresses dissatisfaction.
- **Habit.** I left `needs_human` blank on most tickets. Every labeled ticket needs an explicit `true` or `false`.
- **Not tested.** I did not run a second friend test on these edits. Revisit if the eval shows disagreement on these cases.

### Lockouts and 2FA are `medium`; takeover stays `critical`

- **Decision (2026-11-19).** Locked out with no self-service recovery, and any 2FA problem (including a lost device with no backup codes), are `medium`. `critical` keeps only money harm and hacked or taken-over accounts, including a lockout with signs of takeover (account email or password changed by someone else).
- **Why.** No money or data is lost, and an agent can restore access, so the harm is recoverable. This matches the ranking reason for `account_access_and_management` and my `critical` test (harm happening now, or irreversible and the customer cannot fix it). It also removes the earlier contradiction where "locked with no self-service recovery" (`critical`) overlapped "2FA login issues" (`medium`).
- **Risk I accepted.** A lockout can be a takeover in disguise. Takeover signs make it `security_and_fraud` and `critical`, so the model must look for them and not stop at "can't log in". The eval needs a ticket for this.
- **New `needs_human` trigger:** "Only a person can restore access", because identity must be verified by an agent. The lost-phone ticket is the example.
