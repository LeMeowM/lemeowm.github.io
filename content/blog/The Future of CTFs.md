---
title: CTF manifesto and the future of competitive Cybersecurity
date: 2026-12-29
tags:
  - ctf
thumbnail: n/a
---
> CTFs are dead. Long live CTFs.
## Forward
During day 2 of CCC 2026, `H4TUM`'s captain `cato447` called together a meeting to talk about the future of CTFs in the AI age, and a frankly astonishing amount of people showed up to if not also talk about it, at least listen to him.

Unfortunately, CCC is not the quietest place, and talking without a microphone and with >50 people was a futile endeavour; but not all was lost. After the meeting (when most of the people went off to grieve the death of our little passtime at the first `Organizers` organised event: CTF Funeral, hosted by our very own Dr. `cyanpencil`), a couple important members of the community stayed to try to save CTFs, or at least some version of it. I would specifically like to thank `killerdog`– captain of `Kalmarunionen` and organiser for ECSC, and `k4lizen`– captain of `polygl0ts` and vice-president of `Organizers` for their contribution to ideas and opinions, `jammy` from `dicegang`, `newton` from `FluxFingers`, as well as everyone else who's names I didn't catch during our talk.

Before and during this talk, we, as the teams that were contactable, were asked to answer some questions, where the results were compiled here: https://hedgedoc.cit.tum.de/9HFhbirYQQa7X7FBhSm7sg.

I'll try to attribute the ideas to whoever came up with them, but if not stated, everything here is my opinion and my opinion only, and I would very much invite you to come talk to me and convince me otherwise. I am entirely open to discuss more, and will update this document as more people come to me.

> If this document get traction outside of the CTF community I will explain in more detail what CTFs are and why this is important, but until then I will go off the assumption that you know what is going on.

# The State of the Union

CTF's at the moment is having a midlife crisis: its losing it's identity as it cannot do what it set out to. LLM usage is destroying the competitive integrity and CTFs can no longer reflect an accurate image of what cybersecurity looks like in the real world, and instead will have to become a sort of simulacra of it, like how chess stands in for battle tactics.

## Shareholder perspectives :vomit_face:

To explain this I will imagine this through 3 perspectives: the player, the organiser, and the industry.

### The CTF Player
What are CTFs to a CTF player? 

If you would ask the players at CCC, the response you would get would basically be unanimous: a way to have show off cybersecurity knowledge and skills, to form a community, and to maybe indulge in the sexual pleasures of flagging hard challenges.

I personally found the beauty of it to come from the simplicity of it all. Someone (sorry! I forgot who it was) at our talk put it extremely succinctly, the maxim of the experience of the CTF was that, without negatively affecting the experiences of other players around you, use whatever means necessary to solve a problem: let that be tools, infrastructure, or human resources you have access to. The open ended nature of whatever means necessary drew me and I believe a lot of people to this passtime.

The first and third goals of showing off and fun are generally quite self-explanatory, but "community" is a quite vague concept. For what its worth, I am quite new to the CTF community, and hence my ideas of what it means for the community to exist might be very different from what you might imagine it to be. For the sake of this opinion piece, I will take it in as broad a term as possible, and take it to be the socialisation aspect of solving cybersecurity challenges, let that be the ability to contact professors and other industry professionals during a CTF to get information – I personally find it really funny that we as `Organizers` can literally ping `@isogenies` on discord for help with isogenies – or post-CTF discussions about difficult challenges where we get to discuss with other members of the community with the same passions, or even in-person events and finals, where you can finally put a face to the discord tag you have discussed with for hours on some esoteric voodoo magicks of analytic geometry.

I would argue that the omnipresence of AI in the modern age means that we cannot have all 3 with the modern system, and the only way to keep it, would be for a new system to be formed and institutionally implemented (which I will propose a possibility later).

The argument goes as follows:
I take the following premises to be true:
- Cybersecurity today cannot exist independent of AI.
- Full slopping (without having a human in the loop), is both not fun in the long term and not helpful for learning.
- Even open weight LLMs are now better than any human at cybersecurity, the only difference is how fast the teams are at burning tokens.
- LLM detection is inherently inaccurate and even with the collaboration of AI companies will never be 100% due to being able to just ask questions.

It logically follows that:
- To show off cybersecurity skills, we must include AI in some way shape or form.
- At any point that previously, we could have asked a human for help, we know we could just ask AI and get an as good, if not better answer.
- 


#todo: the rest


### The CTF Organiser
Simply put, a CTF organiser writes challenges for them to be solved. 

