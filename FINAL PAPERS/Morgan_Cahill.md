# Final Paper

**Morgan Cahill**  
IS 340
Fall 2026

## Introduction

My proposed project is an open-source, accessible mobile fitness application that is designed for older adults with disabilities. The concept of this project originally was a research project I was a part of on campus, but for this paper and for the project I used all semester I am using it to outline how I would manage a sustainable open-source project using the principles we covered in IS 340.

The majority of mainstream fitness apps are designed with often young, fit, and likely already active users in mind and they don’t consider other populations that want to get involved in the fitness world. Apps rely on small buttons, dense charts, and unachievable workout targets. This can leave older adults with disabilities feeling excluded or frustrated. So, to address this gap the app we designed could incorporate 3 core components. These components could consist of an accessible interface with high contrast controls/navigation that meet accessibility standards, a wearable fitness tracker that is the main source of the fitness data such as heart rate and step count, and a supportive AI powered coach/chatbot that motivates you towards your fitness goals, without giving intimidating graphics.

There are plenty of moving parts within this project. For example, having to touch hardware APIs, interacting with sensitive user data safely, and following accessibility standards all at once. Also, projects like this right now in a university setting can be vulnerable to stalling out between semesters or accumulating quick shortcuts to meet deadlines as students at all levels can struggle with finding the time to properly work on the project. So, it is crucial to allow yourself and your project to follow a lot of the concepts we learned about in class this semester. In this paper, I will walk through how open-source project management practices like scoping, workflow mapping, managing technical debt, lightweight tooling, and sustainable documentation can keep this project organized, trustworthy, and sustainable for the long term.

## Project Vision, Open Canvas & Project Transparency

The vision statement for this project is to make daily physical activity approachable and encouraging for older adults with disabilities through trustworthy technology. In this context, approachable means an interface designed around accessibility from day one rather than treated as an afterthought. The app needs to be safe in the sense that it protects personal health data and keeps AI suggestions within clear, non-medical boundaries. It is also crucial for the software, documentation, and design patterns to be built publicly so other researchers, caregivers, and developers can inspect and improve them. To map out both the product and the community side of the project, I used Mozilla’s Open Canvas framework to clarify my direction (Mozilla, n.d.):

- **Problem:** The lack of accessibility features in current fitness apps.
- **Solution:** AI chatbot coach support, wearable fitness tracker data integration, and ADA compliance.
- **Unique Value Proposition:** "Your wearables, your data, and your AI health coach, finally together in one accessible app."
- **User Profiles:** Users with diverse accessibility needs and users who would like to track their fitness.
- **User Channels:** Ad placement and outreach to local news and community groups.
- **Contributor Profiles:** Developers and contributors with UI/UX, mobile app, database, accessibility, fitness/health, and security backgrounds.
- **Contributor Channels:** University students and anyone who cares about fitness.
- **Resources Required:** Mobile developers, UI/UX designers, backend engineers, wearable APIs, cloud and development platforms, and budget.
- **Key Metrics:** Number of downloads and satisfied users.

For the sake of project transparency, working open will mean making a project’s code, roadmap, and decisions public by default so anyone can see how it works and contribute. In a health app, however, openness has to be balanced with privacy carefully as we’d be interacting with personal health information. As covered in class, projects involving real users often contain components that should be open and shareable alongside personal data that requires discretion and protection. For licensing, I would release the application’s source code under the MIT License, which is permissive and allows other university labs, nonprofits, or community health programs to reuse and adapt the app without legal backlash. All written materials, including user guides, accessibility checklists, and curated movement prompt templates, would use a Creative Commons Attribution 4.0 license so caregivers, clinicians, and educators can freely share and adapt them as long as they credit the project.

To protect users while staying transparent, the project separates open architecture from private data. Raw wearable data from fitness trackers is messy and inconsistent, so the app cleans and standardizes activity metrics, such as steps and heart rate, locally or in a controlled backend environment before stripping out all personal identifying information prior to anything reaching the AI layer. Also because generative AI exists on a gradient of openness and carries real risks when they hallucinate or sound overly confident (Solaiman, 2023), the project keeps its chatbot prompts and limitations publicly documented. So, users are told clearly what the AI coach can and cannot do, which it offers gentle movement encouragement, but never medical advice.

Finally, transparency applies to project ownership. Starting with a single maintainer is a risk because the app could stall if that person graduates or loses time. From the beginning, the repository would include a public README, contributing guidelines, and a code of conduct, with a clear path for active contributors to become co-maintainers after completing a set of reviewed pull requests.

