# UW Medicine: Pivoting from a Digital App to a Healthcare Service

> **The Mission:** Our sponsor, Dr. Maya Chandru (UW Medicine Urology), asked us to build a mobile app for her at-home urine collection study. Research led us to pivot to a **comprehensive service design solution**, carrying our digital design experience into the physical world.
>
> **The Pivot:** **77% of participants didn't want to narrate from the bathroom**, so an app alone couldn't do the job. We redesigned the **whole participant journey**, from the box arriving to the sample going back to the lab. Participants said it **reduced their anxiety and increased their confidence.**

| Proposed | Delivered |
|---|---|
| **A digital app** where participants narrate into their phone while collecting | **An end-to-end healthcare service:** physical kit · paper instructions · app survey · sample return |

---

## Overview

* **The Problem:** UTIs affect **400M people a year**, and in outpatient settings **up to 60% of urine samples come back contaminated** by skin or other sources, which leads to misdiagnosis and contributes to antibiotic resistance. "Better" collection devices exist but haven't reduced contamination. Nobody can watch people use them, so nobody knows why.
* **The Solution:** A participant-centered study system: a modular REDCap/MyCap survey package for each device, plus a physical study kit with a tri-fold overview guide, day-based packaging and color coding.
* **Context:** Two-quarter HCDE Capstone (Winter–Spring 2026), University of Washington. Sponsored by UW Medicine Urology.
* **My Role:** UX Researcher & Product Manager on a team of 4.
  * **Wrote the survey** and **analyzed the results in R**
  * **Chose the research protocols** for each phase of the study
  * **Moved the team to REDCap/MyCap**, the HIPAA-compliant platform the sponsor's lab could keep using after the capstone
  * **Led the switch from a digital app to a service design solution** at the end of the project
  * Built and presented the team's slide decks
* **Methods:** Literature review · Competitive benchmarking · Survey (n=13) · Contextual inquiry · Iterative prototyping

![The Self-Guided Study Kit: overview guide, day-based kits, MyCap survey, collection cards and vial labels](images/icup-hero.png)

> **How might we** capture what participants *actually feel* collecting urine samples at home, *without* a researcher present?

---

## Understand

Dr. Chandru's original brief was a mobile app where participants **narrate their experience in real time** while collecting a sample. Urine collection is too private to observe directly, so live narration looked like the next best thing. As a team of digital designers, an app was our comfort zone too.

We reframed the question before designing anything: ***Would people actually talk into their phone while peeing into a cup?***

![Who we are: sponsor, participants, our role and how might we](images/icup-slide-who-we-are.png)

### Literature Review

We reviewed five studies of midstream urine collection devices, from a large randomized trial to a manufacturer case study. **The evidence was mixed, and the strongest study found no benefit.**

| Study | Design | What we learned |
|---|---|---|
| Hayward et al., *BJGP* 2022 | Single-blind RCT, n=1,264 women | Contamination was nearly identical across Peezy (26.5%), Whiz (28.2%) and standard instructions (29%). **Neither device reduced contamination**, and Peezy failed in 25% of uses. |
| Glogowska et al., *BJGP* 2023 | Qualitative interviews, n=29 women aged 20–88 | Women liked the devices, but **needed clear instructions** and most didn't know contamination was a problem. Devices were harder to use with limited mobility, higher weight or low vision. |
| Collier et al., *JCP* 2013 | Non-randomized comparison, 420 renal transplant patients vs. 424 controls | Peezy samples showed **more** contamination markers than the standard method, not fewer. |
| Pilot cohort (NIH manuscript) | Three-arm pilot, n=62 | Peezy samples had lower bacterial counts, but the study **excluded women with recurrent UTIs**, the population our sponsor studies. |
| NIHR / Forte Medical case study | Manufacturer usability study, n=17 | Reported about a 15% drop in contamination, but from a small, manufacturer-led study. |

**What this meant for us:**
* **Device design alone hasn't solved contamination.** Better hardware wasn't enough.
* **Instructions and usability kept coming up** as the weak points, especially for people with limited mobility or low vision.
* **Little research captured how people actually use these devices at home.** That participant experience is the gap our sponsor's study fills.

* **Benchmarking:** We audited instructions for use (IFUs) from at-home COVID, STI, Cologuard and UTI test kits, plus FDA and HE75 human factors guidance.
* **Constraints:** IRB and HIPAA requirements, the sponsor's fixed 3-round study protocol, and a 4-hour sample viability window.
* **Jobs to be done:** We framed needs for two groups: **patients**, who want to give a sample with dignity and without mess, and the **care team**, who need a clean midstream sample on the first try.

![Jobs-to-be-done for patients and the care team](images/icup-slide-jtbd.png)

### Design Principles

We wrote four principles to keep every decision anchored to the participant: **Inclusive, Clear, Empathetic and Private.**

![The four design principles](images/icup-slide-design-principles.png)

`[Link: Literature Review]` · `[Link: Project Declaration & Research Strategy Brief]` · `[Link: Research Plan]`

---

## Research

### Methodology & Rigor

