# HALA: a voice concierge built in two days

**What it is.** A voice concierge for Dubai Silicon Oasis, built by our team at the Voice of the Oasis hackathon (Dubai, 24–25 November 2026) and shown on an AgiBot X2 robot. It answers in English, Arabic and Russian, books appointments and hands a visitor over to a staff member with a ticket number.

**How it fits together**
```
robot mic and speaker
  → bridge on the robot's PC (WebSocket, barge-in, reconnect, offline phrase)
  → ElevenLabs agent: prompt, knowledge base of 81 documents, 4 webhook tools
  → our server: calendar, bookings, handoff tickets, behind a Cloudflare tunnel
  → Live Desk page that shows bookings and tickets as they happen
```

**The rule that shaped everything:** fees, documents and processing times come only from the knowledge base, built from official DSO, GDRFA and ICP pages. A demo value is always said to be a demo value.

**How we measured it.** Scripted guests talk to the agent and a judge model scores the answers. A blind question set is kept outside the team's repo, so prompt changes can't overfit to it.

**Results, honestly**
- All 5 demo services were booked correctly in 3 of 3 runs each.
- No invented answers in the final runs.
- The blind exam target of 16/20 was not reached; the best stable result was 15/20.
- A prompt change that looked good ("search again before saying I don't know") was rejected: it made search 40% more frequent, which adds voice latency, and brought back one invented answer.

**What I'd tell another builder:** keep a fixed test set and a scoreboard from day one. Without it, every prompt change looks like progress.
