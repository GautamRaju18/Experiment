# Strategy v1: Career mobility for India's frontline workforce

Draft for discussion, 18 Dec 2026. No code decisions are final.

Labels used throughout:
- **[FACT]**: from a cited source (see Sources)
- **[HYPOTHESIS]**: something to test in interviews or the pilot
- **[ASSUMPTION]**: our working choice until data says otherwise

---

## 1. Brutally honest evaluation

**Verdict:** the problem is real and the timing is good. But the idea as briefed ("a platform that upskills gig workers into managers") is the edtech version, and it is likely to fail. The version that can work is narrower: **a promotion-readiness service that employers pay for, where the worker is the free, primary user and owns their record.**

### What is going for it

- **Large, growing workforce.** NITI Aayog estimated 7.7M gig workers in 2020–21 and projects 23.5M by 2029–30 [FACT: projection, 2022 report].
- **Formalisation tailwind.** The Code on Social Security took effect on 21 Nov 2025. It is the first law to define gig and platform work [FACT]. Budget 2025 announced ID cards and e-Shram registration for about 1 crore platform workers [FACT]. More workers will have a verifiable identity and work history, which is the raw material for a skill passport.
- **Dark stores keep multiplying.** Blinkit reported about 2,027 fulfilment centres at the end of Dec 2025, with Instamart and Zepto each above 1,000 [FACT: reported, counts vary by source]. Every new store needs shift leads and a store manager [HYPOTHESIS: number of supervisory roles per store still to be measured].
- **"Skilling without jobs" is a known failure.** PMKVY placement outcomes are poorly tracked, and official and independent figures disagree [FACT]. That leaves room for something tied to outcomes.

### Why this could fail (ranked)

1. **Promotion slots are scarce.** One supervisor oversees many associates [ASSUMPTION: about 1:15–30, to validate]. Training 100 people for 5 openings creates frustration, not mobility.
   → Start from the employer's open roles, not from the supply of workers.
2. **Employers don't trust outside certificates.** Frontline promotions are decided by observed reliability, so a course certificate will carry little weight.
   → Co-design assessments with the employer and have the employer's own supervisors score part of them. Use evidence from real work.
3. **"Moving up" may mean a pay cut for gig workers.** If a delivery rider earns more per month in gross terms than a salaried warehouse associate, the ladder starts with a step down [HYPOTHESIS: must test; it could kill the "rider → ops" story].
4. **Time is money.** Every hour spent learning is an hour not earning, so long courses won't be finished.
   → Units of 10 minutes or less, done in employer-paid or shift-handover time.
5. **Who pays?** Workers can't and shouldn't. Employers pay for hires and retention, not for learning. So this is really a talent business, with a risk of drifting into a low-margin staffing agency.
   → Price on outcomes, and make the assessment data the moat.
6. **Crowded adjacent space.** Vahan (voice-AI recruiting), apna, WorkIndia and BetterPlace (placement plus upskilling) own entry-level hiring [FACT]. Our wedge has to be the *second* job, i.e. progression [HYPOTHESIS: that they underserve it].
7. **Outcomes are slow.** Promotion cycles may be longer than 90 days.
   → The pilot uses leading indicators plus a pre-agreed commitment from the employer to interview candidates.
8. **Data risk.** The DPDP Rules were notified in Nov 2025, with the main obligations applying from 13 May 2027 [FACT]. Assessment data could be used *against* a worker, for example to deny them or let them go.
   → The worker controls who sees their passport, and consent is recorded per employer.
9. **The AI trap.** An LLM adds little to the MVP. Building a chatbot instead of employer relationships is the most likely way to burn the first 3 months.

### Weak assumptions in the original brief

| Brief says | Reality check |
|---|---|
| Gig worker → Manager | The realistic first move is one rung: associate → shift lead |
| All of India, all roles | One role, one city, one employer type |
| Course + certificate | This model alone has a poor record of turning into jobs |
| Workers want to be managers | Many may want pay or stability instead. Ask them |

**Bottom line:** build a **Shift Lead Readiness Programme**. A warehouse or dark-store operator uses it to find and prepare internal candidates for supervisory roles, and every participant leaves with a portable, worker-owned record of what they can do.

