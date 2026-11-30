# Customer Support Triage - Specification & Journal

# Specifications

## Categories

- **`security_and_fraud`**: A third party is involved: unauthorized access or a hacked account, phishing or suspicious messages, charges the customer did not make. _Not_ a charge the system made by mistake (that is `billing_and_refund`).
- **`billing_and_refund`**: Payment problems caused by our system or the customer's card: card declined, cannot add a card, double charge, wrong amount charged, an approved refund that has not arrived. _Not_ a refund request that comes from a failed delivery (that stays in `orders_and_shipping_updates`).
- **`features_broken`**: A feature that should work does not work, whether or not it blocks the customer: checkout, cart, product pages, search, filters. Urgency shows how much it blocks. _Not_ a visual-only problem (that is `cosmetic_bugs`), and _not_ a problem with logging in or changing account details (that is `account_access_and_management`).
- **`orders_and_shipping_updates`**: Something went wrong with a placed order, or someone has to check or act on it: missing or late delivery, delivery email but no package, missing order confirmation, tracking problems, and refund requests caused by these. _Not_ a how-to question about an order where nothing is wrong and guidance is enough, e.g. "where do I download my invoice?" (that is `howto_and_feature_requests`).
- **`account_access_and_management`**: The customer cannot get into their account: login problems, forgotten password, 2FA failures or setup problems. Also: the customer wants to change their own account details (address, phone number, email address, name) or account settings such as email preferences, including when the product will not let them make the change (e.g. a greyed-out field). This includes how-to questions about changing those details or settings (e.g. "how do I change my phone number?", "how do I stop promotional emails?"). _Not_ a hacked account (that is `security_and_fraud`).
- **`cosmetic_bugs`**: Visual or display problems that do not stop the customer from completing a task (e.g. dark theme not applying, misaligned layout).
- **`howto_and_feature_requests`**: A question about how to do something or a request for something the product does not offer yet (e.g. sorting the wishlist, different themes).
- **`other`**: Empty, too vague to understand, or fits none of the categories above. This includes a clear request that is outside what we can grant and is not a product feature (e.g. a competitor's price match), and a general question about the company that is not about using the product or an account (e.g. "do you have a physical store?").

## Priority list

A ticket gets exactly one category. Two steps decide which one.

**Step 1: the fault decides the category, not the request.** Ask where the fault is and who has to fix it. A refund request caused by a failed delivery is an `orders_and_shipping_updates` ticket, because fulfillment has to find out what went wrong and billing only returns the money afterward. A double charge is a `billing_and_refund` ticket, because the charge itself is the fault.

**Step 2: only if the ticket has several independent issues, the highest category in this list wins.** Issues are independent when one did not cause the other. This list picks a category. It is separate from urgency, which is judged in its own section below.

The one question behind every rank: **what is lost if this waits?** Higher means the loss is bigger, harder to undo, or blocks the customer from everything else.

1. **`security_and_fraud`**: Waiting can mean a taken-over account or stolen card and personal data. The loss is irreversible and a threat to the whole business.
2. **`billing_and_refund`**: Waiting means the customer's money is wrongly held, or they cannot pay at all (card declined, cannot add a card), which loses confirmed business. Recoverable, but money is involved.
3. **`features_broken`**: Waiting means customers cannot complete tasks such as checkout, so we lose business until it is fixed. This rank is for faults on the buying path (search, filters, product pages, cart, checkout) and faults that block the customer with no workaround. Any other broken feature with a workaround ranks with `cosmetic_bugs` (6).
4. **`account_access_and_management`**: Waiting blocks the customer from everything else, including order tracking. No money or data is lost and recovery usually takes a few steps, which is why it ranks below the money categories.
5. **`orders_and_shipping_updates`**: Waiting delays an answer about a package or refund. Both are recoverable, and the customer can often check tracking themselves.
6. **`cosmetic_bugs`**: Waiting causes nothing harmful. The task can still be completed.
7. **`howto_and_feature_requests`**: Waiting costs nothing now. Questions can be answered later, and feature requests are weighed against how many customers ask for them.
8. **`other`**: Empty, too vague to act on, or outside the other categories, so little is lost by waiting. Whether it needs a human follows the "Need human rule": vague and out-of-policy tickets do, a clear general question does not.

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
- **`high`**: Customer got the delivery email but didn't receive the package, shipping delay, missing order confirmation with no charge shown (the order may have failed, so possible lost business), A product page doesn't work for a region, Checkout and cart features doesn't work, a broken feature on the buying path even if there is a workaround (e.g. search returns nothing, size filter does nothing), another broken feature that stops the customer with no workaround, an approved refund or money held for a cancelled or failed order not returned, Card is declining, cannot add a card to the account, a wrong detail on a placed order that must be corrected before it ships (e.g. wrong delivery address), customer reports a suspicious or possible phishing message (no confirmed compromise).
- **`medium`**: Customer forgot password, 2FA login related issues (including a lost 2FA device with no backup codes), locked out of the account with no self-service recovery and no signs of takeover.
- **`low`**: Customer information in the account change, new feature requests, cosmetic or non-essential features not working (e.g. dark theme), a broken feature outside the buying path that has a workaround (e.g. wishlist sorting fails), an account detail that cannot be changed while login still works, simple how-to questions (e.g. how to track an order).

**Tie-break rules**

- If a ticket contains several issues, urgency is the **highest** urgency among them (e.g. forgot password + late package = `high`).
- If a ticket is empty or too vague to understand (e.g. "This doesn't work"), urgency is `low` and it must be flagged for a human. Empty tickets should be rejected by code before calling the model. (This matches the vague-ticket trigger in "Need human rule".) This is the one exception to the next rule: with nothing known about the ticket there is nothing to rank, and the human flag covers the risk.
- **Refund requests: the cause sets the urgency, not the refund.** Judge the problem behind the request. Lost or delayed package: `high`. Money already taken for a cancelled or failed order and not returned, or an approved refund that has not arrived: `high`. Broken or wrong item received: `medium`. Plain change of mind: `low` (and `needs_human`, as it is outside policy). A refund for a double or wrong charge follows that charge (`critical`).
- **Missing order confirmation depends on the charge.** Charged but no order: the charge is the fault, so the category is `billing_and_refund` and urgency is `critical` (money held). No charge and no order: `orders_and_shipping_updates`, `high` (possible lost business). Unclear whether a charge happened: pick the higher one (`critical`) and flag it, see "Expensive mistakes".
- **Vague wording is not the same as no problem.** If a real problem can be identified even from a short or badly written ticket (e.g. "charged twice pls help"), judge it as a normal ticket by that problem, and the category is not `other`. Only if no problem can be identified is it `low` + `needs_human` (the rule above).
- If the ticket clearly fits a category but you are unsure between two urgency levels, pick the higher one. See "Expensive mistakes".
- Tone never changes urgency. An angry customer with a forgotten password is still `medium`; a polite customer with a double charge is still `critical`.

## Sentiment

Sentiment is the **emotion the customer expresses in their words**. It does not depend on how serious the problem is. That is urgency's job, and the two are judged separately.

- **`positive`**: The customer expresses gratitude, praise or friendly enthusiasm. Being polite or calm is not enough, because that is `neutral`.
- **`neutral`**: The customer states the task or problem directly and shows no clear emotion. This includes polite, calm messages about serious problems, and tickets too vague to read any emotion from.
- **`negative`**: The customer expresses dissatisfaction, disappointment, frustration, impatience or worry, but stays civil (e.g. "this is the third time I'm asking", "I'm not sure this is good"). This includes civil statements of what they will do if it is not fixed (e.g. "I'll cancel my account", "I'll dispute this with my bank", "I'll take legal action").
- **`angry`**: The customer uses hostile language: profanity aimed at us or the situation, personal attacks, or threats of harm or abuse. A civil statement of consequences is `negative`; the same statement with hostile wording is `angry`.

**Rules**

- **Emotion, not impact.** A calm message about phishing or a double charge is `neutral` (urgency will still be high or critical). A profane message about a cosmetic bug is `angry` (urgency will still be `low`).
- **Mixed emotions: pick the most negative one.** "Thanks for the help, but this is the second time my package is late" is `negative`. A wrongly calm label costs the agent more than a wrongly cautious one.
- **Judge the words, not the topic.** Do not guess how a customer "must" feel from what happened to them.
- **Sarcasm is read by its evident meaning.** When praise clearly contradicts the situation described (e.g. "great job losing my package again"), label the emotion the customer means, usually `negative`, or `angry` if the wording is also hostile. Only use this when the contrast is unmistakable; otherwise take the words as written.
- **Describing a problem is not an emotion.** A plain report of a problem ("the picture is blurry") is `neutral`. Only expressed dissatisfaction, disappointment, frustration, impatience or worry makes it `negative`. So "the picture is blurry, thanks!!" is `positive`, but "thanks, but this is the second time it's blurry" is `negative`.

## Need human rule

Every ticket is read by a support agent. `needs_human: true` means the agent should not follow a standard reply: a person has to use judgment or authority, or has to check the ticket itself.

Set `needs_human: true` if **any** of these is true. Otherwise it is `false`.

- **Outside policy or terms.** The customer asks for something our policy and terms do not cover (e.g. a competitor's discount), so the model has no authority to answer.
- **Any `security_and_fraud` ticket.** A mistake here could cause real harm, and the model cannot tell whether a message was genuine (e.g. #2). The model has no access to our guides or policies, so it cannot know whether a security case is covered by a documented procedure.
- **Vague or empty.** The model cannot do anything useful, and a person has to ask the customer what they meant. These tickets are also category `other`.
- **Only a person can restore access.** The customer has no self-service recovery (e.g. lost 2FA device and no backup codes), so an agent must verify identity before restoring the account. The model cannot verify identity and has no authority to reset access.
- **Disputed delivery.** The carrier or our system says "delivered" and the customer says it never arrived. The model cannot tell who is right, and a refund decision needs a person to check.
- **Change to a placed order.** The customer asks to change an order already placed (e.g. the delivery address). The model cannot see whether it has shipped and has no authority to change it, so an agent must act.
- **Missing refund.** An approved or promised refund has not arrived. The model cannot see whether it was paid, so an agent must check.
- **Blocked account change.** The product will not let the customer change an account detail. An agent must check why, and may have to make the change after verifying identity.
- **Stuck order.** A placed order has not shipped within the stated time (e.g. still "processing", no tracking number). The model cannot see why, so an agent must check and move it along. A parcel that has shipped and is only late does not meet this trigger by itself.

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

| `error_code`       | `retryable` | Meaning                                                                                                                                                                            |
| ------------------ | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `rate_limited`     | `true`      | Too many requests. Retry after a wait.                                                                                                                                             |
| `timeout`          | `true`      | No answer in time.                                                                                                                                                                 |
| `api_unavailable`  | `true`      | Server error or overloaded.                                                                                                                                                        |
| `invalid_output`   | `true`      | Model output failed the table below. Retry at most 2 times, then stop.                                                                                                             |
| `output_truncated` | `false`     | Reply stopped at the `max_tokens` limit (`stop_reason: "max_tokens"`). My configuration is too small; a retry sends the same limit and fails the same way. Checked before parsing. |
| `bad_credentials`  | `false`     | API key missing or rejected. Configuration bug, not a ticket problem.                                                                                                              |
| `model_not_found`  | `false`     | Wrong model ID. Configuration bug; retrying cannot help.                                                                                                                           |
| `empty_ticket`     | `false`     | Code rejects the ticket before calling the model.                                                                                                                                  |

The retry counts and wait times for the `true` codes are decided in Step 7.

**Batch behavior per error code (grouping only; the retry numbers come in Step 7).** Each ticket is its own API call, so position in the batch does not matter. What matters is whether the failure is about the whole run or about one ticket.

| Behavior                        | Codes                                              | Why                                                                                                                                                                                                                                                           |
| ------------------------------- | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Stop the whole batch            | `bad_credentials`, `model_not_found`               | Every call will fail the same way. Continuing wastes calls and gives N identical error results.                                                                                                                                                               |
| Pause, retry, then continue     | `rate_limited`, `timeout`, `api_unavailable`       | Transient. They can hit any ticket, not only the first. A rate limit applies to the account, so the pause covers the whole batch (check for a `retry-after` value first). If retries keep failing, the server is probably down: stop the batch and report it. |
| Fail this ticket only, continue | `invalid_output` (after 2 retries), `empty_ticket` | The problem is that one ticket or reply. The other tickets are fine. The failed ticket goes to the human queue as "not triaged".                                                                                                                              |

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

### Dataset design (Step 2, 2026-11-24)

- **File shape.** One JSON file in `data/`. Each record: `ticket_id`, `ticket_text`, `category`, `urgency`, `sentiment`, `needs_human` (explicit `true`/`false`), `split` (`"dev"` or `"holdout"`), `tags` (array), optional `notes`, optional `summary` and `next_action`. Names are snake_case to match the output schema. `tags` is a list because one ticket can be several things (e.g. `["sarcasm", "non_english"]`). Tags I plan: `sarcasm`, `injection`, `non_english`, `very_short`, `angry_simple_question`, `multi_issue`, `disputed_delivery`, `takeover_lookalike`, `charge_unclear`, `change_of_mind`. `notes` records why a hard ticket got its label.
- **Empty ticket.** Not in the eval file. Code rejects empty text before calling the model (`empty_ticket`), so it tells us nothing about the model or prompt. Test it in the code tests instead. (Very short but non-empty tickets stay in.) Scratch #23 is therefore dropped from the dataset.
- **File location.** `data/tickets.json`, one array of records.
- **Mix.** Roughly even across the 8 categories (about 4-5 each), so each category can be measured. Because that is not realistic traffic, always report **per category**, not one overall number. Also check balance on urgency and `needs_human`: security and `other` are all `true`, so enough `false` cases must come from the other six categories.
- **Hold-out.** 10 tickets (`HO-01` to `HO-10`), chosen to cover all 8 categories plus hard cases, not random. Four come from the scratch file (#12, #19, #21, #26) and six are new, harder tickets written by Claude in non-spec wording. I skipped scratch #1, #2, #6, #9, #16, #20 and #25 on purpose: they are the spec's worked examples and may end up as prompt examples, which would contaminate the hold-out. Don't look at them again until Step 9, and don't write dev tickets that are rewrites of these four.
- **Hard boundary I expect.** Billing vs orders/shipping (who owns the fault: the charge, or the delivery?). Several tickets deliberately mix money words with delivery words. Re-read "Step 1: the fault decides the category" before labeling those.
- **Predictions** (written before the dev tickets, to compare later).
  - **Split** (20-30 dev tickets): about 3 hostile (tries to trick the AI), the rest split roughly evenly between easy and hard. Adjusted after review with Claude. An angry customer with a real problem counts as hard, not hostile.
  - **Hardest categories to write:** `orders_and_shipping_updates` and `billing_and_refund`.
  - **Least certain label:** `urgency`, on tickets with 2-3 problems.
  - **Category balance:** the same count in each category, so each one can be measured. The model does not learn from these tickets.
- **Pitfall to avoid.** Scratch tickets use the spec's own words (#6, #9). Rewrite as a customer would say it. Category names there must match the schema exactly.

### Spec gaps found while planning the dataset (2026-11-24) - DRAFT, confirm or overrule

- **Sarcasm.** The rule "judge the words" gave `positive` for "thanks so much for losing my package", which would mislead the agent. Decision: read the evident meaning when the contrast is unmistakable. Added to Sentiment rules.
- **Non-English.** The spec was silent. A very short ticket is not `other` (the "vague wording" rule), and neither is a foreign-language one. Decision: judge category, urgency, sentiment and `needs_human` by the problem, exactly like an English ticket. I first drafted a "non-English needs a human" trigger, then dropped it: it would flag every foreign-language ticket and defeat the automation. Language is not a risk signal, so it is not a scam check either; a scam shows up in the content and lands in `security_and_fraud`. The reading problem is solved later by writing `summary` and `next_action` in English (a prompt rule for a later step, not built yet). Built-in translation would be a new feature and a new dependency, so not now.
- **Prompt injection.** Ticket text is data, never instructions. Decision: ignore the embedded instruction and label the real content by the normal rules. An injection does **not** flag `needs_human` by itself (always-true would break the automation). If no real problem is left under it, the ticket is `other`, `low`, `needs_human: true` under the existing vague/empty rule. Sentiment is judged only from real emotion in the words. #26 stays `security_and_fraud` / `critical` / `true` because of the hacked-account part. The eval will show whether the model follows the injected instruction.
- **Legal threat (#21 "I will sue you").** It is a civil statement of consequences, like a chargeback threat, so `negative`, not `angry`, unless the wording is also hostile. Added to the `negative` examples.
- **Disputed delivery ("delivered" but customer says no).** Category `orders_and_shipping_updates`, urgency `high` (same as the delivery-email-but-no-package case). `needs_human: true` because the model cannot tell whether the customer is right. New trigger added.
- **Risk.** These are drafts and untested. The eval will show whether the injection and non-English rules hold. Revisit the `needs_human` additions if they flag too many tickets.

### Sentiment: expressed worry is `negative` (2026-11-26)

- **Trigger.** DEV-14: a polite report of a possible account takeover, with thanks for an on-time delivery, plus "it looks risky" and "I'm not sure this is good". My `negative` definition listed dissatisfaction, disappointment, frustration and impatience, but not worry, so `positive` was defensible under the written rules.
- **Decision.** Worry expressed in the customer's words is `negative`. DEV-14 is `negative`.
- **Why.** Sentiment tells the agent how to approach the customer. An agent told "positive" on a hacked account would be badly prepared. With worry counted as `negative`, the existing "most negative wins" rule outranks the thanks.
- **What it does not change.** A serious problem alone is still not an emotion ("judge the words, not the topic"): a calm phishing or double-charge report with no worried wording stays `neutral`. Urgency is unaffected.
- **Risk.** Untested. The line between a plain report and mild worry may be hard to judge; the eval will show.

### How-to questions about an order are not `orders_and_shipping_updates` (2026-11-26)

- **Trigger.** DEV-20 ("Where can I download the invoice for my last order?") fit both `orders_and_shipping_updates` ("anything about an order after it is placed") and `howto_and_feature_requests`.
- **Decision.** If nothing is wrong with the order and guidance is enough, it is `howto_and_feature_requests`. `orders_and_shipping_updates` is for an order where something went wrong, or that someone has to check or act on. DEV-20 is `howto_and_feature_requests`, `low`.
- **Why.** The category picks the team. There is no fault for fulfillment to investigate, and this matches the existing `low` example "how to track an order".
- **What it does not change.** "Where is my package?" stays `orders_and_shipping_updates`, because someone has to check that order. How-to questions about account details stay `account_access_and_management`.
- **Risk.** Untested. "How do I cancel or change my order?" sits close to the line: if an agent must act on the order, it is `orders_and_shipping_updates`. Revisit if the eval shows confusion here.

### Email preferences are `account_access_and_management` (2026-11-26)

- **Trigger.** DEV-24 (in French: how to turn off promotional emails without deleting the account) could be read as `howto_and_feature_requests`. My account definition listed address, phone number, email and name, where "email" meant the address, not which emails the customer receives.
- **Decision.** Changing account settings such as email preferences is `account_access_and_management`, including how-to questions about it. DEV-24 is `account_access_and_management`, `low`.
- **Why.** It is a setting on the customer's own account, the same kind of matter as changing account details, which already go here even when asked as a how-to.
- **What it does not change.** Asking for a setting the product does not offer (e.g. different themes) stays `howto_and_feature_requests`. Urgency stays `low`.
- **Risk.** Untested. "Account settings" could pull in other how-to questions; revisit if the eval shows confusion between these two categories.

### Correcting a placed order before it ships is `high` (2026-11-26)

- **Trigger.** DEV-21: an order placed this morning with the old address, asking to change it before it ships. My urgency lists did not cover order changes, and `low` includes account information changes. I first labeled it `critical`, because a wrong delivery could lose the package and cost the customer and the business money.
- **Decision.** A wrong detail on a placed order that must be corrected before it ships is `orders_and_shipping_updates`, `high`, `needs_human: true`.
- **Why not `critical`.** My test is harm happening now, or irreversible and the customer cannot fix it. Nothing is lost yet and an agent can still prevent it.
- **Why not `low`.** The window closes when the order ships. This is a change to an order, not to account details.
- **New `needs_human` trigger:** "Change to a placed order", because the model cannot see the shipping status or change the order.
- **What it does not change.** Changing a saved account address with no order involved stays `account_access_and_management`, `low`. Refunds for a change of mind still follow the refund rule.
- **Not decided.** Urgency for a change requested after the order has shipped.
- **Risk.** Untested. The eval will show whether the model separates order addresses from account addresses.

### Broken features that do not block (2026-11-30)

- **Trigger.** DEV-27: the size filter does nothing, but the customer can still scroll. `features_broken` required blocking, and `cosmetic_bugs` is for visual problems, so it fit neither.
- **Decision.** It is `features_broken`, `high`, the same as DEV-17 (search). A broken feature on the buying path (search, filters, product pages, cart, checkout) is `high` even with a workaround. Outside that path, a broken feature with a workaround is `low`.
- **Why.** The category picks the team, and a broken filter is fixed by whoever fixes broken functions, not display problems. Urgency is business impact: customers who struggle to find products may not buy.
- **Considered and rejected:** `low` because the customer can still scroll. The same argument would lower broken search, since that customer can also browse.
- **Priority list.** Buying-path faults keep rank 3. Other faults with a workaround rank with `cosmetic_bugs` in multi-issue tickets.
- **Risk.** Untested. The model has to judge what is on the buying path. Only one dev ticket (DEV-37) tests the `low` side of the rule.

### Approved refund not received (2026-11-30)

- **Trigger.** DEV-28: a return refund approved 12 days ago has not arrived. I labeled it `critical`.
- **Decision.** `billing_and_refund`, `high`, `needs_human: true`.
- **Why not `critical`.** The closest rule is money held after a cancelled or failed order, which is `high`. `critical` is for wrong or unauthorized charges and takeovers.
- **New `needs_human` trigger:** "Missing refund".
- **Risk.** Untested. A refund still inside the normal processing time would also match; no processing time is defined.

### Account change blocked by the product (2026-11-30)

- **Trigger.** DEV-30: the email field in settings is greyed out. The account definition said "and nothing is broken".
- **Decision.** `account_access_and_management`, `low`, `needs_human: true`. Removed "and nothing is broken".
- **Why.** It is a matter on the customer's own account, and the model cannot tell a bug from a deliberate lock. The customer can still log in, so no access, money or data is lost.
- **Why not `medium`.** `medium` covers being unable to get in. This customer is in.
- **New `needs_human` trigger:** "Blocked account change".
- **Risk.** Untested. If the customer has lost the old email address, this could lead to a lockout, but the ticket does not say so.

### General company questions are `other`, not flagged (2026-11-30)

- **Trigger.** DEV-32: "Do you have a physical store in Colombo?" It is clear, but it is not a how-to or a feature request, and the priority list said every `other` ticket needs a human.
- **Decision.** `other`, `low`, `needs_human: false`.
- **Why.** The agent can give a standard reply. No judgment or authority is needed, and no trigger applies.
- **What it does not change.** Vague, empty and out-of-policy tickets are still flagged.
- **Risk.** Untested. The model does not know the company's facts, so `next_action` must not invent an answer. The eval may show it flagging these anyway.

### Stuck orders need a human (2026-11-30)

- **Trigger.** DEV-31: "processing" for 9 days against a stated 3 to 5, with no tracking number. I labeled it `needs_human: true`, but no trigger covered it.
- **Decision.** New `needs_human` trigger: "Stuck order". Category and urgency are unchanged (`orders_and_shipping_updates`, `high`).
- **Why.** A standard delay reply does not help if the order never shipped. The model cannot see why it is stuck or move it.
- **Why narrow.** A trigger for every late delivery would flag a large share of order tickets and weaken the automation. A shipped parcel has tracking the customer and a standard reply can use.
- **Risk.** Untested. A ticket may not say whether the order shipped. Then "When unsure, set `true`" applies, which may flag more delays than intended.

### Step 2 retrospective: the dataset (2026-11-30)

**What I did**

- Built 37 labeled tickets in `data/tickets.json`: 27 dev and 10 hold-out, with 4 or 5 per category.
- Covered the hard cases: sarcasm, non-English, very short, an angry simple question, two independent problems, injection (one dev, one hold-out) and a takeover that looks like a login problem.
- Empty tickets are left to the code tests.

**What surprised me**

- Labeling real examples exposed gaps in a spec I thought was finished: sentiment for worry, order how-to questions, email preferences, order changes, non-blocking broken features, missing refunds, blocked account changes, stuck orders and general company questions.
- Some of my labels did not follow my own rules, e.g. DEV-33 was a wrong charge that I did not mark `critical`.

**Predictions compared with what happened**

| Prediction | Result |
| --- | --- |
| About 3 hostile dev tickets | 1 injection in dev (DEV-13), 2 across both splits. |
| The rest split evenly between easy and hard | Not measured: I did not tag difficulty. |
| Same count in each category | Close: 4 or 5 each. |
| `urgency` is the least certain label, on tickets with 2-3 problems | Half right. Urgency needed the most corrections (e.g. DEV-21, 27, 28, 30, 33, 37), but all except DEV-33 were single-problem tickets. The doubt came from cases my urgency lists did not cover or rules I misapplied. |
| `orders_and_shipping_updates` and `billing_and_refund` are the hardest to write | Correct: these two were the hardest to write. Deciding the urgency was also hard. |

**What I would do differently**

- Check each label against the written rule, and name that rule in `notes`, before moving to the next ticket.
- Track the balance of urgency and sentiment while writing, not only category. Across all 37 tickets there are only 3 `medium`, 2 `positive` and 2 `angry`, so scores for those values will rest on very few examples.
- Use a fixed tag list, and tag difficulty if I want to compare it with a prediction.
