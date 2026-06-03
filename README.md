# day3
# Day 3 — Role-Based Prompting

## What I learned

Role-based prompting means assigning Claude a specific persona or role before asking a question. The same question produces dramatically different responses depending on the role — not just in tone, but in the mental model, priorities, and domain-specific advice it applies.

---

## The question I used

> "How can I earn my first ₹10,000 online as a college student with a laptop and internet connection?"

---

## Prompt 1 — No role assigned

**Prompt:**
```
How can I earn my first ₹10,000 online as a college student with a laptop and internet connection?
```

**Output summary:**

Claude gave a broad, structured overview of 8 different income paths — freelance coding/design, content writing, online tutoring, UGC/social media content, reselling, micro-tasks, affiliate marketing, and niche Instagram/YouTube. It organised them by speed (quick money, skill-based, passive) and provided realistic earning ranges and platforms for each. The response was informative and balanced but generic — it didn't assume any particular background or strategy.

**Key characteristics:**
- Balanced and neutral
- Covered many options without prioritising one
- Focused on platforms and earning ranges
- No personal conviction or specific action plan

---

## Prompt 2 — Founder persona

**Prompt:**
```
Act as a successful startup founder who has built multiple profitable online businesses.
How can I earn my first ₹10,000 online as a college student with a laptop and internet connection?
```

**Output summary:**

The founder persona gave a sharp, opinionated 14-day sprint plan. Instead of listing platforms, it pushed a warm outreach strategy — find 20 local businesses on Instagram, spot a specific problem, DM with a concrete observation and price. The advice was to skip platforms entirely at first because "warm outreach converts 10x faster." The focus was on closing one client fast, delivering well, and using the testimonial to chain 4–5 more projects to hit ₹10,000.

**Key characteristics:**
- Opinionated and action-oriented
- Sales-first thinking (outreach > platforms)
- Emphasis on speed, specificity, and warm leads
- Mindset reframe: "who has a problem I can solve today"
- Ended with a follow-up question to personalise further

---

## Prompt 3 — Developer persona

**Prompt:**
```
Act as a senior software developer and tech freelancer with 10 years of experience.
How can I earn my first ₹10,000 online as a college student with a laptop and internet connection?
```

**Output summary:**

The developer persona gave a technical contractor's playbook. Week 1: build one deployable project on GitHub and get it live. Week 2: scope and price tightly ("I will build you a 3-page responsive website for ₹3,000 in 5 days"). It highlighted the fastest-paying skills right now — React/Next.js, Shopify customisation, Python automation, API integrations. The path to ₹10,000 was framed as 3–4 small scoped projects, not one big one. It also introduced the habit of logging every delivery as a portfolio-building discipline.

**Key characteristics:**
- Technical and specific (named stack: React, Python, Shopify, Node)
- Contractor mindset: scope small, price clearly, deliver on time
- Fastest skills mapped to Indian freelance market
- Practical habit advice (log every delivery)
- Ended with a follow-up to map path based on current skills

---

## Comparison table

| Dimension | No role | Founder | Developer |
|---|---|---|---|
| Mental model | Researcher | Sales operator | Technical contractor |
| First step | Browse platforms | DM local businesses | Build one deployable project |
| Path to ₹10,000 | Pick 1–2 income streams | 1 client → referral chain | 3–4 small scoped projects |
| Key insight | Many options exist | Warm outreach beats platforms | Reliability > talent |
| Tone | Neutral, informative | Urgent, opinionated | Methodical, experienced |
| Ended with | Static information | Follow-up question | Follow-up question |

---

## Key learnings

1. **Same question, different mental models.** Role-based prompting doesn't just change tone — it unlocks domain-specific thinking patterns that take years to develop in real life.

2. **Roles add conviction.** The default response lists options. The personas make decisions and tell you what to do first.

3. **Specificity increases with role expertise.** The developer named exact technologies, price points, and a weekly timeline. The no-role response gave ranges and platforms.

4. **Roles make Claude ask better follow-ups.** Both the founder and developer ended with a question to personalise the advice further — the no-role response did not.

5. **Use roles when you want a practitioner's perspective,** not just information. Asking a founder how to sell is more useful than asking Claude how to sell.

---

## Screenshots

### No role — interactive income paths widget
![No role response - income paths overview](Screenshot_2026-06-03_204617.png)
![No role response - income paths grid closeup](Screenshot_2026-06-03_204707.png)
![No role response - summary text](Screenshot_2026-06-03_204725.png)

### Founder persona response
![Founder persona - 14 day sprint framework](Screenshot_2026-06-03_204802.png)
![Founder persona - closing clients and mindset](Screenshot_2026-06-03_204829.png)

### Developer persona response
![Developer persona - reliable developer intro and week 1](Screenshot_2026-06-03_204853.png)
![Developer persona - week 2 pricing and client outreach](Screenshot_2026-06-03_204912.png)
![Developer persona - skills list and final advice](Screenshot_2026-06-03_204931.png)

---

## Tools used

- Claude (claude.ai) — Sonnet 4.6
- GitHub — for version control and submission
- Claude Usage Counter — to track token usage across prompts

---

*Day 3 of the AI prompting challenge — Role-Based Prompting*
