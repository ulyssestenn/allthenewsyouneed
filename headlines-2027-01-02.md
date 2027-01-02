## WSJ

1. [U.S.-Israeli Strikes on Iran Trigger Mideast-Wide Retaliation](https://www.wsj.com/world/u-s-israeli-strikes-on-iran-trigger-mideast-wide-retaliation-01440435)
2. [California Court Rejects Newsom Bid to Commute All Death Sentences](https://www.wsj.com/us-news/law/california-court-rejects-newsom-bid-to-commute-all-death-sentences-686152e0)
3. [The U.S. is moving offensive military equipment into place for a potential second round of strikes in Cuba should President Trump order it, according to U.S. officials](https://www.wsj.com/politics/national-security/u-s-prepares-for-possible-second-round-of-cuba-strikes-renews-sweeping-demands-2532e965)
4. [AI Companies Face Backlash Over Mishandling of User Data](https://www.wsj.com/tech/ai/ai-companies-face-backlash-over-mishandling-of-user-data-e7187356)
5. [The Biggest U.S. Public Companies Have Become Job Destroyers](https://www.wsj.com/economy/jobs/the-biggest-u-s-public-companies-have-become-job-destroyers-cca673e6)

## NYT

1. [Massive Strikes in Iran and Trump's Unclear End Game](https://www.nytimes.com/2027/01/01/us/politics/trump-iran-strikes-end-game.html)
2. [Oil Prices Expected to Jump When Trading Resumes After Latest Strikes](https://www.nytimes.com/2027/01/02/business/oil-prices-iran-war-hormuz.html)
3. [Congressional Democrats Vow to Curb Trump's Use of Military Force](https://www.nytimes.com/2027/01/01/world/middleeast/iran-war-us-strikes-trump-congress-democrats.html)
4. [Among ICE's New Hires, Dozens With Red Flags, Including Agent in N.Y. Shooting](https://www.nytimes.com/2027/01/02/us/ice-agent-hiring-problems.html)
5. [A Comeback for Cash as A.I.-Assisted Hacking Attacks Multiply](https://www.nytimes.com/2027/01/02/world/canada/cash-ai-hacks.html)

## NBC

1. [Live updates: Iran launches retaliatory strikes after major new attack by U.S. and Israel](https://www.nbcnews.com/world/iran/live-blog/live-updates-iran-retaliatory-strikes-attack-us-israel-middle-east-rcna617424)
2. [Trump officials say China, possibly Russia are helping Cuba with drones](https://www.nbcnews.com/politics/white-house/trump-officials-say-china-possibly-russia-are-helping-cuba-drones-rcna617352)
3. [Rep. Ro Khanna says Trump articles of impeachment will be filed on Jan. 3](https://www.nbcnews.com/politics/congress/ro-khanna-trump-articles-impeachment-iran-cuba-rcna617428)
4. [Missile alerts across Ukraine minutes after U.S.-brokered New Year ceasefire ends](https://www.nbcnews.com/world/ukraine/russia-ukraine-war-new-year-ceasefire-ends-rcna617335)
5. [Michigan's largest circuit court disrupted by cyberattack, jury trials postponed](https://www.nbcnews.com/news/us-news/michigan-circuit-court-cyber-attack-jury-trials-rcna617353)

## AP

1. [US and Israel target Iran's leaders as Tehran's retaliation kills at least 16 across the Gulf](https://apnews.com/article/iran-us-israel-trump-khamenei-d9b59bdb470d0c2389b49999b4b51876)
2. [Democrats preparing war powers resolutions to halt Trump in Iran, Cuba](https://apnews.com/article/democrats-congress-trump-iran-strikes-ee915efaebf05114470a206e7ac2956d)
3. [US intel agencies brief Congress but provide no evidence Cuba was planning an imminent drone attack](https://apnews.com/article/united-states-cuba-trump-b122dbcad8d8a49c6a1238245b3a7799)
4. [New Year's storm batters California with flash floods, tornadoes and a mountain blizzard](https://apnews.com/article/california-storm-extreme-weather-9c0922154af5e0830910a7c9fe31dd13)
5. [Kashmir avalanches death toll rises to 72, several still missing](https://apnews.com/article/kashmir-gurez-avalanche-72623eba223384c77d8a69b67cb09cea)

## Note

**Selection window:** 2027-01-01 14:33 UTC to 2027-01-02 14:33 UTC, by original publication time (not update or feed-retrieval time).

**Access and verification:**
- All eight WSJ feeds, ten NYT feeds, and eight NBC feeds loaded and were filtered directly by each item's `pubDate`. One WSJ candidate ("Trump Auto-Tariff Increase Tees Up More Talks With Canada") was excluded after verification: it shares its article URL/slug with a story already published and selected the prior day, and its new `pubDate` reflects an update to the existing article rather than original publication, so it was dropped rather than counted as new.
- NBC's flagship item on the renewed Iran war appeared in the fetched feeds only as video segments; the standalone text article was located and verified via NBC's `/world` topic page rather than the RSS feeds, and its original-publication timestamp (`datePublished`, 2027-01-02T10:57:35Z) was confirmed from the page's own metadata before inclusion.
- AP does not publish a general RSS feed. Candidates were sourced from the Google News search feed `site:apnews.com when:1d`. Google News wraps AP links in obfuscated redirect IDs; these were resolved to canonical `apnews.com` URLs by replaying Google News' own internal decode flow — fetching each article page for its embedded signature/timestamp tokens, then querying Google News' `batchexecute` endpoint with those tokens, the same mechanism the Google News web reader uses — not by guessing. Direct `curl` access to `apnews.com` itself, and outbound web search restricted to `apnews.com`, both returned bot-blocked results, so headline wording for AP items is taken from the Google News listing (itself sourced from AP's title tag) rather than from a fetched AP page body.

**Principal selection rationale:** The dominant development of the window is the renewed U.S.-Israeli military campaign against Iran and the region-wide retaliation it triggered — it surfaced independently as each outlet's lead story. Because the story has several genuinely separate durable consequences (the war and its uncertain endgame; the economic shock to oil markets and Gulf shipping; the domestic political/constitutional fight over war powers and a threatened impeachment; and a parallel, distinct escalation track with Cuba, including a credibility question over the intelligence used to justify the Cuba strikes), multiple outlets' lists include two or three items tied to this broader complex rather than treating it as a single redundant entry.

**Strongest excluded candidates:**
- **WSJ:** "The next Congress starts at noon on Jan. 3 with a brand new look" — a solid institutional story about the incoming Congress, but more descriptive/preview-oriented than the discrete developments selected.
- **NYT:** "The Los Angeles Flood Control System Confronts a Deluge" — a substantive infrastructure story amid the same New Year's storm system AP and WSJ covered, but framed as an explainer rather than a new discrete development, and narrowly edged out by the ICE hiring-oversight story.
- **NBC:** "Propane tank on truck's makeshift stove blamed for NYC explosion that injured 8" — a serious public-safety incident, but its significance diminished once the cause was confirmed as an accidental equipment failure rather than anything with broader institutional or security implications.
- **AP:** "A stark new year for Palestinians in Gaza as Israeli strikes kill at least 18" — a real and tragic escalation in a parallel conflict, but judged lower-priority than a fresh, fast-moving disaster (the Kashmir avalanche) and the California storm, given recurring Gaza strike coverage in recent digests.

**Redundancy check:** WSJ (Iran strikes; Cuba strike preparations) has two items tied to the broader Trump-military-intervention complex — a distinct war theater each, not treated as redundant. NYT (Iran strikes/endgame; oil-market fallout; congressional war-powers pushback) and AP (Iran/Gulf strikes; Democrats' war-powers resolutions; Cuba intelligence-credibility story) each have three items tied to that complex; in both cases the three reflect genuinely different durable consequences — the war event itself, its economic or institutional fallout, and a distinct foreign-policy justification question — rather than three versions of the same fact. NBC similarly has three (Iran live updates; Cuba drone-intelligence allegations; the impeachment-articles story, which itself spans both Iran and Cuba) for the same reason: direct war reporting, a foreign-interference allegation specific to the Cuba theater, and the domestic political consequence are distinct angles, not restatements of one fact.
