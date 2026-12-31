# notes-api

A tiny Express notes API. This is a **public demo repo for the Agent Shipped YouTube channel**:
techniques from real projects are shown here, on code anyone can clone.

```bash
npm install
npm start          # http://localhost:3000/notes
npm test           # node:test (no tests yet - that is on purpose)
```

Endpoints: `GET /health`, `GET /notes`, `GET /notes/:id`, `POST /notes {title, body}`, `DELETE /notes/:id`.

## Shown in

Videos on the Agent Shipped channel that use this repo:

- [One git hook blocked a fake GitHub token, so no secret hit history #Shorts](https://youtu.be/8xQ3gWhe1fQ) · E002 · 2026-11-02
- [Claude Code invented one endpoint shape. A 3-line rule fixed it #Shorts](https://youtu.be/t9Ek80jnkV0) · E001 · 2026-11-03
- [I let Claude Code test my Express API, then ran it myself three times](https://youtu.be/lSzonRoE2ok) · E003 · 2026-11-08 · [write-up](https://dev.to/agentshipped/two-prompts-took-an-untested-express-api-to-a-passing-suite-1eeg)
- [I don't trust an agent's restart. I trust a counter going up by one #Shorts](https://youtu.be/l1spi9ot4FU) · E010 · 2026-11-05
- [My mocked test passed. An 18-line check found the bug #Shorts](https://youtu.be/wlQU4M953iw) · E006 · 2026-11-10
- [A mutant survived my tests. I deleted three lines, not wrote a test #Shorts](https://youtu.be/bv00hyHiYfI) · E005 · 2026-11-12
- [My Claude Code subagent hands back 4 lines. One named a skipped case #Shorts](https://youtu.be/HWixWGz-kis) · E009 · 2026-11-17
- [I wired 5 Claude Code hooks. Two never fired](https://youtu.be/aR5c3T0jqvc) · E028 · 2026-11-22 · [write-up](https://dev.to/agentshipped/claude-code-hooks-i-wired-5-and-2-never-fired-4ejp)
- [My agent tried a bad commit. One exit code stopped it, and it retried once #Shorts](https://youtu.be/_OPT2tsNkIs) · E024 · 2026-11-24
- [I ran the same prompt twice. Three lines in CLAUDE.md changed the answer #Shorts](https://youtu.be/8CIohboLTu0) · E014 · 2026-11-28
- [I sent six bad commits at two gates. Each one missed a different one](https://youtu.be/N3DSkDEnKEA) · E029 · 2026-11-29 · [write-up](https://dev.to/agentshipped/git-hook-vs-claude-code-hook-each-missed-a-different-commit-m7m)
- [Revert the fix: does the agent's new test actually fail? #Shorts](https://youtu.be/ds5OzpN_89M) · E011 · 2026-12-01
- [My file cache served stale data on 199 of 200 rewrites #Shorts](https://youtu.be/XZ7a9_co06k) · E020 · 2026-12-03
- [I planted two bugs behind four passing tests. A read-only agent found both](https://youtu.be/PlZRT3prO0g) · E030 · 2026-12-06 · [write-up](https://dev.to/agentshipped/a-read-only-subagent-found-2-bugs-behind-4-green-tests-129f)
- [I capped a headless Claude Code run at 10 cents. It stopped itself #Shorts](https://youtu.be/uyiA1uAkUBo) · E026 · 2026-12-08
- [My agent's load tester refused 500 req/s. No flag can change that #Shorts](https://youtu.be/O57rb3if3DQ) · E033 · 2026-12-10
- [My CI gate went silent for 19 minutes. One timer per step found why #Shorts](https://youtu.be/iC3YqUZAaqU) · E035 · 2026-12-12
- [I capped one Claude Code run three ways. The clock left an empty file](https://youtu.be/axH95W3ej9w) · E031 · 2026-12-13 · [write-up](https://dev.to/agentshipped/capping-a-claude-code-run-the-clock-left-an-empty-file-45lk)
- [My allow list let npm install run. One hook line stopped it #Shorts](https://youtu.be/NmqDHNuuOrw) · E039 · 2026-12-19
- [I put every Claude Code call through one hook. Two of five blocks were wrong](https://youtu.be/-HDHZ4_dsiE) · E036 · 2026-12-20 · [write-up](https://dev.to/agentshipped/a-17-line-hook-gated-every-claude-code-call-2-of-5-blocks-were-wrong-47kk)
- [Your /init file costs 487 tokens every session. Four lines cost 53 #Shorts](https://youtu.be/RhstBeA9CHY) · E045 · 2026-12-22
- [Your chat rule shows up zero times in the code after /clear #Shorts](https://youtu.be/jFHpL3RGdmM) · E047 · 2026-12-24
- [Claude Code copies your .env into files? One hook denied 3 of 3](https://youtu.be/aqa5-tNm1yA) · E040 · 2026-12-27 · [write-up](https://dev.to/agentshipped/a-claude-code-env-hook-3-of-3-hand-made-leaks-denied-2993)
- [Your secret hook missed a plain password. Zero matches #Shorts](https://youtu.be/xVi-qqxgXHs) · E041 · 2026-12-29
- [Logs eating your Claude Code context? A subagent kept Messages at 6k #Shorts](https://youtu.be/21toxXxYel8) · E046 · 2026-12-31