## Technical Debt

Technical debt is the hidden future cost of rework that builds up when a project chooses a quick, limited shortcut now instead of a cleaner, more sustainable solution (Cunningham, 1992). In a fast-moving student or research project, it is easy to take shortcuts just to get a demo working, especially when trying to connect a mobile interface, a wearable API, and an AI chatbot at the same time. If the debt gets ignored, it adds up over time, which slows down new features and makes bugs significantly harder to locate. One risk that is especially relevant to this project is AI-assisted coding. As discussed in class, heavy reliance on AI-generated code can accelerate short-term output while increasing technical debt by 30% to 41% because AI tools lack system-level context and often introduce fragmented architectures or inconsistent patterns. To keep shortcuts visible and manageable rather than letting them pile up quietly, I mapped out the biggest sources of potential technical debt for this app in a debt log (Table 1).

| Debt / Shortcut Risk | Planned Fix | Risk Level |
| :--- | :--- | :--- |
| Hard-coding one wearable brand’s API and data format directly into the app | Build a modular data adapter layer that cleans and standardizes activity metrics into one shared schema | High |
| Pasting unreviewed AI-generated code into the frontend or chatbot logic | Require pull request code reviews and clear style guidelines before merging any AI-assisted code | High |
| Treating accessibility as a quick visual pass | Enforce WCAG standards early with automated accessibility checks on every pull request plus manual user testing | High |
| Storing AI chatbot prompts and safety rules inside scattered code files | Centralize prompt templates and non-medical guardrails in a single, version-controlled configuration file | Medium |
| Skipping automated tests to hit early prototype deadlines | Add basic unit and integration tests for the data-cleaning pipeline and API sync before Beta Pilot | Medium |

**Table 1.** Technical debt log and mitigation plan for the accessible fitness app.

Hard-coding a single wearable API is one of the clearest traps. While Version 1 intentionally focuses on supporting just one wearable brand to keep scope realistic, wiring that brand’s specific field names directly into the user interface would make adding a second device in Version 2 require a major rewrite. Separating the wearable sync into a clean adapter layer takes slightly more planning up front, but it prevents that rework later.

Accessibility debt is just as critical given who the app is built for. If early prototypes use generic UI components that screen readers cannot parse or that require fine motor precision, those "code smells" quickly become baked into every screen. Fixing accessibility after the app is already built is far more expensive than enforcing it from the start.

Following the recommendations from Jaspan and Green (2023) on managing technical debt, my strategy is to make debt visible rather than hiding it. Any time a contributor has to take a temporary shortcut to meet a milestone, it gets logged immediately as a labeled GitHub issue. Instead of waiting for a giant, disruptive rewrite, the team plans small refactoring tasks alongside regular feature work so the codebase stays clean, readable, and easy for new contributors to work with.

## Issue Management, Scope, and Rescoping

One of the easiest ways for a technical project to stall is trying to build every good idea at once. In class, we talked about defining scope early, avoiding scope creep, and focusing on small, working demos to build momentum rather than chasing perfection from day one. To keep this project realistic, I drew a hard line between what belongs in the first MVP and what should be stalled for later releases. To make the work visible and easy for contributors to pick up, I would organize tasks as self-contained GitHub issues, labeling beginner-friendly tasks separately from larger multi-step features. For example, writing the README onboarding guide or adding alt-text labels to home screen buttons are low-risk good first issues, while building the wearable data adapter or integrating the AI prompt guardrails are larger issues broken down into smaller sub-tasks. Grouping these issues into a roadmap keeps the team focused on clear milestones:

- **Version 0.5:** Complete discovery notes, accessible UI wireframes, the modular data adapter for one wearable brand, and the centralized AI prompt guardrail file.
- **Version 1.0 (Core MVP):** Ship a working prototype with a high-contrast home screen, reliable sync for one wearable brand, and an AI coach limited to safe, pre-checked movement prompts.
- **Version 1.5:** Run Alpha Testing and a Beta Pilot with older adults, incorporating weekly usability fixes and WCAG accessibility improvements.
- **Version 2.0:** Add support for additional smartwatch brands, optional caregiver progress summaries, and community-requested features like guided stretching routines.

Pausing multi-wearable support, social feeds, and custom workout video libraries temporarily for Version 2 does not mean they are bad ideas, it just ensures we actually get a working and trustworthy prototype into users' hands first.

