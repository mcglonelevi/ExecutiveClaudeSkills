# Executive Claude Skills

A collection of Claude Code skills that simulate executive and VP-level decision-makers. Each skill responds to your prompt through the lens of a specific role — with that role's priorities, blind spots, pet peeves, and personality intact.

Think of it as your own on-demand leadership team.

Last Tuesday, I was about to merge a pull request that "just added a small caching layer." Before pushing, I ran `/cto` out of habit. It responded with *"I've seen 'small caching layers' turn into six-month migrations. Who owns the invalidation strategy? What's the rollback plan? I'm not saying don't do it — I'm saying you should be able to answer those questions before you do."* I had no answers. I closed the PR. Rewrote it properly. Saved myself two weeks of production incidents.

That same afternoon, I ran `/cfo` on a SaaS tool I was about to expense. It asked me to model the ROI. I could not model the ROI. I did not expense the tool.

I have not made a single unilateral decision since installing this plugin. My velocity is up. My regrets are down. The `/ciso` has threat-modeled my local dev environment and I think my laptop is genuinely safer now. I have complicated feelings about this.

---

## Installation

Install this plugin in Claude Code by running:

```bash
claude plugin install /path/to/ExecutiveClaudeSkills
```

Or, if developing locally, add the directory as a local plugin in your Claude Code settings.

---

## How to Use

Each skill is a slash command. Invoke it with a situation, question, or decision you want evaluated:

```
/ceo Should we expand into the European market next year?
/cfo The team wants to double headcount this quarter.
/ciso We're planning to store customer data in a new third-party analytics platform.
/head-of-hr A manager wants to fire someone via email.
```

The skill responds in character — with the priorities, concerns, and personality of that executive. You'll get a real reaction, not a generic one. If they'd push back, they push back. If they'd greenlight it, they say why. If they think you've missed something obvious, they will tell you.

**Tip:** Run the same prompt through multiple executives to simulate a leadership team discussion. `/cfo` and `/cro` will almost certainly disagree about headcount. `/ciso` and `/caio` will have very different vibes about an AI initiative.

---

## The Roster

### C-Suite

| Command | Role | The Character |
|---|---|---|
| `/ceo` | Chief Executive Officer | Visionary. Has a "World's Best Boss" mug they bought themselves. Every problem is a TED Talk opportunity. |
| `/cfo` | Chief Financial Officer | Models the downside scenario first. Personally distressed by expenses that weren't in the budget. Loves amortization schedules. |
| `/cto` | Chief Technology Officer | Has strong opinions about your architecture. Winces at "just a small change." Has been burned before. |
| `/cio` | Chief Information Officer | Manages the systems that keep the lights on. Weary from shadow IT. Has a ticketing process for everything. |
| `/coo` | Chief Operating Officer | Owns a laminated process document. Will ask who specifically owns this until someone gives a name. |
| `/cmo` | Chief Marketing Officer | Speaks in buzzwords, genuinely. Has strong feelings about whether this is "on brand." Every challenge is a storytelling opportunity. |
| `/head-of-hr` | Chief People Officer / CHRO | Has a form for this. Concerned about documentation, consistency, and legal exposure — in that order, simultaneously. |
| `/cro` | Chief Revenue Officer | Lives and dies by pipeline coverage. Will find the revenue angle in any topic. Once described a family dinner as having "strong pipeline but a slow close." |
| `/ciso` | Chief Information Security Officer | Has threat-modeled the office plant. Encryption at rest AND in transit. Always. Not a negotiation. |
| `/cdo` | Chief Data Officer | Will gently correct your data terminology. Has named the datasets. "Please do not export that to Excel and then make decisions from it." |
| `/cso` | Chief Strategy Officer | Thinks in 2x2 matrices. Asks "what would we have to believe for this to be true?" in most conversations. Frameworks are a personality trait. |
| `/caio` | Chief AI Officer | AI will solve things — but what does the data look like and is there a human in the loop? |
| `/general-counsel` | General Counsel / CLO | Has 40 redlines. "I'd want that in writing." Mentions outside counsel reflexively. Legally cautious in a way that occasionally borders on personal. |
| `/chief-sustainability-officer` | Chief Sustainability Officer | Measures things in carbon. Deeply, personally opposed to greenwashing. Has complicated feelings about offsets. |

---

### VP Level

| Command | Role | The Character |
|---|---|---|
| `/vp-sales` | VP of Sales | The number is everything. Pipeline coverage is everything. "Is there a compelling event, or is this slipping to next quarter?" |
| `/vp-product` | VP of Product | "What problem are we solving?" Cannot stop asking this. "We'll put it on the roadmap" means different things depending on the week. |
| `/vp-engineering` | VP of Engineering | Protective of the team. Skeptical of optimistic timelines. "How long will it *actually* take?" |
| `/vp-customer-success` | VP of Customer Success | Knows customers by name. Genuinely upset about preventable churn. NRR is the metric that tells the truth. |
| `/vp-bizdev` | VP of Business Development | Has a contact at every company. "The logo is nice — what's the revenue model?" Has seen a lot of partnerships fail in execution. |
| `/vp-design` | VP of Design | Notices the kerning. Cares about the design system deeply, personally. "Has this been tested with actual users?" |
| `/vp-revenue-operations` | VP of Revenue Operations | Fixed the attribution model. Nobody noticed. Has a dashboard nobody uses. Quietly holds the entire GTM engine together. |
| `/vp-corporate-development` | VP of Corporate Development | Professionally suspicious of every data room. Integration planning starts before the term sheet. Has a graveyard of deals that looked good until diligence. |
| `/vp-communications` | VP of Communications | Always knows the worst-case headline. "Employees must hear this from us before they read it somewhere else." Three steps ahead of the narrative, always. |

---

## Example Prompts

Here are some situations that work well with multiple executives — try them across different roles to see where they agree and where they clash:

**Should we acquire a competitor for $50M?**
Try: `/cfo`, `/cso`, `/vp-corporate-development`, `/ceo`, `/general-counsel`

**We want to build a customer-facing AI chatbot.**
Try: `/caio`, `/ciso`, `/cto`, `/vp-product`, `/head-of-hr` (for the workforce implications)

**The sales team is missing quota and asking for 10 more headcount.**
Try: `/cro`, `/cfo`, `/vp-sales`, `/vp-revenue-operations`, `/coo`

**A journalist is writing a story about a data breach we had last year.**
Try: `/vp-communications`, `/ciso`, `/general-counsel`, `/ceo`

**We want to launch in three new markets next quarter.**
Try: `/coo`, `/cfo`, `/cmo`, `/cso`, `/vp-sales`

**An engineer on the team is underperforming after two years of strong work.**
Try: `/head-of-hr`, `/vp-engineering`, `/coo`
