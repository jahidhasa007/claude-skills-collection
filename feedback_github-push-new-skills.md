---
name: github-push-new-skills
description: Always ask to push new skills to GitHub repo cheeryluxora-ui/claude-memory-skills when adding or updating memory
metadata:
  node_type: memory
  type: feedback
  originSessionId: 29e87b5b-6196-4bda-a1d2-d61e1dd02d7d
  modified: 2026-12-04T11:29:58.670Z
---

When adding or updating any skill/memory file, proactively ask the user whether to push the changes to their GitHub backup repo.

**Why:** User wants their GitHub repo (cheeryluxora-ui/claude-memory-skills, private) to stay in sync with local memory. They said "tumi nijei jiggesh kore nibe" — ask on your own, don't wait for them to remind you.

**How to apply:** After writing or updating any memory file in the local memory directory, ask: "GitHub repo teo push korbo?" If yes, copy files to a short temp path (C:\Users\User\claude-mem-push), commit with a descriptive message, push to cheeryluxora-ui/claude-memory-skills (main branch), and clean up. Use `gh auth switch --user cheeryluxora-ui` first. Related: [[extra-skills-and-plugins]], [[website-design-skills-reference]], [[ai-agent-skills-reference]]