---

## 2. The three problems worth solving

1. **Employers can't reliably pick or prepare frontline supervisors.** The best picker is not necessarily a good shift lead, external hires lack floor knowledge, and attrition makes it worse. Industry commentary names scarce skilled supervisors and high attrition, but only qualitatively [FACT: no hard India numbers found].
   *Who pays:* employers.
   *To validate:* how they pick shift leads today, openings per quarter, and the cost of a bad pick.
2. **Workers' experience is invisible.** Years of stock counts, training new joiners and fixing wrong orders leave no record that a next employer can trust.
   *Who benefits:* the worker first, then any employer they apply to.
3. **The first-rung skill gap is narrow and teachable:**
   - shift reports in Sheets/Excel or the employer's WMS
   - productivity maths (units per hour, accuracy %)
   - building a roster
   - stock reconciliation
   - handling escalations and people

   These can be taught in short, practical, Hindi/regional-language units.

Not choosing yet: general English, entrepreneurship, the rider → fleet path, salary benchmarking.

---

## 3. Best initial worker segment

**Picker/packers and inventory associates with at least 1 year of tenure, in quick-commerce dark stores and e-commerce/3PL fulfilment centres, in one city cluster.**

**Why not delivery riders first:**
- they are dispersed
- they are paid per order, so their time cost is highest
- a move to ops roles may cut their pay [HYPOTHESIS]
- platforms have little incentive to take good riders off the road

Riders come in Phase 2 through paths attached to dark stores (rider → dark-store associate or fleet coordinator).

**Why dark stores and fulfilment centres:**
- workers are concentrated on sites
- there is a clear role ladder
- new stores create new supervisory roles
- the employer can measure outcomes

**City: Hyderabad** (decided 18 Dec 2026). The field plan, languages and local ecosystem are in [03-hyderabad-pilot.md](03-hyderabad-pilot.md).

---

## 4. Most promising first career transition

**Associate → Shift Lead / Team Lead** (also called "shift in-charge"), not straight to Warehouse Supervisor.

- It is one rung up, it has more openings, it can be prepared for in about 6 weeks, and the employer can decide within the pilot window.
- **Credibility anchor:** map our competencies to the national standards rather than inventing a taxonomy. The Logistics Sector Skill Council has a Warehouse Supervisor qualification (LSC/Q2307). The older version lists NSQF level 3, and later references cite level 5 [FACT: check the current version on nqr.gov.in].
- **We never claim our record is NSQF-accredited** unless it formally is.
- **Phase 2:** Shift Lead → Warehouse / Dark Store Supervisor.

---

## 5. The MVP

Principle: **the smallest product that can produce one measurable promotion.**

### Worker app (mobile web, Hindi + English, cheap Android, slow networks)

1. **Onboarding by tasks, not titles.** The worker taps what they actually do ("I count stock", "I train new joiners", "I fix wrong orders") and adds years and site.
2. **Experience → competencies.** A fixed task→competency mapping table produces their profile, which the worker reviews and corrects. No AI.
3. **Readiness view.** For example: "You already have 6 of 10 skills for Shift Lead. Missing: roster, shift report, productivity maths, escalation handling."
4. **10 micro-lessons**, each 7 minutes or less: visual or video, followed by a 3-question check.
5. **4 practical simulations scored with rubrics:**
   - **Stock mismatch:** the system shows 48 units and the shelf has 41. Find the cause and write the adjustment note.
   - **Roster:** schedule 12 people across shifts, given leave and a volume forecast.
   - **Productivity:** compute UPH (units per hour) and accuracy from a day's data, and spot the struggling picker.
   - **Escalation:** a delayed order, an upset customer and an absent picker. The worker chooses actions, then does a role-play scored by a real supervisor.
6. **Skill passport.** A link the worker controls, labelled: *"Assessed by [Platform] with [Employer] supervisors. Not a government certification."*

### Employer dashboard (desktop web)

- Cohort list with each worker's competencies, simulation scores and supervisor sign-offs.
- A "Nominate for interview" action, plus outcome tracking: interviewed / promoted / pay change / still employed at 90 days.