But more seriously, the more important question is do we even consider someone who put your challenge to an AI who immediately spit the flag out to have really *solved* the challenge? Most members of the community would say no.

#todo: i dont like this paragraph, need to rewrite it so it flows better and then add more details
The current state of having to write challenges that might not even be seen by a human, or having to police the compliance of AI regulation is not sustainable for the future of CTF competitions. I personally am a committee member of `polygl0ts`, who organised `LakeCTF` this year with a novel format of being invite-only and requiring an explanation of each solved challenge in the form of a writeup. The workload for us administrators was impossible to keep up with and although we are a decently small organising team, the shadow of AI permeating over the community needs to allow for the organisation to be easier.

The workload problem was threefold:
- Our team was small, and ironically, the 

### The Cybersecurity Industry

Historically, CTFs used to be a great manner to show off to industry members that you knew your shit and could be trusted to handle cybersecurity, as well as a way to get into contact with people already in the industry in events like `DEFCON` and `insomnihack`.

The problem is that modern CTFs no longer reflect the state of cybersecurity in the wider world. The skills required are simply not the same anymore. A few examples that were given during our discussions were things like setting up environments, being able to write quick and dirty python scripts.

#todo finish this part

## What does this mean?

Simply put, our current state of CTFs are completely incompatible with the future with AI, and hence we need to handle 2 different problems: what will (legacy) CTFs look like in the future, and what do we want to replace CTFs as a way for people to use as a gateway into security that still uses LLMs?

#todo more implications

## Disagreements and other opinions

### ChrisWe
I had an interesting discussion with `ChrisWe`, a fellow `Organizers` member and future president of `flagbot` and `Organizers` whilst writing this who vehemently disagreed with me on the point that CTFs are only recently losing connection to cybersecurity research. He states that as a baseline, CTFs have been an unrepresentative simulacra of cybersecurity for ages, with epitomes of categories like the extreme userspace pwns being a brainjerking event that has absolutely no basis in reality other than puzzlesolving. CTFs as a concept are meant to require you to be good at problem solving and learning stuff fast, and the existence of AI within cybersecurity does not change that this will still be a valuable skill to have. Like the invention of the calculator didn't stop people from needing to learn arithmetic, the development of LLMs still need us to be able to quickly pick up what is going on. Regardless, this view of CTFs still requires it to be low-LLM as a minimum for it to still function as a fun mental game that shows off important skills in this day and age.

He also told me elite pwners will mald about the userspace comment and that they should "seethe harder". I don't play pwn; don't @ me, this is all his opinion.

I personally see this view as understandable, but still does not change the need to display to those holding the wallets (defence companies and government agencies) that we are willing to move on to the 21st century and integrate AI into our competitions.

### k4lizen

#todo

### Crazyman
Between `LakeCTF Quals` and `Cyber Mimic Defense Finals`, I reached out to `Crazyman` from `r3kapig` who was warned for having invited a team who ended up not playing whilst inviting another team who got banned for cheating, circumventing our tree-based ban system. I want to note this is not his fault that the child team did this, but that was the context of why i reached out to him. Regardless, he has been slopping like we are today since over a year ago, and hence has been blackpilled much much earlier than us. He is also something like the closest thing to a Chinese equivalent to `killerdog` I can contact in a normal capacity, which gives me a nice alternative viewpoint.

Generally he believes that competitive CTFs have "absolutely no future", though he finds that a pity. He doesn't think it can return even to how it was in 2025; comparing CTF players to textile workers displaced by the spinning jenny since AI easily thinks of things he couldn't manage in a whole day. He derives this mainly due to his belief that online detection will never be good enough to catch all cheaters, as anyone half decent can ask for a hint and use that to beat 90% of other players without it ever being detectable, kind of like the chess grandmaster with a buzzer up his ass which buzzes whenever he is on a critical move being a solid 500 elo above one without. This lack of trust then breeds resentment which is not good for community building. His hypothetical is a team with no known Linux kernel experts beating a team with established ones to first blood on a kernel challenge; he admits they may simply have new talent, but says it's hard not to wonder, and by wondering, its hard to ever treat them as part of the community.


lack of trust -> the hypothetical team without kpwn experts blooding a kpwn chall, ai ban can never be truly 100%, since like killerdog said "i can full clear any crypto section with like 5 questions to chatgpt even if it doesnt give me the flag and i will be able to explain every single step"

hypocrisy -> people dont write challenges for humans: looking at you l3ak, talk about black alps and that horrific backdoorctf crypto chall



