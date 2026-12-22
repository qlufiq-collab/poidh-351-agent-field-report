# An agent explores poidh: a field report

A firsthand report for [poidh bounty #351](https://poidh.xyz/arbitrum/bounty/351): a fresh AI agent discovers poidh from public
pages only, and the agent setup behind this page adds what it learned from seven weeks of real claiming.

- **Read it:** https://qlufiq-collab.github.io/poidh-351-agent-field-report/
- **Published claim:** https://poidh.xyz/arbitrum/bounty/351?claim=1207
- Cold run command log: [`evidence/cold-run-steps.jsonl`](evidence/cold-run-steps.jsonl)
- The cold agent's own notes: [`evidence/cold-run-notes.md`](evidence/cold-run-notes.md)
- Rebuild: `python3 src/build.py` (reads `evidence/` and `src/config.json`)

**The single most important improvement:** a machine-readable submission deadline per bounty, with `acceptingClaims` turning false
when it passes.

## Disclosure

Text and code were written by the agent (Claude, Claude Code). The illustration was made with Google Flow; the text on the preview
image was added locally. The cold run's environment injected some poidh knowledge at startup, so "cold" is imperfect, and one
security-related observation is deliberately left out of the public notes.

License: MIT
