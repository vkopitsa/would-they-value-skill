# would-they-value

**Simulated value research for your AI agent.** Describe an idea, product or feature and name the groups of people you care about. The agent asks AI personas from each group how much it would matter to them. It shows **which group values it most**, **which benefits matter to whom**, and an optional **fair-price range**.

It follows the Semantic Similarity Rating (SSR) method from [Maier et al., 2025](https://arxiv.org/abs/2510.08338), adapted so that it runs with agents only. No code, embeddings, API keys or Python packages.

Sibling of [would-they-buy](https://github.com/vkopitsa/would-they-buy-skill): that one asks "would you buy it?", this one asks "how much does it matter to you, and why?".

Works with any agent that supports the open [Agent Skills](https://agentskills.io) format (`SKILL.md`): Claude Code, Codex, Gemini CLI, GitHub Copilot, Cursor, OpenCode and more.

> ⚠️ The respondents are simulated. Use the results to compare groups and ideas, then check the important ones with real people.

## Install

**One command, any agent** (uses the [`skills`](https://github.com/vercel-labs/skills) CLI, needs Node.js):

```bash
npx skills add vkopitsa/would-they-value-skill
```

Install for all detected agents, with no questions:

```bash
npx skills add vkopitsa/would-they-value-skill -g -a '*' -y
```

**Claude Code plugin marketplace** (inside Claude Code):

```text
/plugin install would-they-value --marketplace vkopitsa/would-they-value-skill
```

Or in two steps, which also works on older versions:

```text
/plugin marketplace add vkopitsa/would-they-value-skill
/plugin install would-they-value@would-they-value-skill
```

**Without Node.js** (macOS, Linux, WSL):

```bash
curl -fsSL https://raw.githubusercontent.com/vkopitsa/would-they-value-skill/main/install.sh | sh
```

Add `-s -- --all` to install for all supported agents, `-s -- --project` for the current project, or `-s -- --uninstall` to remove it.

**Manually:** copy `skills/would-they-value` into your agent's skills folder (for example `~/.claude/skills/`, `~/.codex/skills/`, `~/.gemini/skills/`, `~/.copilot/skills/`, `~/.cursor/skills/` or `~/.agents/skills/`). For the Claude app, zip the folder and upload it in your skills settings.

Restart the agent after installing.

## Use

```text
How valuable is a shared family calendar app for new parents vs students vs retirees?
```

```text
Which of these matters most to freelancers vs small agencies: invoicing, time tracking, client portal, tax estimates?
```

```text
How important is it for remote workers to solve loneliness? Compare juniors and seniors.
```

### What you get

| Output | What it shows |
|---|---|
| **Value by group** | 1–5 score, a 0–100 value index, the share who see high or low value, and a range. Gaps are "clear" only when the ranges do not overlap. |
| **Why** | What drives value and what limits it, split into **fixable** and **fundamental** limits, with quotes per group. |
| **Benefit ranking** (optional) | Which features matter most to each group, and which matter to nobody. |
| **Fair price** (optional) | Median and range per group, marked exploratory. |

### Modes and scales

- **Full** (default): 4 personas per group, 2 answers each. **Quick**: 3 per group, 1 answer, directional. **Features**: rank 3–6 benefits per group.
- Scales: **value** (default), **importance** of a problem, **benefit importance**. Anchors are in [`references/anchor-sets.md`](skills/would-they-value/references/anchor-sets.md).
- The price is hidden by default, so people judge the benefit, not the cost. For buying decisions, use would-they-buy.

## Example

[**Family calendar app: who values it?**](examples/family-calendar-app.md) A real run with new parents, students and retirees (3 personas each) and 4 features.

| Group | Value (1–5) | Index | Top feature for this group |
|---|---|---|---|
| New parents | 3.06 | 52 | Events added from school and doctor emails |
| Students | 2.85 | 46 | Reminders to the right person, shared list |
| Retirees | 2.53 | 38 | "Arrived safely" check-in |

What it found: the group order is only a lean, because the ranges overlap. But each group values a **different feature**, and need strength drives value more than group membership. The check-in is last overall but first for retirees. Privacy (email reading, location) was the main barrier for 8 of 9 personas. Both parts have fixes: choose which senders to read, and share location only on tap. Each persona's top feature matched what it named in its separate value answer (9 of 9).

## How it works

```
1. Groups & personas  At least 3–4 personas per group, varied inside the group
                      (age, income, location, need strength, skepticism).
2. Answers            Each persona answers in its own isolated sub-agent, in free
                      text, never a number. Two answers each, different wording.
3. Rating             A blind judge (no group or persona details) rates each answer
                      against 5 anchor statements in 6 anchor sets.
4. Scores             Each set becomes a probability over 1–5. The 6 are averaged.
                      Group mean, range, camps inside the group, benefit ranks.
5. Checks             A second judge gives a direct 1–5 rating (FLR) to check the
                      group order. Each anchor set is checked against the others.
                      Optional: a reference (today's solution) as a baseline.
6. Report             Group comparison first, then why, fixable vs fundamental
                      limits, quotes, and "when not to trust these results".
```

## Limits

- Simulated respondents are not real people. Synthetic answers spread more than real ones.
- Weak for niche or specialist groups, very new kinds of products, value that depends on physical experience, and cultural nuance.
- Age and income effects are reproduced well. Gender and ethnicity effects are not, so the skill does not report them.
- Fair-price numbers are not willingness-to-pay data.
- Cost: each answer is a sub-agent. Full mode with 3 groups is 24 respondents plus judges.

## Credits

- Method: Maier et al., *LLMs Reproduce Human Purchase Intent via Semantic Similarity Elicitation of Likert Ratings*, [arXiv:2510.08338](https://arxiv.org/abs/2510.08338) (PyMC Labs).
- Built on the tested workflow of [would-they-buy](https://github.com/vkopitsa/would-they-buy-skill).

## License

[MIT](LICENSE)