#todo finish

# The Future of Legacy CTFs (Jeopardy and A/D)

Some might call this ludditeposting, but there is something genuinely fun about our current formats of CTFs. With the fact that everyone can host their own Jeopardy competition, the loose form of what a "challenge" even means, to even the 

Note that this seems to be an entirely online problem. It is generally accepted that onsite CTFs are more alive than ever, and 




## Online CTF Archetypes

Generally, the community agrees with my prescription that full slop LLM usage has no place in CTF competitions, but the exact amount it should be allowed has been heavily debated. I argue that the main reason for this disagreement is not on any philosophy of how AI should be used, but a balancing act of 3 different goals a CTF should fulfil: onboarding new players into playing more CTFs, upskilling and teaching existing members more tools and concepts, and competing to flex on others how big your brain is. Each of these CTF goals have different requirements and I will show this through the 3 CTFs I think embody these concepts extremely well: `BjörnCTF` by `flagbot`, `picoCTF` (rip) by `PPP` (I think??? Or maybe its `MMM`?) and `LakeCTF` (specifically Quals 2026-2027) hosted by your's truly at `polygl0ts`.
### Onboarding
Like any population problem, the 2 numbers that determine the future of the population is the rate of people joining the population, and the rate of people leaving. A good onboarding pipeline is the backbone of a healthy growing community, and hence we need to define what it means for a CTF to be good at bringing people into the scene.

For us Swiss CTF players from `polygl0ts` and `flagbot`, the yearly event that we use as a sell is generally `BjörnCTF`, hosted decently early in the academic year and gives the players a taste of the community, the raving gummy bears, and access to easy enough challenges that new players can realise that they don't need to use AI to play.

From this we can infer the important aspects to an onboarding CTF is something along the following:
- Awareness of the realities of the new people who arrive into the community, and how entrenched they are in using AI for all other parts of their lives
- Events be organised during the times of year that people actually are starting out on: start of semesters, ECSC quals season etc...
- A (local) community to latch onto
- Writing the easy cookie cutter challenges for people just coming in
- Destigmatise hosting these sorts of introduction CTFs

### Upskilling
After people get into the community and start their addiction to digital string spelunking, we need to give them an outlet to get more information fast about it in a community-wide and centralised way, such that we can not only give guidance, but share information and culture.

Currently, the most optimal manner of learning is some variation of spending hours on a difficult challenge, and then afterwards talking to someone (or something) better to build yourself up. As much as just learning concepts through an AI easy, it really relinquishes the control over community building and the understanding of norms to the whims of AI companies, which does not inspire the most hope.