Not every problem in a health-tech project can be solved the same way. The Cynefin framework sorts problems into four main domains based on how predictable their causes and effects are, so the team can match its response to the situation (Snowden & Boone, 2007). My project has examples in each domain:

- **Clear:** A button label is too small, has low color contrast, or is missing a screen-reader tag. The cause and fix are obvious, so it follows standard WCAG guidelines and gets resolved right away.
- **Complicated:** Building the backend data-cleaning pipeline to standardize messy wearable metrics. There are right engineering answers, but they require analysis, planning, and code review before implementation.
- **Complex:** Designing an AI coach that older adults with different disabilities actually find encouraging and easy to talk to. Because user needs and conversational edge cases cannot be predicted completely in advance, the best approach is to test small prototypes with real users, observe what works, and iterate in weekly cycles.
- **Chaotic:** The AI chatbot gives an unsafe or medical-sounding recommendation during a live pilot, or a bug exposes personal user data. In this scenario, there is no time for lengthy analysis, the immediate response is to disable the affected feature or take the endpoint offline to protect users, and only then diagnose the root cause and patch the guardrails.

Even with a clear roadmap, tasks often turn out to be bigger than expected once development starts. Descoping means intentionally trimming a feature so it does not block the rest of the timeline. For example, "Voice-Enabled AI Coaching" might start as a single issue, but quickly expand into speech-to-text accuracy for older voices, noisy room filtering, and custom audio playback controls. Instead of letting that one feature delay the entire Beta Pilot, I would descope it for Version 1.0 by shipping a clean, large-text chat interface with built-in device dictation support first, and moving custom voice features into a later release. That way, users still get a usable, accessible experience on schedule without risking an unfinished feature holding up the whole project.

## Workflow, Tech Stack, and Automation

To easily identify bottlenecks and so everyone on a project is on the same page regarding how their individual tasks connect, it is best to create a workflow map. I mapped out a nine-month workflow that stages the app through distinct phases and milestones so that development can be organized from initial research to launch (Figure 1).

<img width="595" height="285" alt="workflow_diagram" src="https://github.com/user-attachments/assets/3bf02a71-0f17-4328-a13b-d84e8a0798e7" />


**Figure 1.** Nine-month workflow map for the accessible mobile health app.

Months 1 through 4 focus on building a solid foundation. The project starts with Discovery and Accessible Design in Months 1–2 so that older adults' needs shape the interface before heavy coding begins. In Month 2, that work connects directly into setting up the Fitness Tracker API, followed by Chatbot AI Development in Months 3–4. A key project management choice happens in Months 5 and 6, where the workflow splits into two parallel tracks. Prototype Integration runs alongside Cloud Infrastructure, which loops directly with setting up Automatic Archival. As discussed in class, building parallel activities into a timeline prevents one technical snag from stalling the entire team. Both tracks come back together in Month 7 for Alpha Testing to verify that the app works end-to-end. In Month 8, the app enters a Beta Pilot with real users. Rather than treating accessibility as a one-time checkbox right before launch, the Beta Pilot sits in a continuous loop with Quality Testing and Accessibility Checks so every usability issue is fixed and re-verified before moving to Public Release in Month 9 and beyond.

One principle from class that strongly shaped my tooling plan is to avoid creating heavy processes or bureaucracy just for the sake of process (Cotton, 2022). On a small open-source or student-driven project, juggling five different management platforms creates friction and burns out contributors. To keep things simple, I chose a two-tool project management stack:

- **GitHub** serves as the central hub for source code, version control, issue tracking, and logging technical debt. Keeping code and tasks in the same repository makes it easy to trace changes and review pull requests before anything merges to the main branch.
- **Notion** serves as the shared home for weekly check-in notes, design decisions, user testing feedback, and plain-language onboarding checklists, replacing scattered spreadsheets and messy email threads.

To make sure both technical and non-technical contributors know how to participate without breaking the app, every change follows a simple five-step workflow:

1. A contributor opens or claims a GitHub issue.
2. They work on a separate branch or, for documentation and prompt updates, edit through GitHub's web interface.
3. They open a pull request describing what changed and why.
4. Automated checks run on the pull request, followed by a human review from another teammate to verify code quality, privacy, and accessibility.
5. Once approved and merged, the update is logged in Notion's weekly notes so design and development stay aligned.