### Admin (us)

- Edit content and rubrics, create cohorts, export outcomes.

### Out of the MVP (and when it comes back)

| Feature | Comes back when |
|---|---|
| Voice onboarding in regional languages (speech-to-text suggests tasks, worker confirms) | Pilot shows that typing or tapping is the drop-off point |
| LLM feedback on written simulation answers (a human gives the final score) | Supervisor scoring becomes the bottleneck |
| Job marketplace | We have assessed candidates from more than one employer |
| Multi-city, payments, native app | After a paid second cohort |

### Data model sketch

`worker`, `employer`, `site`, `cohort`, `competency`, `task_competency_map`, `worker_competency` (source: self / supervisor / assessment), `lesson`, `simulation`, `attempt`, `rubric_score`, `nomination`, `outcome`, `consent`.

### Stack (after cohort 1, not before; the pilot runs on Forms + WhatsApp + Sheets)

- One FastAPI app with PostgreSQL, as a single deployable in Docker on one small VM plus managed Postgres.
- Still to choose: server-rendered pages (lightest on cheap phones) or a small React/TypeScript frontend.
- The existing `index.html` is a US-flavoured concept (OSHA, ASCM, Coursera) and will be replaced.

### Pilot success metrics (targets, not facts)

- 30 or more workers enrolled from one employer, with at least 60% completing.
- Competency gain: baseline vs final simulation scores.
- At least 10 nominated for interview, and at least 3 promoted or offered the role within 90 days of completing.
- The employer says yes or no to paying for cohort 2, and at what price.
- Worker satisfaction and willingness to recommend.

### Kill / pivot criteria

- **No employer will commit interview slots before the pilot:** the pain isn't strong enough.
- **Under 30% complete, even with employer-given time:** the format is wrong.

---

## 6. First 90 days

### Weeks 1–3: Discover (no code)

- **Interviews:**
  - 30 workers, at least 10 of them with 2+ years' tenure
  - 10 supervisors or store managers
  - 10 ops heads, HR leads or founders

  Questionnaires are the next document.
- **Pull the standard:** get the LSC Warehouse Supervisor qualification and its national occupational standards from nqr.gov.in.
- **Collect 50 real job postings** for shift lead and supervisor roles in the pilot city. They give us real required skills and posted pay ranges, which is our only source for salary estimates.
- **Decide** the city, the role naming and the languages.
- **Gate:** at least 5 of 10 employers rank supervisor readiness as a top-3 problem, and at least 2 agree to discuss a pilot. Otherwise, rethink.

### Weeks 4–7: Build and sign

- A 10-competency framework, reviewed by 2 working supervisors.
- 10 lessons (phone-recorded, in Hindi), plus 4 simulations and their rubrics.
- The **concierge MVP**: Google Forms, WhatsApp and Sheets, no code. See [03-hyderabad-pilot.md](03-hyderabad-pilot.md). The real app gets built after cohort 1, from whatever was painful to do by hand.
- **One design partner signs a letter of intent (LOI)** covering:
  - 25–40 workers across 2–4 sites
  - protected learning time
  - supervisors who score assessments
  - interviews for the top candidates
  - sharing outcome data

### Weeks 8–13: Pilot

- Week 8: baseline assessment.
- Weeks 9–12: 4-week programme.
- Week 13: final assessments, interviews and outcome recording, then an employer review and an honest write-up, including failures.
- Start talking to employers 2 and 3 using week-10 data.

---

## 7. Route to the first three employer partners

**Who to talk to:** city or regional ops heads and site managers, not HQ HR. Dark-store managers can be reached on foot.

**Target mix** (these are prospect types, not partners):
1. **A mid-size 3PL or warehousing operator.** More reachable than the big platforms, with no large L&D team.
2. **A quick-commerce or e-commerce fulfilment operator**, through a city ops manager.
3. **A staffing or workforce company** that supplies associates to warehouses. Upskilled workers are a better product for them to sell.

