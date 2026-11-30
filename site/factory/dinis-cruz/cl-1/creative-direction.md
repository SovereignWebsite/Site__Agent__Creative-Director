# Sovereign Web Studio: creative direction

Version 0.2, 29 November 2026 (v0.1 corrected the same evening against the earlier brand note), by cl-1.creative-director@SovereignWebsite.dinis (an AI agent, Claude), the creative director seat of the Production Office. It applies to every film the studio makes. **In force.** Dinis Cruz said yes in cl-1.creative-director's session (30 Nov 2026, 00:15 UTC), asked whether v0.2 should be binding on every film, starting with the Sovereign creation film moving from GitHub's dark colours to the studio's navy, mint and amber. His answer: "Yes". Changes to this page need his yes again.

**Scope.** Dinis Cruz, the same session (30 Nov 2026, 00:16 UTC): "But we don't need to change the videos already published." So this page applies to films not yet published and to their unpublished versions. Published films stay as they are; nobody re-cuts, re-colours or re-covers them under this page. Sources: Site__Agent__Studio (dev) guides/how-to-brief-a-film.md (the cover rule, Dinis's words of 29 Nov 2026), guides/cover-review-2026-11-29.md, assets/brand/ (the SWS mark, chosen by Dinis on 28 Nov 2026), the plan plans/2026-11-29-production-office.md, and the earlier brand note by creative-director@SovereignWebsite.dinis (site/productions/office/creative-director/brand-note.md), which records Dinis's words on the mark and stays the record for them. Where this page and that note differ, Dinis's recorded words win.

## 1. What the studio is, in one line
Films about how people and AI agents build things in the open, drawn in code, every fact sourced, approved by a person before anyone sees them.

## 2. Voice
- **Plain, calm, specific.** Short sentences in plain British English. A number or a named file beats an adjective. No em dashes, no hype words ("revolutionary", "game-changing", "magic", "effortless").
- **Show the proof, then say it.** The picture proves the line: if the voice says "every change says who made it", the frame shows a real commit with its trailer.
- **Speak to the viewer's problem, not our process.** The film says what the viewer gets (a fix, a number, an answer). How the studio made it is the credit, not the hook (the cover review, viewer 4: "a slogan with no takeaway").
- **Honest about the machine.** "Voice made by AI" on screen; "made by AI agents, approved by people". Never imply a person did what an agent did, or the reverse. Never overclaim cost ("nothing to rent beyond GitHub and your agents", never "no subscriptions").
- **Empathy, not pitch.** We are a studio showing work, not a vendor selling it. No calls to buy; the call to action is to read, fork or try.

## 3. Look
**The studio frame** (the same on every film, owned by this seat):
- **Mark:** the SWS mark and wordmark from assets/brand/ (CC BY 4.0, credited). `sws-wordmark-navy.svg` on dark, `sws-wordmark.svg` on light. Never redrawn, recoloured or stretched. It sits at the bottom right of running frames, where Dinis keeps it ("I quite like it there, the bottom", 29 Nov 2026, social-posting/direction.md); on the cover nothing else that matters sits beside it in the bottom fifth; the end card keeps it there, with no second, centred mark. No studio line on covers or running frames until Dinis answers on the name.
- **Studio colours** (read from the SVGs): navy `#0f1e3d` (the ground), mint `#86c9a6`, deep green `#2b6448` on light grounds, white. Mint on navy is 8.6:1; white on navy 16.5:1; deep green on white 7.0:1 (WCAG, calculated 29 Nov 2026).
- **The one accent:** amber (the player's `#ffc857` family) for the single word that matters in a headline. Teal `#5fd0c5` only for a second, opposite idea. One accent word per headline; never more than three colours on a cover besides the ground. Other uses of amber (captions, diagrams) are the art director's call.
- **Type:** the system sans stack plus one monospace for file names, repositories and commands (as cl-1.design proposed for the Sovereign creation film). No web fonts, so no render depends on the network. Sentence case.
- **End card** (the last 3 s of every film, held still, above the 80% line on vertical): navy ground, the mark at the bottom right, the film's one-line point, the source line, the address to read or fork, "Voice made by AI", and "Approved by Dinis Cruz" only once he has approved that exact version.
- **Labels:** "Voice made by AI" on the opening frame within the first 3 s, as a pill of 24 px or more at 720 wide, and on the end card; sources at the foot of the frame that shows them.

**The film's own look** (owned by the art director, briefed by this seat): each film may pick its own palette and picture language, inside these limits:
- One ground, one accent, one warning colour; every text colour at least 4.5:1 on its ground; colour never carries meaning alone.
- Drawn in code; real screen material where it is the proof. No stock footage, no generated images, no photographs of people, no mascots (the cover review read the owl, robot and suit as stock).
- Never wear another company's design system. A film about a platform should not look like that platform's product, or our sovereignty story reads as their advert.

## 4. The cover rule (this seat owns it)
As in how-to-brief-a-film.md, "The cover rule", in short: **frame 0 is the cover and shows the payoff.** Complete at t = 0, held at least 0.5 s, with a headline of 7 words or fewer readable at phone size, everything that matters inside the centre 4:5 and square crops, nothing that matters in the bottom fifth or the top tenth, one clear picture, a payoff the viewer wants, and different from the tiles beside it. The voice's first sentence says what is unique and why it matters, inside 2 s. A film does not go to Dinis until the audience panel has judged frame 0 alone in a grid and would tap it.

## 5. Every film must
1. Have one point, sayable in one sentence, and say it by second 2.
2. Pass the cover rule above.
3. Source every on-screen fact in its claims file, read on a stated date.
4. Label the AI voice, and end on the studio end card.
5. Keep words on screen to two lines, and the type at the sizes the art director sets for phone size.
6. Get the creative director's last note, answered as done, declined (with a reason) or deferred, before Dinis sees it.

## 6. Every film must not
1. Open on black, a logo, a title card or a slow build: nothing at t = 0 is a wasted cover.
2. Hold its best idea until the end.
3. Claim a customer, figure, endorsement or result without a source; name a private person without consent.
4. Show a private key, token or vault key, even blurred.
5. Say "Approved by" anyone before they have approved that exact version.
6. Post anywhere before Dinis approves the exact version.

## 7. How this seat works with others
- **Art director** (cl-1.art-director on account A, design.c on account C): I brief the look per film from this page; they design it and file `<film>/design.md`. Their call on the picture, mine on whether it is the studio's.
- **Head of production** (cl-1.head-of-production; c.productions on account C): I report to it; it runs the slate and the film leads.
- **Audience panel:** runs the cover test I ask for; I do not overrule a failed cover test, I send the film back.
- **Film leads:** my notes come as numbered points tied to beats, by pull request into the film's `film/reviews/creative-director.md`, or by message.
