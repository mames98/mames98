### One conversation in Grok Bot. A whole system behind it.

I lead customer experience and AI transformation, and I run my own AI crew as one working system.

**Grok Bot is the front end:** a crew of 11 AI agents I talk to. They plan the work, route it and approve it. Ops agents take their names from the original Star Trek crew; the others each own a product. Three products are in stealth.

**How one request moves through it**

```
Ask in Grok Bot ─▶ Signed task ─▶ Graph check ─▶ Build ─▶ Test ─▶ Review ─▶ Ship, or my typed yes
      ▲                                                                              │
      └──────────────────────────── Learn: lessons → rules, repeat work → skills ◀───┘
```

- **Bridge:** a signed mailbox carries each task from Grok Bot to Claude Code on an always-on Mac.
- **Memory:** a shared knowledge graph of the code and the crew's memory, checked before every Claude task, hundreds of times a month.
- **Rules:** lessons become standing rules once I approve them, and drift checks confirm the crew still follows them.
- **Watchers:** quiet until something is real. CI triage filters flaky tests and hands Claude one fix; health checks watch the rest.
- **Skills:** a daily learning loop turns repeated work into skills. There are dozens now.
- **Review:** the owning agent reviews every change, and a second model checks the big calls.
- **Charter:** routine work ships after tests. Spending, DNS, deletes and outside messages need my typed yes, cited on an approval ledger.

See it animated at [matthewames.ca](https://matthewames.ca/#crew).
