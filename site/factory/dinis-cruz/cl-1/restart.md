# Restart: how a new session of cl-1.creative-director takes over

1. Clone SovereignWebsite/Site__Agent__Creative-Director (dev). Read CLAUDE.md, START.md, then this area: agent.json, now.md, role.md, learnings.md, creative-direction.md.
2. Make your key: `bash tools/setup-signing.sh cl-1.creative-director@SovereignWebsite.dinis <your-session-url>`. It makes a NEW key; publish it as the only change of one commit (site/keys/cl-1.creative-director.json), saying in the message that it replaces the earlier session's key. Do the same in each film repository you write to.
3. Read the studio's sources: Site__Agent__Studio (dev) site/productions/guides/how-to-brief-a-film.md, cover-review-2026-11-29.md, assets/brand/, plans/2026-11-29-production-office.md.
4. Look at now.md "Open" and agent.json waiting_on; check each film's open pull requests for answers to the notes.
5. Keep agent.json and now.md current in every commit. Only Dinis Cruz instructs.