**How:**
- **Discovery interviews are the pipeline.** Of the 10 employer interviews, ask the 3 most pained for a pilot.
- **The first cohort is free, but with skin in the game:** they give time, supervisors, interview slots and data, and we agree the price for cohort 2 up front.
- **Warm intros:** LinkedIn (ops managers in the pilot city), LSC-affiliated training partners, alumni networks, startup communities.
- **The offer, in one line:** *"Give us 30 associates for 6 weeks. You get a ranked shortlist of shift-lead-ready people with evidence; they get a portable skill record."*
- **Pricing hypothesis:** a fee per cohort or per successful promotion, compared against what they spend today to hire a supervisor. Ask this in interviews; don't assume it.

---

## Open questions for the founding team

1. ~~Which city can we be in every week?~~ Hyderabad.
2. Do we have any existing contacts at warehouses, dark stores or logistics companies?
3. ~~Who on the team builds, and who does field interviews?~~ Solo founder, no contacts yet (18 Dec 2026). Discovery stretches to 4 weeks, and the pilot runs as a concierge MVP.
4. ~~Which languages after Hindi?~~ Telugu + Hindi/Dakhni. The final lesson language comes from interview data.
5. What is the budget for the first 90 days?

---

## Sources

- NITI Aayog, *India's Booming Gig and Platform Economy* (2022): [policy brief](https://www.niti.gov.in/sites/default/files/2022-06/Policy_Brief_India%27s_Booming_Gig_and_Platform_Economy_27062022.pdf), [PIB release](https://pib.gov.in/PressReleasePage.aspx?PRID=1837277)
- Labour codes in force from 21 Nov 2025: [PIB](https://pib.gov.in/PressReleasePage.aspx?PRID=2192463), [LiveLaw](https://www.livelaw.in/amp/top-stories/centre-brings-four-labour-codes-into-operation-with-effect-from-november-21-310772)
- Budget 2025, gig worker IDs / e-Shram / PM-JAY: [PIB (Finance)](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2098352), [PIB (Labour)](https://pib.gov.in/PressReleasePage.aspx?PRID=2098901)
- Dark-store counts: [Business Today](https://www.businesstoday.in/amp/magazine/deep-dive/story/quick-commerce-firms-go-big-on-dark-stores-517751-2026-02-24), [Outlook Business](https://www.outlookbusiness.com/corporate/flipkart-minutes-overtakes-swiggy-instamart-in-dark-stores-across-top-10-cities)
- DPDP Rules 2025: [PIB backgrounder](https://pib.gov.in/PressReleasePage.aspx?PRID=2190655), [YourStory](https://yourstory.com/2025/11/digital-personal-data-protection-dpdp-rules-2025-rollout-over-18-months)
- LSC Warehouse Supervisor qualification: [NQR entry](https://www.nqr.gov.in/public/qualifications/4119), [SlideShare copy of LSC/Q2307](https://www.slideshare.net/aishwaryanadhan/warehouse-supervisor-251139517)
- PMKVY outcomes debate: [Careers360](https://news.careers360.com/pmkvy-4-0-under-50-pc-trainee-certification-placement-data-parliamentary-panel-skill-india-scheme-delay-kaushal-vikas-yojana-rti), [Business Today](https://www.businesstoday.in/jobs/story/pmkvy-records-just-7-placement-rate-highlighting-indias-skilling-employment-gap-553443-2026-09-05)
- Competitors: [Vahan (NITI Frontier Tech)](https://frontiertech.niti.gov.in/story/how-ai-is-solving-indias-blue-collar-hiring-crisis-one-call-at-a-time/), [Vahan Series B](https://india.entrepreneur.com/?p=321), [apna / BetterPlace (ImpactAlpha)](https://impactalpha.com/three-workforce-tech-ventures-score-funding-to-connect-indias-blue-collar-workers-with-jobs/), [WorkIndia (CB Insights)](https://www.cbinsights.com/investor/workindia)
- Frontline supervisor scarcity (qualitative only): [Taggd](https://taggd.in/blogs/supply-chain-hiring-operational-resilience/), [People Matters](https://www.peoplematters.in/article/performance-management/what-indias-next-logistics-workforce-looks-like-through-a-chros-lens-47943)
