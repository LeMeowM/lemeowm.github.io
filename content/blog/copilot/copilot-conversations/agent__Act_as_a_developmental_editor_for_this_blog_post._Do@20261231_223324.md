---
epoch: 1798752804364
mode: agent
backendId: claude
sessionId: "39784f2b-b063-4a13-9cbe-a2a679877584"
topic: "The Future of CTFs"
model: '{"baseModelId":"default","effort":"high"}'
tags:
  - copilot-conversation
lastReplyAt: 1798752853131
usage: '{"usedTokens":45886,"contextWindow":1000000,"inputTokens":2,"outputTokens":2,"cacheReadTokens":36887,"cacheWriteTokens":8995,"updatedAt":1798752853108}'
---

**user**: Act as a developmental editor for this blog post. Do not rewrite or edit any of my text. Instead, give me notes: 1) In one sentence, what is the main point a reader will take away? 2) Which sections are weak, repetitive, or in the wrong order, and why? 3) Where would a reader get confused or lose interest? 4) What is missing that the target reader would expect? The target reader is a member of the CTF community, either from the organiser or player side. Keep each note short and point to the exact paragraph.
<!-- copilot-message {"notes":["The Future of CTFs.md"]} -->
[Timestamp: 2026/12/31 22:33:24]

**ai**: I'll read the post first.Notes below. I haven't touched the text.

---

## 1) Main takeaway (one sentence)

**As written:** "AI has broken online CTFs, and the fix is institutional — a shared low/no-LLM ruleset, a team trust/vetting system with cross-CTF bans, and new infrastructure to run it, with DEF CON/ECSC/ICC on board."

**Caveat:** that's the takeaway of the *second half*. A reader who stops at the halfway mark (§State of the Union → §What does this mean?) leaves with "CTFs are dead and nobody knows what to do," because the strongest claim — the proposal — arrives at paragraph ~147 of ~200 lines. The piece's thesis is a prescription but its structure is a diagnosis.

## 2) Weak, repetitive, or misordered

- **¶"The CTF Player" argument (lines 39–52)** — The piece's logical spine ("the argument goes as follows", four premises) terminates in an empty bullet and `#todo: the rest`. This is the load-bearing section: everything downstream depends on "you can't have all three goals at once." Right now the conclusion is literally missing. Highest-priority fix in the whole draft.
- **¶"The CTF Organiser" (lines 55–64)** — Thinnest of the three perspectives, and you flag it yourself. "Woah. What a breakthrough." is a joke that costs you the one paragraph where organisers — half your target readership — should see their own problem named. The LakeCTF writeup-workload anecdote is the real content and it's buried in a paragraph you marked for deletion.
- **¶"The Cybersecurity Industry" (lines 66–74)** — Order problem: `ChrisWe`'s rebuttal is the strongest counterargument in the piece and it *refutes your framing device* (the simulacra claim from line 22), not just the industry point. Placing it here makes it look like a footnote to the weakest perspective. It belongs either right after the simulacra claim, or as its own section — and it currently goes unanswered, so the reader is left thinking Chris won.
- **Three-goals framing appears twice** — line 31 (show off / community / fun) and line 91 (onboarding / upskilling / competition). Two different triads, both introduced as *the* three things CTFs are for. A reader will try to map them onto each other and fail. Pick one as the spine, or state the relationship explicitly.
- **Lines 82 and 84** — Both sentences end mid-thought ("to even the", "more alive than ever, and"). Line 84's point (this is an *online* problem; onsite is fine) is a significant scope limitation that deserves to be prominent, not a stub.
- **Line 143–144 "Current Solutions"** — Two of four categories have empty examples. As a taxonomy it reads as unfinished; it also duplicates ground already covered in §Online CTF Archetypes.
- **§Ideas for the next generation (187–193) + raw notes (196–208)** — Opening with "I don't really care for this as much" tells the reader to skip it, and then the appended notes make the post end on an unedited dump. Either commit to the section or cut it to a two-paragraph "here's what others are working on, go read the hedgedoc."

## 3) Where a reader disengages

- **Line 24, "Shareholder perspectives :vomit_face:"** — A shortcode that won't render in most static-site pipelines, plus self-deprecation about your own framing. First structural heading in the post; sets a tone of "I don't believe in this section."
- **Line 33, "sexual pleasures of flagging"** / **line 74, "seethe harder"** / **line 120, "bear with my jerking"** — The register works for a Discord audience, but organisers reading this as a policy document (which is what §My Proposal asks them to treat it as) will discount it. It's not that the jokes are bad; it's that the piece oscillates between shitpost and RFC, and a reader can't tell which document they're being asked to act on. The ones that cost you most are those adjacent to your actual arguments.
- **Line 91, "`picoCTF` (rip) by `PPP` (I think??? Or maybe its `MMM`?)"** — A CTF reader knows this one, and the visible non-check on an easy fact undermines the harder empirical claims nearby (line 43's "even open weight LLMs are now better than any human at cybersecurity" is a big claim carried on no evidence).
- **Line 43** — This premise will stop a lot of readers cold. It's the strongest factual claim in the piece, it's doing enormous work in the argument, and it's asserted flat. Expect players to reject the whole argument here if it isn't supported.
- **Line 129** — The vetting proposal ("like how you don't let a random guy play in online titled chess championships") is the most consequential and most contested thing you say, and you concede it "goes entirely against the open nature of CTFs" in a subordinate clause and move on. Readers who got into CTFs the way you describe in line 170 — random high schooler, weekend to kill — will feel the contradiction before you acknowledge it.

## 4) Missing, for a CTF-community reader

- **The counterargument to ChrisWe (after line 72).** You present it and concede the field. Either answer it or restructure the piece around "he's partly right."
- **Any evidence for the AI-capability claims (line 43).** Even one data point — a challenge class, a benchmark, an observed solve time at a specific CTF — changes this from assertion to argument. Organiser-side readers will want to know *which categories* fall, since that determines what they can still write.
- **Who enforces the Trust Factor (line 156).** You propose bans, appeals, and a "central committee" without saying who constitutes it, who funds it, or why organisers would cede authority to it. `Organizers` is mentioned throughout but never positioned as the candidate body — if that's the implication, say so; if it isn't, the proposal has no subject.
- **Why teams would opt in.** The incentive story is missing. CTFtime points are the current coordination mechanism; your proposal replaces it with something that offers teams less freedom and no stated benefit. What does a top team *get*?
- **Cost to organisers.** You establish (line 64) that the LakeCTF writeup model was unsustainable for your team, then propose a system with more verification overhead. A small organiser reading this will ask what the per-event workload looks like under your scheme. That objection is pre-loaded by your own anecdote.
- **The non-western scene.** Line 118 bounds the pillars as "(**western**)" and the bolding suggests you know this matters, but nothing follows. A ruleset that only western CTFs adopt has an obvious failure mode worth one paragraph.
- **A concrete next step.** The post asks for community change but gives the reader nothing to do — no venue, no timeline, no "reply here / join this channel / the next meeting is at X." The hedgedoc links (lines 14, 185) are the closest thing; promote one into a call to action at the end.

---

**Two things that are already working:** the onboarding/upskilling/competition split (lines 92–129) is the most useful contribution in the piece — concrete, names real events, produces actionable criteria per tier. And the cultural-causes paragraph (line 172) — laissez-faire norms, young male population, allergy to authority — is the most honest diagnosis of *why* the community defected to AI, and it's the paragraph most likely to be quoted. Consider moving both earlier.
<!-- copilot-message {"tools":["Read (read): The Future of CTFs.md"]} -->
[Timestamp: 2026/12/31 22:33:24]