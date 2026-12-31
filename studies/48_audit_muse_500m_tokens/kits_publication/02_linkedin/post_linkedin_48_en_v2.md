500 million tokens in 5 days: what my AI agent was doing while I slept.

I put Muse (Meta's AI agent) to real daily work and measured everything: tokens, cost, and finished deliverables. You do not pay for an agent's answers. You pay for what it re-reads.

The finding:
Power plan (500M tokens/week) exhausted Monday to Friday, two weeks in a row. Next cycle: already 18% used (91M consumed, 409M remaining).

The mechanism:
On every exchange, the agent re-read ~1.5M characters. And around 1:00 AM every night, background jobs re-processed the full workspace history to "remember."

The 4 measured leaks:
1. Nightly ~1:00 AM re-reads.
2. Cross-workspace duplicates.
3. Repeated "nothing new" reports.
4. Summaries re-read in loops.

Proof by compression:
• Global memory: 1,489,670 → 232,584 chars (−84%)
• Logs (Dec 10–24): 1,262,790 → 12,303 chars (−99%)

The hidden trap:
When rewriting 60 contacts from a summary, the agent invented 15 wrong phone numbers (25%) — caught only by line-by-line comparison with the original file. A summary is never a source.

The method:
• Command Center: single triage, zero duplicates.
• Dual memory: recent (~30 exchanges, 8,000 chars max) + long-term (4,000 chars max).
• Large files kept separate behind a pointer.
• Evening workflow before 1:00 AM: extract, update, verify against source.
• At startup: rebuild from capped memories, never raw history.

An AI agent needs maintenance: you have to teach it how to forget, cleanly.

Full audit + 3 copy-paste prompts on GitHub (link in 1st comment). Tested before publication: zero wrong numbers carried over.

Deploying AI agents and want to audit costs or silent hallucinations? My DMs are open.

What % of your agent budget goes to re-reading?

#AI #AIAgents #CTO #AppliedAI

---

FIRST COMMENT (ready to paste):
Full audit, raw metrics & 3 tested prompts (GitHub): https://github.com/tayier-ai/enterprise-ai-benchmarks-2026/tree/main/studies/48_audit_muse_500m_tokens
