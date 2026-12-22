# A self-hosted agent that coaches one creator every day

**What it is.** A [Hermes](https://github.com/NousResearch/hermes-agent) agent on a small Linux VPS that helps a hobby creator grow a latte-art TikTok account. She is not technical. She talks to the agent, and the agent does the rest on the server.

**What it does every day**
- Every morning it sends her the new comments on her videos, with a draft reply to each.
- A cron job collects every video's views 2 and 7 days after posting. A small report tool turns her log, those views and the published videos into one table per 1,000 views, so the agent compares videos by numbers, not by memory.
- When she plans the next video, a coaching skill works through hook, middle and ending with her and pushes back instead of agreeing.

**Set-up decisions**
- **Web search without keys.** The agent had no search and kept hitting captchas with `curl`. I installed SearXNG on the same server as a systemd service, bound to 127.0.0.1 only, and pointed the agent at it.
- **Rules in code, not in the prompt.** In test runs the agent ignored two rules from its skill: it gave editing advice on videos it had never seen, and it named "best" posting times. A small plugin, `coach_guard`, now enforces both. Advice without the video starts with "I haven't seen it, this is general". Posting-time claims are cut. Every intervention is logged.

**What I'd tell another self-hoster:** if a rule matters, test it against the live agent with scripted messages, and move it into code when the model keeps breaking it.
