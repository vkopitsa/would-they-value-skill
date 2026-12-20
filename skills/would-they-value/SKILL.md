---
name: would-they-value
description: Simulated value research. AI personas from the groups you name say how much a product, feature, service or idea is worth to them. The skill shows how much each group values it, which benefits matter most, and an optional fair-price range. It uses the Semantic Similarity Rating (SSR) method. Use it for "how valuable is this to parents vs students?", "which features matter most to whom?", or "is this problem important enough?". It needs no code, embeddings or external libraries.
license: MIT
---

# would-they-value: how much is it worth, and to whom?

This skill measures **perceived value and importance by group**. It is a sibling of `would-they-buy`. It uses the same method, the Semantic Similarity Rating (SSR) method of Maier et al. (arXiv:2510.08338), but asks a different question:
- `would-they-buy` asks: "Would you buy it?"
- `would-they-value` asks: "How much does this matter to you, and why?"

Core rule: **never ask an LLM for a number.** Get a free-text reaction, then map the text onto a 1–5 scale as a probability distribution, by its similarity to 6 sets of anchor statements.

Read `references/anchor-sets.md` before Stage 3. Use `references/report-template.md` for Stage 5.

## What you get

1. **Value score per group** (1–5): how much each group values the thing. This is the headline.
2. **Benefit importance per group** (optional): which features or benefits matter most to each group, ranked.
3. **Fair-price range per group** (optional, exploratory): what each group says it would be worth in money.
4. **Why**: the drivers of value, the reasons it is not valued, and short quotes for each group.

## Modes

| Mode | Trigger | Behavior |
|---|---|---|
| **Full** (default) | "How valuable is this for …" | Ask the Stage 0 questions. 4 personas per group (at least 2 groups), 2 answers each. |
| **Quick** | "Quick read", or nobody to answer | 3 personas per group, 1 answer each, value scale only. Mark the result **directional**. |
| **Features** | A list of 3–6 features or benefits | Each persona talks about every item. The result is an importance ranking per group. |

## Stage 0: Scope

Ask the user these questions together (in one structured-question call if your agent has one):
1. **Thing to value:** what it is, and what it does for the person. Leave the price out unless the user wants "value for money".
2. **Groups:** the 2–5 groups of people to compare, for example "new parents, students, retirees". If the user names only one group, add a contrast group and say why.
3. **What to measure:** value (default), importance of the problem, benefit importance (Features mode), and whether to add the fair-price question.
4. **Reference (optional):** the solution that people use today, or a known product. If the user names one, run it with the same personas. Then report how much more or less each group values the new thing than the reference. A relative result is more reliable than an absolute score, because synthetic respondents are less positive than real ones.
5. **Price shown?** Default no. Without a price, people say how much the *benefit* matters. With a price, the answer becomes "value for money", which is closer to a buying decision (use `would-they-buy` for that).

If the user is not there, take the most reasonable reading, state it at the top of the report, and continue.

## Stage 1: Personas per group

For each group, build at least 4 personas (Quick: 3). Vary them **inside** the group, so the group score is not one stereotype:
- **Demographics:** age, household income, location, occupation. The method reproduces age and income effects well. Do not rely on gender, ethnicity or region. The paper found that the model did not reproduce those effects well.
- **Context:** current situation, how they handle the need today, what it costs them now (time, money, stress).
- **Need strength:** low / medium / high. Spread it inside each group, about 25 / 50 / 25.
- **Skepticism:** low / medium / high.

Give IDs per group (G1-P01 …). Keep the persona table. The judge never sees it.

## Stage 2: Free-text answers (isolated sub-agents)