Because volunteer and student reviewers have limited time, automation should handle the repetitive, quantitative checks that computers are good at. For this project, GitHub Actions would run unit tests on the wearable data-cleaning pipeline, scan pull requests for basic WCAG accessibility violations, and verify that no personal identifying fields are passed to the AI prompt layer. Automatic Archival in the cloud backend would also handle routine backups and version snapshots without manual effort.

At the same time, class discussions on automation highlighted an important limitation that the more we rely on automated systems, the more critical human judgment becomes (Bainbridge, 1983). Automated accessibility scanners can catch missing labels or contrast errors, but they cannot tell you whether a 75-year-old user with arthritis finds a button frustrating to tap or whether an AI chatbot's tone feels patronizing. That is why the workflow pairs automated checks with short, weekly human feedback loops. This puts clickable screens and beta builds in front of real older adults early, we can watch where they hesitate, we can fix those problematic points, and document what changed right away.

## Community Building

Since this app sits at the intersection of software, accessibility, and health, the most valuable contributors are not all programmers. I defined four contributor roles to really clarify these contributors and to lower the barrier of entry for this project: developers (who maintain the mobile app and wearable API adapter), accessibility and UX designers (who audit layouts and navigation), health and kinesiology reviewers (who vet AI movement prompts for safety), and older-adult beta testers (who provide real-world usability feedback).

To help contributors get started without feeling overwhelmed, I can outline some beginner-friendly tasks such as updating the README or checking button contrast. Once a semester, I would also host a short, hands-on accessibility testing session or "docathon" with university students and local senior groups to gather feedback, update user guides, and help new contributors make their first pull request. To keep the community healthy and respectful when discussing disability and aging, the repository would adopt a public Code of Conduct alongside a contributors page that recognizes both code and non-code work. Finally, to track community health over the first year without gaming vanity metrics, I set four practical KPIs:

- 8–10 active contributors across both technical and non-technical roles
- A median pull request review time of under 7 days so volunteers stay engaged
- At least 15 older-adult participants in the Month 8 Beta Pilot
- 100% of high-priority accessibility issues resolved before Public Release

## Sustainability

Many open-source and university-born projects fail not because of one major technical bug, but because maintenance quietly stops when key contributors graduate or burn out. To prevent single points of failure, the project focuses on turning unwritten, tacit knowledge into explicit documentation: maintaining a plain-language README, sharing repository permissions across co-maintainers, and keeping living weekly notes in Notion so new contributors can ramp up quickly.

On the financial side, keeping the project lightweight minimizes ongoing overhead. If hosting or wearable hardware costs grow after launch, the project could pursue small academic or accessibility grants rather than relying on ads or paywalls that would degrade the user experience.

To give the project a clear, measurable target, I set a SMART goal (Doran, 1981): complete a Month 8 Beta Pilot with at least 15 older-adult participants and resolve 100% of high-priority WCAG accessibility issues before the Month 9 Public Release. Finally, to plan honestly for project decay, if active maintenance ever stops, the repository will be archived with a clear notice in the README and the AI chatbot endpoint will be disabled, ensuring the app never quietly serves outdated guidance to older adults.

## Conclusion

Overall, the principles I learned in IS 340 absolutely changed how I view building an accessible fitness app and a project as a whole. Instead of treating it as a one time prototype built for a single deadline, open-source project management turns it into a structured and honestly sustainable system. When I defined a Version 1 scope, mapped parallel workflow tracks to keep momentum high, logged technical debt, stuck to lightweight PM tools, I effectively feel confident that a project like this can actually outlast past a single semester. Together, these practices provide a realistic blueprint for building health technology that older adults with disabilities can genuinely trust.

## References

Bainbridge, L. (1983). Ironies of automation. *Automatica*, 19(6), 775–779.

Cotton, B. (2022). *Program management for open source projects: How to guide your community-driven, open source project*. The Pragmatic Programmers.

Cunningham, W. (1992). The WyCash portfolio management system. In *Addendum to the Proceedings of OOPSLA '92* (pp. 29–30). ACM.

Doran, G. T. (1981). There's a S.M.A.R.T. way to write management's goals and objectives. *Management Review*, 70(11), 35–36.

Jaspan, C., & Green, C. (2023). Defining, measuring, and managing technical debt. *IEEE Software*, 40(3), 15–19.

Mozilla. (n.d.). *Open leadership training series*.

Snowden, D. J., & Boone, M. E. (2007). A leader's framework for decision making. *Harvard Business Review*, 85(11), 68–76.

Solaiman, I. (2023). The gradient of generative AI release: Methods and considerations. *arXiv preprint arXiv:2302.04844*.