* **Survey (n=13):** Tested how comfortable people were with different ways of giving instructions and feedback. Most respondents (12 of 13) were women aged 25–44, and 11 had done an at-home medical test before.
* **Contextual inquiry (n=5):** Women with past UTIs walked through our prototypes **in their own bathrooms**, thinking aloud about space, lighting and where they would put things.
* **Artifacts tested:** Study overview guide, in-app survey questions and the physical box prototype.

* **Process:** Discover → Define → Develop → Deliver, across two quarters. Storyboards mapped 10 participant journey moments, from the box arriving to the sample being returned.

![Our process: Discover, Define and Develop, with storyboard sketches and early kit prototypes](images/icup-process.png)

`[Link: Survey Results Spreadsheet]` · `[Link: R-Analysis]` · `[Link: Contextual Inquiry Protocol + Script]` · `[Link: Concept Test Plan]`

### Key Findings

**1. Live narration was a non-starter.**
**77% (10/13) were uncomfortable** with live voice recording. **92% (12/13) were comfortable** answering a survey after collecting and washing their hands.

| Feedback method | Comfortable | Uncomfortable |
|---|---|---|
| Live voice recording (in the bathroom) | 15% | **77%** |
| Post-collection voice memo | 15% | 54% |
| Post-collection survey | **92%** | 8% |

`[Chart: Comfort by feedback method, as a diverging bar chart]`

**2. Phones and samples don't mix.**
**69% said they didn't have enough hands** to manage the kit and a phone at once. **54% worried about dropping or splashing their phone.** And **85% preferred to read the instructions first and confirm their steps afterward**, not follow along live.

**3. People sort before they read.**
Participants **unpacked and sorted the whole kit before they read the instructions.** Instructions have to work at a glance, in a hurry.

**4. The bathroom is a hostile work environment.**
Small counters, wet surfaces and no space to lay things out. Paper instructions risked getting ruined.

> "I would have to place the cup and supplies on the floor next to the toilet because I have no counter space."
> — **Participant 1**, *leading to the waterproof-instructions and "what to bring into the bathroom" recommendations.*

**5. Structure reduced anxiety.**
Color coding, day-based packaging and checklists **made a multi-day, three-device study feel manageable.**

> "Photo upload: Ew. It's kind of gross. But I would do it."
> — **Participant 2**, *confirming that post-collection tasks were tolerable, unlike live ones.*

---

## Outcome & Impact

### What We Explored First: The App

We started where the brief pointed. We mapped the happy path for each collection cycle and designed MyCap screens that showed which round and device came next.

![Happy-path workflow for one collection cycle](images/icup-happy-path.png)

| App home | Post-collection question |
|---|---|
| ![App home screen showing round progress](images/icup-app-home.png) | ![Post-collection survey question in the app](images/icup-app-survey-question.png) |

The workflow mapping showed something important. **The step where the app tells users to "set the phone aside" during collection was doing the most work.** That matched the survey: the phone helps before and after collection, not during it.

### The Pivot: From a Digital App to a Healthcare Service

The research showed the hardest problems weren't on a screen. They were in **unpacking a box, reading instructions in a cramped bathroom, keeping track of three devices over three weeks, and mailing samples back**. An app couldn't fix any of that on its own.

**I made the case for a service design solution, and Dr. Chandru approved it.** We kept the app for what it does well, the post-collection survey, and designed every other touchpoint around it.

| | Original Brief | What We Delivered |
|---|---|---|
| **Feedback capture** | Live voice narration during collection | Post-collection REDCap/MyCap surveys |
| **Scope** | Mobile app only | Survey package + physical kit + instructions |
| **Scalability** | One study | Modular question sets that can be reused for future device prototypes |
| **Privacy** | Bathroom audio stored in a database | HIPAA-compliant REDCap, discreet packaging, participant IDs instead of names |

### Final Deliverables

* **Usability survey question package:** Pre-screening and post-collection question sets for each device (standard cup, funnel, Peezy), plus photo-upload instructions. Written in plain language that doesn't judge the participant.
* **Study kit prototype:** Packaging grouped by day and color-coded by device (A, B, C), built around the out-of-box experience. It includes a box-lid "What's Inside" panel, kit labels, info cards with QR codes, device stickers and vial labels.
* **Tri-fold study overview guide:** Checklist format with day-based headers, an FAQ, a support line and a QR code to start in MyCap.

![Box interior: "What's Inside?" lid panel above the Day 1, Day 2 and Day 3 kits](images/icup-box-interior.png)

**Box lid.** Participants unpacked before they read anything, so the lid became the first instruction they'd see. It shows **what each day's kit contains, when to do it and how long it takes**, plus a reminder that Day 3 needs a date.