I think I speak for a large portion of the CTF population in that `picoCTF` and `picoGYM` as an extension was a large part of our development as CTF players. A long-term learning environment, with zero stakes and prestige, yet well respected within the community is really lacking in this modern age (with the exceptions of [CryptoHack](https://cryptohack.org/) and certain countries' cyber teams who have open challenge lists), and although we are working hard as `polygl0ts` and `flagbot` to combat this with our own `friday.polygl0ts.ch` platform, the internal training programs aren't the same as a wide reaching institutional-level training system.

Again important aspects seem to be:
- Low to no stakes to reduce AI usage drives
- Easy and public resources to learn and not only challenges, better if "solving" means explaining and not only flagging
- Embodying the culture and norms that we take for granted in the community
### Competition
Its all good to learn and go through training arcs but what are we really doing it for? In the past *the* CTF everyone would train for every year to show off at was `DEFCON CTF`, but as they are more industry-sided than player-sided at this point, and have too much historical importance for it to ever get away with reducing AI usage. If the only reason for playing `DEFCON` qualifiers is to win, then the purpose of that CTF is to use as many tokens as possible, and not anything else we purport it to be.

> Keep in mind that although I'm saying `DEFCON` quals was a tragedy, that does not change the importance of it within the CTF community's mind. In a similar sense, `ECSC` and `ICC`, alongside `DEFCON` form 3 of the most important pillars of the (**western**) CTF scene, and any changes we make to the community **has to** include them, or else it will never stick.

Instead (bear with my jerking for a second), I feel like `LakeCTF 2026` is a better model for future competitive CTFs. We specifically went with an invite-only system, where we invited (mostly >:( ) trustworthy teams that could then choose to invite other teams with the risk that if the invited team was caught cheating, their parent team would be removed from the competition as well. This, alongside active monitoring of network connections and asking for people to submit writeups of their solves means that we wanted to put social pressure on both the organisation and the actual event to stop them from using AI, allowing for a more chill event overall.

My personal opinion is that regardless of all that we did to reduce the likelihood that people use AI, we must have missed a variety of teams who used it silently: specifically during the last 30 minutes.

To have a future in competitive CTFs, it seems that the important things to keep in mind are:
- Genuinely equal playing grounds (let that be with or without AI) for competitive integrity
- Trustworthy institutions for determining cheating
- Societal reasons to reduce the urge for players to slop, by either the use of the carrot or the stick

I would suggest a more all encompassing culture of vetting for players for such competitive CTFs. We as `Organizers` already do not take players we don't know in person, the only way of joining the server and playing as a member is to physically join a meeting where we play a CTF and have one of the admins give you the member role from showing up. Similarly, I suggest that opening these competitive to new players should be done extremely carefully, like how you don't let a random guy play in online titled chess championships. This goes entirely against the open nature of CTFs, but I feel like this is the most plausible solution. Perhaps organisation and infrastructure would need to be developed for this, but in the long term in my humble opinion, this would be the healthiest for the scene.
 
### Low-LLM vs No-LLM

After all this, we still end up with one question: how much LLM is too much LLM? We at `polygl0ts` believe that CTFs are a mental exercise anyways, why delegate? There are other teams that disagree, instead bringing up the strange local maxima of pre-slopping CTFs to have everything set up and organised before the CTF even starts, which again has to interact with LLMs and shows off the inequality.

Furthermore, how would online CTFs ever delineate between the two? As a baseline, developing AI detection infrastructure is something most people agree would be good, but there would be no way of detecting the difference between the low-LLM and no-LLM except for the honour system, or draconic acts such as installing keyloggers or screenrecorders for all players. Furthermore, would it even be worth it to build up shared infrastructure if that would give a standardised system for slopper to test against? 

I don't have any answers for this, we prefer enforcing that no LLMs interact with the platform, and trusting the honour system that people don't slop our challenges locally, but at the end of the day this is still an area that needs further discussion.

## My Proposal

To help the further survival of CTFs, I propose the following institutional and cultural changes
### Institutional changes

Reminder that this is simply my ideas and need a LOT of workshopping before we can actually implement it, and this is *only* for the legacy systems. I will go on about what we want for the next generation later.

Regardless of what we do, we need to make sure that `DEFCON`, `ECSC` and `ICC` follows, which given that `BBB` seems to be willing to play ball and `killerdog` has power, this might be easier than expected so long as we have good ideas to try out.

1. Have a community-wide agreement on ruleset, either low- or no-LLM (organisers' choice), and organisation system. This could be by co-opting ctftime, or by creating a replacement platform. God knows ctftime is living on borrowed time.
2. Work together with existing and new CTF organisers to help set up introduction CTFs, both for onboarding, as well as for people entering the community to be able to play competition CTFs.
3. Set up some sort of Trust Factor system for teams. 
	1. This could be top-down, with some central body believing the organisers of some CTF to be trustworthy enough to vet teams, as well as the fact they are using the standard ruleset, can mark the CTF as a way of gaining Trust from the community, somewhat like how CTFs give ctftime points currently. 
	2. Furthermore, CTF organisers should be able to opt into some sort of ban-list to uphold multi-CTF bans for teams who cheat, to further the punishment. This could act like yellow cards in football, where you get warned but cannot play the next game and so on.
	3. Given that the bans are handed out for not only their own CTFs using tools that if given to the wider community, would make AI detection harder, there should be an appeal process, as well as a private evidence sharing process to a central committee to handle such cases.
	4. This could also be bottom-up, with certain teams we find trustworthy completely ignoring the scoreboards, and just caring about an internal league system, where we only really compete against teams we vet. This idea comes straight from `FluxFingers`'s https://flag-league.github.io/. I don't like this idea because I feel it doesn't really do enough.
4. This approach would allow CTF's with in-person finals to only allow those with a certain level of Trust to qualify.
5. Build infrastructure for this more standardised system, rCTF v2 is almost abandoned anyways, we might as well pick it up for our own sake. Or if `es3n1n` wants to do it himself that would be cool too.

### Cultural changes

For as long as I have been playing CTFs, the only 2 real rules we had set up was:
- Attacking Organizers Infrastructure is Forbidden (woahhhh he said it!! he said the thing!!!)
- Don't mess with or collaborate with other teams. In fact, ignore them until the CTF is over (optional)

This liberal view on the competition allowed the scene to grow fast in a quite grassroots way. The low barrier of entry for hosting your own CTF meant any random high schooler with an internet connection and a weekend to kill writing challenges could host a competition for their high school club. In fact, this was how I got into it.

Unfortunately, this also causes the culture to lean in a very laissez-faire manner, given that the whole goal is to get past security with all manners at your disposition; and given the young adult, mostly male (at least when starting out :3) population of players, is it really a wonder that we have trouble with any forms of authority? Is it really that strange that as soon as it was discovered that AI could solve challenges faster than us, we jumped on that to improve our scores?

Then it also shouldn't be much of a surprise that I believe we would need to shift our culture to be able to shift to a better form. Chess as a game could never work if people expected Grandmasters to play against Stockfish and a 12 year old with an engine on his phone all in the same competition. Competitive programming has gone through the same problems, and the community became so paranoid that the USACO team dropped their entire top cohort out of fears of cheating.

Whatever system we end up selecting, we as a community must trust that it works, and have a similar enough view on AI usage that by the time people are engrained enough in the community to attend competitive events, they are comfortable with the idea that LLMs are a great tool for learning, but not a tool for cutting corners at getting good *results* at CTFs.

## Open Problems

Although I propose a lot of solutions, there still exists a large amount of problems I have not considered, or I have considered and don't really know how to solve. Here are a short list of them that I believe are important. I will keep this updated as I come up with new ones.

- Should we allow tools that were written by AI in no-LLM CTFs if they were published before the CTF started? It might seem easy to say yes, but then should we allow teams to use personally LLM generated snippets from before the competition started? How would we be able to tell apart some pre-generated internal tool from slopping during the competition?
- Given that the internet is changing to be more and more catered to serving LLMs instead of humans querying for data, is it even possible for CTFs to be human lead in the future?

Furthermore, there are a lot more ideas that the fellow members of the community have written up here: https://hedgedoc.cit.tum.de/ScgrE9uVToislXbvW--EUA

# Ideas for the next generation Cybersecurity Competitions

I'm going to be frank, I don't really care for this as much as the first (because I like playing the old CTFs), and although `killerdog` focused a lot on it, it is more of a problem for the organisers of national level competitions and of pedagogical philosophy for me than anything concrete, and hence my opinions are a lot more vague with less of a focus for possible solutions since I have no dog in the fight (grrrrr Team France pls take me this year ~~if you still exist~~).

That being said, this part is going to be a LOT less organised than the previous section, simply due to the fact that this post is already inching slowly towards 5000 words and I want to post this sometime this year (I failed).

When discussing with `k4lizen` and `freddie` (which is not his real name? why call yourself freddie?), the question of what *goal* would this new generation gamified cybersecurity competition need to fulfil, and how would we sell it came up. For the first question, `k4lizen` brought up the point that if we need it to simulate real world cybersecurity, using AI and everything, why would we ever bother playing the gamified version, when doing the real thing has benefits such as bug bounties and perhaps even juicy 0-days? The answer we came up with was to give players a chance to interact with something more dangerous without the real risk of losing your job because "Sorry, when attempting to clean up my work, I accidentally deleted the entire database." from a bad prompt. For the second, `freddie` brought up the fact that the CTF brand is *extremely* strong, and doing anything to step away from it, even for a better format, would be throwing the baby away with the bathwater. I generally agree with this, and agree we should probably put it under the name of a different format instead of an entirely new system, sort of like how we have Jeopardy, A/D, and KOTH but they're still called CTFs.

That being said, `killerdog` did propose a sort of incident response simulation, where all teams have access to the same local model and some sort of simulated infrastructure, and have a cyberattack unleashed upon them, where they have to quickly decide what to prioritise and figure out what was seized and how. This plays with the risk of bad prompting, as well as fixes the inherent inequalities of everyone with their own LLM models.

--- 

notes from other players, remove before posting:

**Freddies notes**:
- appeasing existing CTF players, a nostalgia trip
- new gen needs to take into account:
	- competitiveness -> necessary to keep people in the scene, probably most important and not pay to win
	- freddie doesnt talk to 14 year olds (except his cousin), but theyre all ai raised. people will all be looking for how to use ai
	- those coming in doesnt really interact with the super p2w teams
	- fearful of the future of the format of the ctfs
	- value in keeping the branding of CTFs for the future formats
k4lizen notes:
- to differentiate for sloppers, you have to have challenges that mirror real world experiences: but then why ctfs and why gamify? -> kd response is to have some dangerous situations where there are no actual risk like the defending from a cyberattack using a standardised model.
