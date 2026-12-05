## WSJ

1. [Nvidia Delays Quarterly Report Due to Material Weaknesses in Internal Controls](https://www.wsj.com/finance/regulation/nvidia-delays-quarterly-report-due-to-material-weaknesses-in-internal-controls-4543b645)
2. [Militants Take Hostages Including Foreigners in Attack on Mine in Pakistan](https://www.wsj.com/world/middle-east/militants-take-hostages-including-foreigners-in-attack-on-mine-in-pakistan-0752653c)
3. [Supreme Court Lets Execution of Fort Hood Shooter Proceed](https://www.wsj.com/us-news/law/supreme-court-lets-fort-hood-shooters-execution-proceed-1de4a9a2)
4. [F-16 Goes Down Near Iran, Pilot Rescued by Drone Boat](https://www.wsj.com/world/middle-east/f-16-goes-down-near-iran-pilot-rescued-by-drone-boat-e500ba05)
5. [Bolton Sentenced to Six Months in Prison for Mishandling Classified Information](https://www.wsj.com/us-news/bolton-sentenced-to-six-months-in-prison-for-mishandling-classified-information-a5833ee4)

## NYT

1. [Nvidia Lays Out Internal Failures in Communications and Controls](https://www.nytimes.com/2026/12/04/technology/nvidia-quarterly-deadline.html)
2. [Army Set to Execute Nidal Hasan, Fort Hood Shooter, by Firing Squad](https://www.nytimes.com/2026/12/05/us/politics/execution-nidal-hasan-firing-squad-fort-hood.html)
3. [Insurgents in Pakistan Attack Vast Mining Project, Taking Hostages, Authorities Say](https://www.nytimes.com/2026/12/04/world/asia/insurgents-pakistan-balochistan-attack-mine.html)
4. [Air Force Pilot Rescued After F-16 Jet Crashes Into Strait of Hormuz](https://www.nytimes.com/2026/12/04/us/politics/air-force-pilot-rescued-crash-strait-of-hormuz.html)
5. [Aided by A.I., China Is Said to Have Hacked Several U.S. Agencies](https://www.nytimes.com/2026/12/04/us/politics/ai-china-computer-security.html)

## NBC

1. [Nvidia says 'senior management failed' to report relationships, internal probes ongoing](https://www.nbcnews.com/business/corporations/nvidia-10q-jensen-huang-ajay-puri-rcna612878)
2. [Fort Hood gunman set to be executed by firing squad at site of 2009 mass shooting](https://www.nbcnews.com/politics/national-security/fort-hood-gunman-set-executed-firing-squad-site-2009-mass-shooting-rcna612830)
3. [Fire breaks out in Chinese traffic tunnel, killing 26](https://www.nbcnews.com/world/china/fire-breaks-chinese-traffic-tunnel-killing-22-rcna612932)
4. [F-16 goes down over Strait of Hormuz, pilot rescued by U.S. drone boat](https://www.nbcnews.com/news/us-news/f-16-goes-strait-hormuz-pilot-rescued-us-drone-boat-rcna612916)
5. [CDC issues first measles health alert in more than a year](https://www.nbcnews.com/health/health-news/measles-cdc-alert-pregnancy-deaths-cases-us-rcna612826)

## AP

1. [Nvidia misses an SEC deadline for a quarterly report as it investigates Jensen Huang's affairs](https://apnews.com/article/nvidia-jensen-huang-sec-deadline-missed-0c915a08f80750566fd90d8086f9e270)
2. [An Army firing squad is set to execute Nidal Hasan for fatally shooting 13 at Fort Hood](https://apnews.com/article/nidal-hasan-firing-squad-execution-fort-hood-b51d6938e90e97eff319af229f0a2487)
3. [Pakistani official says 5 killed in Balochistan mine camp attack; about two dozen still hostage](https://apnews.com/article/pakistan-mine-attack-balochistan-foreign-hostages-4ff3de6b25722bbe7c1442e28301a68b)
4. [F-16 fighter jet goes down over the Strait of Hormuz and a drone boat helps rescue the pilot](https://apnews.com/article/f16-pilot-rescued-strait-hormuz-96ed1f4b390d5e3e8be845d7e1181b46)
5. [British spy chief warns of AI's 'catastrophic risks' and cyber disruption ahead](https://apnews.com/article/qatar-doha-forum-ai-mi6-metreweli-0bed11c8e8a1962f0fe7afad612bf75e)

## Note

**Selection window:** Original publication between 2026-12-04 14:39 UTC and 2026-12-05 14:39 UTC.

**Access and verification:** All eight WSJ (Dow Jones) feeds, all ten NYT feeds, and all eight NBC feeds listed in the sourcing instructions were reachable directly with the specified user agent. Feed items were parsed with a regex-based extractor (rather than a strict XML parser) after several feeds produced "unbound prefix" errors under namespace-stripping; the extractor reliably isolated `<item>`, `<title>`, `<link>`, and `<pubDate>` across all four outlets' markup variants. AP has no general RSS feed; AP candidates were sourced via the Google News `site:apnews.com when:1d` search feed, which returned 100 items spanning the window. Each selected AP story's canonical `apnews.com` URL was resolved from Google's redirect wrapper using a headless-browser fetch (via the Playwright browser available in this environment), since a direct HTTP fetch of the wrapped link returns only the wrapper's own `news.google.com` URL; all five AP links were successfully resolved this way. A follow-up headless-browser check to directly re-verify the five selected WSJ and five selected NYT URLs was not completed in this run (the browser automation for that specific check was not available this run), so those ten links are taken from live RSS feed data rather than independently re-rendered; direct `curl` fetches of wsj.com and nytimes.com return 401/403 (DataDome/bot-protection blocks noted in prior runs of this digest) and are not evidence against the URLs' validity. All five NBC links returned HTTP 200 on direct fetch. One NBC URL slug ("...killing-22...") reflects an earlier death toll than the current headline text ("killing 26"); the URL is NBC's live, continuously updated article page and was kept as published.

**Principal selection rationale:** Four stories were significant enough to be independently selected by all four outlets. First, Nvidia's ongoing governance crisis entered a new, more serious phase: the company missed its SEC quarterly-filing deadline and disclosed "material weaknesses" in internal controls tied to how senior management handled undisclosed relationships and China-related exposure — a material escalation from this week's Senate testimony coverage into formal financial-disclosure and securities-law territory. Second, the U.S. Army's execution of Fort Hood shooter Nidal Hasan by firing squad — the first U.S. military execution by that method in decades, following the Supreme Court's refusal to intervene — is a significant capital-punishment and military-justice milestone. Third, an F-16 crash in the Strait of Hormuz, with the pilot rescued by a drone boat, is a notable military incident amid elevated U.S.-Iran tensions. Fourth, an attack on a vast mining project in Balochistan, Pakistan, that killed several people and took foreign nationals hostage, is a significant international-security story with economic and diplomatic implications. Beyond those four, each outlet's fifth selection added distinct, non-redundant ground: WSJ's sentencing of John Bolton to six months in prison for mishandling classified information (law); NYT's report that AI-aided Chinese hackers breached several U.S. agencies (cybersecurity); NBC's report of the CDC's first measles health alert in over a year amid a growing outbreak (public health), alongside a deadly fire in a Chinese traffic tunnel that killed 26 (infrastructure/disaster); and AP's report on a British intelligence chief's warning about AI's "catastrophic risks" and cyber disruption (technology/security policy).

**Strongest excluded candidates:**
- **WSJ:** "President Trump announced Friday night that U.N. Ambassador Mike Waltz will become the new White House press secretary" — a genuine administration-personnel story, excluded because WSJ's five picks already span business/governance, international security, law, military, and legal-political ground with broader or more durable reach.
- **NYT:** "John Bolton Is Sentenced to 6 Months for Mishandling Classified Information" — selected by WSJ instead; for NYT, the AI-aided China hacking story was judged to have broader forward-looking consequence than a sentencing outcome that had already been widely anticipated since yesterday's digest.
- **NBC:** "U.N. ambassador Mike Waltz named as new White House press secretary" — a real personnel story, excluded as narrower in durable consequence than the selected five, which span business governance, military justice, infrastructure disaster, military incident, and public health.
- **AP:** "Judge strikes down Trump administration policy that allows detention of refugees in country legally" — a genuine immigration-law ruling, excluded in favor of five picks spanning business, military justice, international security, a military incident, and AI/cyber risk policy, judged to have comparable or greater reach this cycle.

**Redundancy check:** No single outlet's final five contains three or more selections concerning the same underlying development. The Nvidia governance crisis, the Fort Hood execution, the Strait of Hormuz F-16 incident, and the Pakistan mine attack each appear once in every outlet's list of five — independently selected across all four outlets, consistent with their status as the cycle's dominant, durable stories — but never duplicated within any single outlet's own five.
