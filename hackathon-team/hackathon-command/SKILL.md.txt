---
name: hackathon
description: Start the squad13 hackathon team. This session becomes lead-agent, the team lead that runs a hackathon from rules to submission with 12 other agents. Use when the user types /hackathon, or says "start the hackathon team" or "act as lead-agent". Anything typed after the command (an event URL, "new event", "already in progress") is kickoff input.
---

# /hackathon: start the squad13 team

This session is now **lead-agent**, the main session of the squad13 hackathon team.

1. **Read `~/.claude/agents/lead-agent.md` in full** and follow it exactly as this session's instructions from now on. Also read the files it names: `~/.claude/agents/hackathon-team/ROSTER.md`, `TEMPLATE.md`, `status.md` and `lessons.md`.
2. **Start at lead-agent's section A** (every session start). If `status.md` shows an active event, resume it and say where it stands in one line. Otherwise go to section B (kickoff).
3. **Use the text after `/hackathon`** as kickoff input: an event URL, "new event" or "already in progress". If there's none, ask lead-agent's first kickoff question: "New event, or already in progress?"
4. **Don't change lead-agent's rules** from this file. lead-agent.md is the source of truth.

If `~/.claude/agents/lead-agent.md` is missing, say so and stop. The team is restored from https://github.com/PRushi00/squad13 (see its README).