![Box lid interior: What's Inside? panel with Day 1, Day 2 and Day 3 kit contents](images/icup-box-lid.png)

![The complete print system: lid panel, tri-fold guide, A/B/C collection cards, device stickers and vial labels](images/icup-print-system.png)

**Kit info cards.** Each kit has a card with a QR code on the front and four numbered steps on the back. **Step 2 on every card is "Set phone down,"** which comes straight from the survey finding that phones and samples don't mix.

| Card | Front | Back |
|---|---|---|
| Day 1 | ![Day 1 front](images/icup-card-day1-front.png) | ![Day 1 back](images/icup-card-day1-back.png) |
| Day 2 | ![Day 2 front](images/icup-card-day2-front.png) | ![Day 2 back](images/icup-card-day2-back.png) |
| Collection A | ![Collection A front](images/icup-card-a-front.png) | ![Collection A back](images/icup-card-a-back.png) |
| Collection B | ![Collection B front](images/icup-card-b-front.png) | ![Collection B back](images/icup-card-b-back.png) |
| Collection C | ![Collection C front](images/icup-card-c-front.png) | ![Collection C back](images/icup-card-c-back.png) |

**Kit labels.** Each kit is labeled by day, and the Day 3 kits are color-coded A, B and C. The Day 3 box doubles as the return package.

| Day 1 | Day 2 | Day 3 |
|---|---|---|
| ![Day 1 label](images/icup-label-day1.png) | ![Day 2 label](images/icup-label-day2.png) | ![Day 3 label](images/icup-label-day3.png) |
| ![Collection A label](images/icup-label-a.png) | ![Collection B label](images/icup-label-b.png) | ![Collection C label](images/icup-label-c.png) |

![Final poster: A research kit for an awkward experience](images/icup-poster.png)

`[Link: In-App Survey Questions V3.0]` · `[Image: Photos of the physical prototype, from /Photos]`

### Bridging Digital Design into the Physical World

We didn't leave our digital skills behind. **We translated familiar interface patterns into paper, packaging and labels**, so the physical kit works the way a well-designed app does.

| Digital pattern | Physical version in the kit |
|---|---|
| **Onboarding screen** | The "What's Inside?" box lid, the first thing participants see |
| **Progress indicator** | Separate Day 1, Day 2 and Day 3 kits, opened one at a time |
| **Color as navigation** | Purple, blue and orange for Collections A, B and C, on every card, sticker, vial and bag |
| **Deep links** | A QR code on each kit card that opens the right survey in MyCap |
| **Task checklists** | Numbered steps and checkboxes, so participants can confirm what they've done |
| **Help button** | A "Need Help?" study-team line on the lid and the brochure |

### Iterations from Testing

The overview guide went through three rounds: a dense single sheet, two competing concepts tested in class, and a final tri-fold.

![Early prototype with Concept 1 and Concept 2 and the feedback we received](images/icup-slide-feedback-iterations.png)

| Version 1: single sheet | Final: tri-fold, inside |
|---|---|
| ![First version of the overview sheet](images/icup-overview-v1.png) | ![Final tri-fold overview guide, inside panels](images/icup-overview-final-inside.png) |

![Final tri-fold overview guide, printed](images/icup-trifold-mockup.png)

![Final tri-fold, outside: About this study, contact panel and Welcome cover with MyCap QR code](images/icup-overview-final-outside.png)

| Before (V1) | After (Final) |
|---|---|
| Dense text blocks with clinical language | Checklists with plain language and more visuals |
| Unclear when to do Days 1 & 2 | Clearly defined headers and timing for each day |
| Generic phone number, so participants assumed nobody would answer | Clearly labeled live study-team support |
| One QR code with an unclear destination | Main QR code to the app, plus links to each day's survey |
| "Complete on 1 day" was confusing | Reworded throughout; Days 1 & 2 separated from Day 3 |
| Participants thought all 3 days needed shipping | "Only Day 3 samples go to the lab" called out in bold |
| Vials looked like a 4th device | Simple 4-step vial graphic under "After Collecting Each Sample" |
| No way to confirm steps | Checkboxes for every step in Collections A, B and C |

---

## Takeaways

* **Question the brief before answering it.** The brief handed us a solution, an app, rather than a problem. I reframed it around the decision Dr. Chandru actually needed to make: **why do participants contaminate samples, and how can she capture that without being in the room?** That reframe is what opened the door to a service solution.
* **Use research to de-risk decisions, not to confirm them.** Before anyone designed a screen, I ran a quick survey to test the riskiest assumption: that people would talk to their phone mid-collection. **Thirteen responses, analyzed in R, invalidated it in under two weeks**, before the team had sunk a quarter into building it.
* **Navigate ambiguity by reducing it.** The sponsor's timeline, IRB status and study design kept shifting. Instead of waiting for certainty, we **scoped to what the study needed no matter what changed**: a reusable survey package and a kit that would work for any device.
* **Influence without authority.** Changing a sponsor's core concept is a stakeholder problem as much as a research one. I **brought evidence and an alternative, not just a no**, and framed the pivot around her goal of reliable data. She approved it the same meeting.
* **Build research infrastructure that outlasts the project.** I steered the team to REDCap/MyCap, the HIPAA-compliant platform the lab already used. **The question sets are modular**, so the lab can reuse them to evaluate its own prototypes after we're gone.

**What I'd Measure Next:** The real test is the study itself. I'd pair each participant's survey ratings with their **lab contamination results by device**, to see whether perceived ease predicts a clean sample. I'd also track **kit completion and on-time return rates** as the service's own success metrics.

`[Link: Stakeholder Report / Progress Book]`