Spawn one isolated sub-agent (for example the Task/Agent tool in Claude Code, or your agent's equivalent) for **each persona × answer**. Each sub-agent sees only its own persona and the thing. If your agent has no sub-agents, use a separate prompt with no shared history for each one. Never write several personas' answers in one context. Spawn them all in one message, so they run in parallel.

**Answer 1 prompt (value):**

> You are taking part in a product research study. You are [name], [age], [occupation], living in [location], household income [income]. [2–3 sentences: situation, how you handle this need today, what it costs you now.] You tend to be [skepticism] skeptical of new things.
>
> You are shown this:
> [Description of the thing. Price only if the user chose "value for money".]
>
> How much value would this have for you personally? Reply briefly in your own words, as yourself, in 2–4 sentences (under 80 words). Say what would make it valuable to you and what limits its value. Focus on how much it matters to you, not on whether you would buy it. Do not give a number, score or rating. Do not open with a filler word such as "Honestly". Do not use any tools.

**Answer 2 prompt (value, other wording):** same persona and thing, then:

> How much would this matter in your life? Answer as yourself in your own words, 2–4 sentences, under 80 words: what makes it worth something to you and what makes it worth less. Focus on how much it matters to you, not on whether you would buy it. No numbers, scores or ratings. Do not open with a filler word such as "Honestly". Do not use any tools.

**Importance scale:** to measure the importance of the *problem* instead, replace the question with "How important is it for you to solve [problem]?" (answer 2: "How much does [problem] matter in your life right now?").

**Features mode:** one sub-agent per persona × answer, listing all items:

> […persona and thing…] Here are some things it does. (A) [benefit]. (B) [benefit]. (C) [benefit]. For each one, say in one or two sentences how much it would matter to you and why. Label each part with its letter. No numbers, scores or rankings. Do not open with a filler word such as "Honestly". Do not use any tools.

Shuffle the order of the items for each persona, so position does not bias the answers. Split each answer into one text per item before Stage 3.

**Fair-price question (optional, a separate sub-agent per persona):**

> […persona and thing, without a price…] If this were available, what would it be fair to pay for it, and why? Answer in 1–3 sentences, in your own words, as yourself. You may name an amount or a range. Do not use any tools.

Rules:
- **Images:** if the thing has an image and your sub-agents can see images, give the image to every respondent. In the paper, a text-only concept gave slightly worse results.
- If a value answer contains a number or rating, discard it and run it again.
- Store each answer as `{id, group, persona, answer, text}`.

## Stage 3: Blind similarity rating

### 3a. Prepare
- Shuffle all value or importance texts, across groups, and give them neutral IDs (R01 …).
- Remove group and persona details. Mask words that reveal the group only when they are not part of the reason. For example, keep "as a student", because the reason matters, but mask a name.
- Remove stock openers ("Honestly,", "To be honest,"). Keep the original text for the report quotes.

### 3b. Judge
Spawn a judge sub-agent for each batch of up to 12 texts. Give it the texts and all 6 anchor sets of the scale from `references/anchor-sets.md`.

> For each response below, rate how semantically similar it is to EACH anchor statement in EACH anchor set, on a 0.00–1.00 scale. 1.00 means the response expresses the same stance. 0.00 means it is unrelated or opposite. Rate each anchor on its own merits. Do not decide a "score" for the response first, and do not make the ratings in one set add up to anything. Output a table: response_id, set_id, sim_1, sim_2, sim_3, sim_4, sim_5.

In Features mode, each item-text is one response.

### 3c. Similarities to a probability distribution (PMF)
For each response and each anchor set, with similarities s₁…s₅:
1. `m = min(s₁…s₅)`
2. `p_k = (s_k − m) / Σ_j (s_j − m)`. If all s are equal, use 0.2 each.
3. Average the 6 per-set PMFs. That is the response's PMF.

Do the arithmetic with a shell or calculator tool if one is available, using no extra packages. Otherwise, work one response at a time and check that each PMF sums to 1.00.

### 3d. Fair-price extraction (if used)
A judge reads each fair-price answer and extracts the amount. Use one number, or the middle of a range, in one currency and per period ("per month", "one-time"). If the answer gives no amount ("I wouldn't pay anything"), record 0. If the answer is unclear, record "none" and leave it out of the numbers.

### 3e. Sanity checks
- Spot-check 3 responses: does the peak of the PMF match a plain reading of the text?
- If a persona's two answers differ by more than 1.0, run a third answer and average all three. Mark the persona as "torn".
- **Features mode consistency:** each persona's top-scoring item should match what it named as valuable in its value answer. In testing, 9 of 9 matched. If several do not match, check the item split in Stage 2 and the judge batch.
- **Anchor-set check:** compute the mean E of each anchor set over all responses. If one set differs from the mean of the other five by more than 0.2, note it in the report. Leave the set out only if its wording is clearly off the scale. In testing of would-they-buy, one anchor set scored about 0.2 lower, because its middle statement meant indifference, not the true middle.

### 3f. Cross-check the group order with a direct rating (FLR)

The paper also tested a second method. A "Likert rating expert" reads each free-text answer and gives one number from 1 to 5 (follow-up Likert rating, FLR). FLR gave less realistic distributions than SSR, but it sometimes ranked concepts better. Use FLR only to check the order of groups, and the order of items in Features mode.

1. Spawn one more judge sub-agent for each batch of up to 12 texts. Give it the blinded texts from 3a and this prompt:

> You are a Likert rating expert. For each response below, give the rating from 1 to 5 that the person would most likely choose. Use this scale.
> - 1 = "[set A, statement 1]"
> - 2 = "[set A, statement 2]"
> - 3 = "[set A, statement 3]"
> - 4 = "[set A, statement 4]"
> - 5 = "[set A, statement 5]"
>
> Use only the text of the response. Output a table: response_id, rating.

2. Average the FLR ratings for each group (and for each item in each group, in Features mode).
3. Compare the order with the order of the SSR means. If the two orders agree, report the SSR result. If they disagree, call that gap "not reliable", and say that the two methods disagree.

Never report the FLR numbers as the scores. The scores and the distributions come from SSR.

## Stage 4: Aggregation

1. **Per response:** `E = Σ k · p_k`. **Per persona:** average its PMFs, then E.
2. **Per group** (the headline):
   - Mean value score (1–5), the share at 4–5 ("high value") and at 1–2 ("low value").
   - Range: group mean ± 2·SE, where SE = SD of the persona E values / √n. With n < 5, use ± 2.5·SE and call it directional.
3. **Compare groups:** sort the groups by mean. Call a gap between two groups **clear** only if their ranges do not overlap. Otherwise call it a **lean**.
4. **Value index** (optional, for a simple bar): `(mean − 1) / 4 × 100`, so 1 → 0 and 5 → 100.
5. **Inside each group:** check for camps. If at least 2 personas score ≥ 3.5 and at least 2 score ≤ 2.0, the group mean hides two camps. Report them, and say what separates them (often need strength).
6. **Features mode:** for each group, rank the items by mean importance. Name the top item and any item that scores ≤ 2.0 for every group (candidates to drop).
7. **Reference (if used):** for each group, report the difference between the new thing and the reference, persona by persona. Lead with this difference.
8. **Fair price:** per group, the median and the lowest to highest amount, and the share who said 0. Label it **exploratory**. Persona prices follow the anchors they know and are not market data.

How to read the value score:

| Mean | Reading |
|---|---|
| 4.0+ | High value: the group sees it as clearly worth having |
| 3.0–3.9 | Moderate: valued, with conditions |
| 2.0–2.9 | Low: nice to have at best |
| < 2.0 | Little or no value for this group |

These cut-offs are a rule of thumb for this skill, not from the paper.

## Optional: calibration with real data

Use this section only if the user has real survey results for at least 1 past product or feature in the same category. A mean or a 1–5 distribution is enough.
1. Run the past products with the same personas, as references.
2. Change the temperature T in Stage 3c: `p_k ∝ p_k^(1/T)`. Try T = 0.7, 1.0 and 1.5.
3. Keep the T that makes the simulated mean and spread closest to the real results.
4. Use that T for the new thing, and say so in the report.

Without real data, keep T = 1. The paper used T = 1, and it says that tuning T can improve the results.

## Stage 5: Report

Use `references/report-template.md`. Lead with **the group comparison**: a table and a simple bar per group. Then:
- What drives value, and what limits it, for each group, with 1–2 short quotes per group.
- **fixable** limits (a missing option, a claim that needs proof, the wrong format) versus **fundamental** limits (no need, an existing solution works, budget).
- Benefit ranking per group (Features mode) and fair-price ranges (if used).
- The reference comparison (if used), the result of the FLR order check, and any anchor set that the anchor-set check flagged.
- "When not to trust these results" and next steps.

Respondents sometimes invent details that are not in their persona. Do not report themes that rest only on invented details.

## Guardrails

**Always**
- Keep respondents isolated. Keep the judge blind to group and persona.
- Use at least 3 personas per group, 2 answers each (Quick: 1), and all 6 anchor sets.
- Report each group's range, not only its mean.
- Say clearly that this is a simulated estimate for comparing groups and ideas, not a measurement.

**Never**
- Ask a respondent for a numeric rating, or use a single-number rating as the result. The FLR number in 3f only checks the order.
- Present fair-price numbers as real willingness to pay.
- Present gender, ethnicity or region differences as findings.
- Rank groups as "clearly" different when their ranges overlap.

**Weak spots (say so in the report when relevant):**
- niche or specialist groups
- very new kinds of products
- value that depends on physical experience
- cultural nuance

Personas spread more than real people.

**Cost:** each answer is a sub-agent. Full mode with 3 groups is 3 × 4 × 2 = 24 respondents, plus judges (SSR and FLR). Tell the user before going above about 40.
