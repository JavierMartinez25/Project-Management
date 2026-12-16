# Blankt: Managing an Open-Source Peer Mentorship App for College Student Mental Health

Chiara Krishna-Reddy | Junior, Fall 2026 | https://github.com/chiarakrishnareddy

## Introduction

College is stressful. Between exams, money, relationships, and figuring out what to do after graduation, a lot of students are carrying more than they let on. Various surveys show that nowadays many college students are struggling with mental health problems and mental stress, with the number only going up every year (Lipson et al., 2022). What surprised me is how few of these students actually get help. Eisenberg et al. (2007) found that many students with symptoms never used any services, and stigma is one of the biggest factors that keeps people from reaching out for support (Corrigan, 2004). While most campuses offer designated counseling centers, these services are frequently overburdened, and growing waitlists limit timely access to care. Additionally, many students are reluctant to confide in someone significantly older than themselves, fearing that their circumstances may be misunderstood or miscommunicated. On top of that, not everybody has a close friend or family member they can vent to on their own.

The project I would manage is Blankt (blanket), an app where a student can book a one-on-one anonymous text or voice session with a certified volunteer mentor who is also a student. The sessions are free and casual, with the goal being to make talking to someone feel normal. I do want to clarify that Blankt is solely peer support. It isn't therapy, and the mentors aren't licensed clinicians and should not be a complete replacement for licensed therapists. In this paper I will explain how I'd run Blankt as an open-source project using working open principles by setting the scope, building a community, organizing the work, measuring how we're doing, payment support for the application, and shutting it down responsibly if it ever comes to that.

## Why Peer Support

Peer support has been used in mental health services for a long time. After reviewing research supported by Repper and Carter (2011), I found that support from peers can give people hope and a feeling of being understood, but the evidence about clinical results is mixed. Based on this finding, I want to keep Blankt's goals modest. It's meant to make that first conversation easier and to point students toward professional help when a peer can't give them what they need.

## Why Open Source

I have two reasons to make my application open source. The first is trust. The users will be telling the app personal information, and the notion "we protect your anonymity" is a lot easier to believe when anyone can read the code and check that everything is truly anonymous/unaccessible. Through various parts of history we can see that with enough minds thinking on a project, problems can get found fast and therefore fixed fast. I believe that this transparency matters when dealing with applications that have a need for extreme privacy and security. The second reason is that nobody has all the skills this needs. We'd need students who know what campus life is like, clinicians who understand risk, security people, designers, and developers. Working in the open gives all of them one place to collaborate together. Many open projects work like public workspaces where the maintainer mostly coordinates all the groups, and that's the role I'd be playing.

The code, documentation, and mentor training would be public, but conversations and user data would never be visible to contributors or to me.

## Defining Scope and Getting Started

### Scope and Safety Boundaries

I wanted to make Blankt's scope small on purpose so that we can ensure the most efficient launch and preprocesses. It schedules and hosts anonymous one-on-one conversations between trained student mentors and student users, keeps a private list of mentors a student has talked to, and has a page of reviewed mental health resources. It isn't a therapy platform, a diagnosis tool, a crisis hotline, or a social network. I would put this in a public scope document with a list of non-goals. Stating what a project is and isn't helps new onboarders decide whether they wish to get involved and invest.

Because there lies the risk of users being in a worse place than what can be handled on Blankt, the scope document would also have safety rules that can't be changed by a normal pull request. Mentors will get trained, and the app never presents them as clinicians. Every chat screen says it's peer support. If a student says they're in immediate danger, the mentor follows a written escalation protocol that points them to emergency services or the 988 Suicide & Crisis Lifeline and brings in a licenced, supervising clinician. Anonymity is the default scope, but there's a narrow exception for situations like this imminent risk. The terms will also say this in plain language before anyone's first session. Any change to these rules would need sign-off from a clinical advisory group, not just the code maintainer/manager.

## Goal Setting

Our overarching goal for the creation of this application is to make a positive difference in the lives of college students. And so, we must ensure that our written goals are specific enough that we can tell whether or not we have hit them. I'd use SMART goals, which means specific, measurable, achievable, relevant, and time-bound (University of California Office of the President, n.d.). A prompt goal such as "Help more students" doesn't work as it does not show a specific number or stat. Something like "in the first academic year, run a pilot at one campus with at least 40 trained mentors and match 90 percent of session requests with a mentor within 48 hours" does. I'd set three to five goals like that, publish them in the repo, and look at them every quarter.

## Core Features

Blankt's tech choices stem from its four main systems.

**Scheduling.** Mentors post their availability to the calendar, students book open slots, and both get reminders about session details and can cancel easily.

**Communication.** Anonymous one-on-one text chat and voice calls inside the app, without anyone sharing a phone number, email address, or name.

**Contacts.** A private list where a student can keep track of the mentors they have previously talked to. They can ask to book another session with those specific mentors if wanted.

**Quick links.** A page of articles and resources about mental health and how to improve it, including campus and crisis services.

## Technical Foundation

For my application’s stack, I will go with mainstream tools that lots of people already know: TypeScript in all corners, React and Next.js on the front end, Node.js on the back end, and PostgreSQL for the database. Auth0 would handle logins, and everything would be hosted on Vercel with a managed Postgres database. Students are on their phones all the time, so I'd start with a web app instead of building separate iOS and Android apps.

**Scheduling.** Mentor availability and bookings would be stored in PostgreSQL, which makes sure two students can't book the same slot. Reminders would be sent as in-app notifications and emails, with optional texts. Mentors could also sync their availability with Google and Microsoft calendars.

**Communication.** Serverless hosting doesn't work well for chats and calls that stay open for a long time, so I'd use a real-time service instead of running my own servers. Twilio Conversations would handle text chat, and Twilio's Voice would handle calls in the browser. Every conversation would happen inside Blankt, so nobody's phone number or email is shared. People would only appear as assigned labels like "Mentor 14" and "Student 52," so no names are shown. Messages would be kept only for as long as our retention schedule says, and calls would not be recorded.

**Contacts.** After a session, the mentor's label (for example, "Mentor 7") is added to a "My mentors" list in the student's account. The student can add a private nickname, ask for another session, or remove the mentor at any time, which deletes the link. Labels never change and are never reused, so a student can always recognize the same mentor. Mentors only see a label like "Student 52," never who the student is. A rebooking is only a request, and the mentor can say no. This protects the mentor's boundaries as well as the student's privacy.

**Quick links.** Articles and resources would be stored as Markdown files in the project repository, each with a title, source, topic, reviewer, and review date. The app would show them on a searchable page sorted by topic, like stress, sleep, anxiety, and loneliness. Because they're plain files, students, writers, and clinicians can add to them without touching the app's code. A clinical adviser would review every addition, and an automatic check would flag broken links.

Privacy drives a lot of the design. Accounts use automatically assigned labels ("Mentor 1," "Mentor 2," "Student 1," and so on) instead of names, and the only thing we ask for is a campus email address to confirm someone is a student. That email is stored separately from the label. Messages are encrypted and deleted on a short schedule we publish. We'd collect as little as we can, because data you never store can't leak. A popular stack also helps the community. Lots of developers already know it, and using one language on both sides means less switching around, with TypeScript catching mistakes where the front end and back end connect.

## Technical Debt

Technical debt is an idea from Cunningham (1992). Taking a quick solution now costs you more later. Fowler (2009) split it into deliberate debt, where you know you're taking a shortcut, and inadvertent debt, where you didn't realize your design was bad. I want to avoid the second kind as much as I can.

**Debt I'm avoiding.** By using proven tech and letting vendors handle logins and messaging, I avoid writing security-sensitive code myself, which I'm not the best person to do as that is not my area of expertise. Postgres transactions help keep bookings consistent. Since mistakes here affect people at hard moments, I'd write tests first for the parts that matter most. The things like the anonymity layer, booking and canceling, and the crisis escalation path are at the top of that list.

**Debt I'm accepting.** There's still a lot of debt. Depending on vendors means lock-in and monthly costs, and moving away from Twilio, which would carry both chat and calls, or from Auth0 would be hard later. I'd keep vendor code behind a thin layer so a provider could be swapped out in one place. Starting with a single app and a web interface means we might have to pay later to split things up or build native apps, especially if students want push notifications. Time zones, weekly recurring sessions, and different campus calendars are also easy to oversimplify, so I'd probably cut corners there and fix them later.

## Building the Community

### Who Takes Part

Blankt has a few overlapping communities, and each one needs a different way in. Students using the app are the whole reason for the project, but they're anonymous by design, so I'd reach them with an in-app feedback form and an optional anonymous survey after each session instead of a forum. Mentors are volunteers who finish training and certification, and they need their own space to ask questions, debrief, and support each other. Then there's the contributor community of developers, designers, security reviewers, clinicians, and campus staff who build and oversee the software. I'd write these paths into a contributor guide so nobody has to guess where they fit.

### Mentor Certification

Mentors are volunteers, so the project has to look after them as well as the students. Certification would be a published training curriculum covering active listening, boundaries, privacy, spotting risk, and the escalation protocol, followed by a practice session and a short assessment. The curriculum itself would be open. Anyone could suggest improvements through a pull request, but clinical advisers would review changes before mentors see them. Mentors would also get supervised debriefs and could pause or step back without explaining why, since listening to other people's stress takes a lot out of you.

### No-Code and Low-Code Contribution

A lot of what Blankt needs doesn't involve writing app code: training scenarios, wording for escalation prompts, lists of campus and national resources, translations, accessibility reviews, and fixes to the docs. I'd keep these as plain files (Markdown, YAML, or JSON) in their own folders with clear examples, and let people edit them right in the GitHub web interface. A psychology or social work student could improve a training scenario without installing anything. That lowers the barrier, and it gets people into the habit of contributing before they ever touch code.

### Onboarding and Documentation

Documentation is the front door of a project. A newcomer's first impression will most probably come from the README and the contributor instructions. I'd keep four layers: a README that says what Blankt is and how to run it, a contributor guide, a code of conduct, and plain-language guides for students and mentors. For the code of conduct I'd use the Contributor Covenant (Ehmke, 2014) instead of writing my own. There'd also be a security policy with a private way to report vulnerabilities. I'd always keep some "good first issue" tasks open and answer new contributors quickly, because a first pull request that sits for two weeks is a good way to lose a volunteer.

### Managing Discussion

Each kind of conversation needs a clear home. The issue tracker is for specific tasks, a discussion forum is for open questions and ideas, and a chat channel is for quick help. Bigger design questions would go through a short written proposal, like a request for comments, that anyone can read and respond to before work starts. Writing decisions down in public means people who join later can see why things were done. Nothing from a real student's conversation would ever show up in these spaces. Contributors would use made-up examples.

Feedback matters a lot here, like in Agile development, where short cycles and frequent feedback replace long plans made up front. I'd ship small changes often, ask students and mentors to try them, and use what they say to decide what comes next.

## Working Open: The Day-to-Day Process

### Roadmaps and Issue Size

I'd keep a public roadmap with three parts: what we're building now, what's next, and ideas. Ideas stay as ideas until someone commits to them, so the roadmap stays honest. Issue size matters just as much. An issue like "add mentor scheduling" is way too big for anyone to pick up, so I'd split it into linked issues like "store mentor availability," "show open slots to students," "handle cancellations," and "send reminders." Each one should take a few days at most and say clearly what "done" means. If an issue turns out bigger than expected, I'd rescope or split it in public. If a feature turns out less useful than we thought, I'd descope it openly instead of leaving it half-built.

### Triage

Without triage the issue tracker turns into a graveyard. Once a week, I and any volunteer triagers would go through new issues and label them by type, priority, difficulty, and status. Duplicates get closed with a link, unclear reports get a request for more detail, and anything outside the scope document gets closed politely with an explanation. One rule overrides the rest: anything labeled safety or privacy gets looked at within a day, because a flaw there can hurt a real person. The goal is that every report gets acknowledged and the tracker shows the real work.

### Matching the Method to the Problem

Not every problem should be handled the same way. The Cynefin framework (Snowden & Boone, 2007) sorts situations into clear, complicated, complex, and chaotic, and each one needs a different response. A lot of Blankt's tasks are clear or complicated. A time zone bug has a right answer, so you follow best practice or get an expert to look. Other questions are complex. For example, how do you encourage a hesitant student to book a first session without pressuring them? Nobody knows ahead of time, so you run small experiments, listen to feedback, and adjust. A security breach or a student in immediate danger is chaotic, and the priority is to act and stabilize things first and analyze later. That's why the escalation path is a short script and not something a mentor has to figure out on the spot. I'd label issues by domain so contributors know whether to follow a procedure, analyze, or experiment.

The same idea applies to how people like to plan. Some contributors are "neats" who want clean design and complete specs, and others are "scruffies" who would rather try something and see if it works. A project needs both. I'd ask for careful design on anything involving privacy or safety, and welcome quick improvisation on interface tests and wording, where mistakes are easy to undo.

### Workflow Maps

I'd write down the path a change takes as a simple workflow map. An idea becomes an issue, the issue gets triaged and discussed, a contributor claims it, they open a pull request, automated checks run, a reviewer gives feedback, and it gets merged and released. Safety-related changes get one more step, a review from someone on the clinical advisory group. Publishing the map takes the guesswork out for new people and shows where work gets stuck. If most pull requests wait at review, then I need more reviewers, not more contributors.

### Sprints, Hackathons, and Docathons

Volunteer energy comes in bursts, so I'd plan events along with the steady work. A quarterly online sprint could focus on one theme, like accessibility. A campus hackathon could bring computer science and psychology students together to build features or training scenarios. A docathon, which is an event only for documentation, would fix the part of a project that usually gets ignored. Events also help with recruiting, since people who show up for a weekend sprint often stick around. Following the "demo or die" idea, every event would end with short public demos of what got built.

### Automation

Automation is how a small team keeps up with a lot of work. Continuous integration would run the tests and a type check on every pull request, so contributors get quick, impersonal feedback and reviewers can focus on design. Tools would also check formatting, flag outdated dependencies, and scan for known vulnerabilities that got committed by accident. Releases would be built and deployed by a pipeline instead of by hand. In practice, this kind of automation, plus small and frequent releases, helps a team deliver faster and keep the system more stable.

## Roadmap

Blankt's public roadmap has three parts: what we're building now, what's next, and ideas. Ideas stay as ideas until someone commits to them. The roadmap would be reviewed every quarter, together with the SMART goals.

### Now: Foundation and Pilot Build

The goal of this stage is to be ready to run a pilot at one campus.

- Publish the scope document, including non-goals and safety rules
- Publish the README, contributor guide, code of conduct (Contributor Covenant), and security policy
- Set up the stack (Next.js, Node.js, PostgreSQL, Auth0, Vercel) with automated tests and dependency alerts
- Scheduling: store mentor availability, show open slots to students, handle cancellations, and send reminders
- Communication: anonymous text chat and browser voice calls using assigned labels
- Write the mentor training curriculum and certification, reviewed by clinical advisers
- Write and test the crisis escalation protocol (emergency services, 988, supervising clinician)
- Form the clinical advisory group and name the first co-maintainers

### Next: Pilot Launch

The goal of this stage is to meet the first-year goals: a pilot at one campus with at least 40 trained mentors, and 90 percent of session requests matched within 48 hours.

- Launch the pilot at one campus
- Contacts: a "My mentors" list with private nicknames and rebooking requests
- Quick links: a searchable page of reviewed resources with an automatic broken-link check
- In-app feedback form and an optional anonymous survey after each session
- Track the project's health measures: response times, contributor retention, mentor retention, and matching time
- Google and Microsoft calendar sync for mentors
- First campus partnership and a public funding ledger
- First quarterly sprint, plus a campus hackathon or docathon

### Later: Ideas

- Deployment guide so other campuses and counseling centers can start their own chapters
- Better handling of time zones, weekly recurring sessions, and different campus calendars
- Native iOS and Android apps with push notifications
- Translations and accessibility reviews
- A nonprofit or fiscal host as the project grows

### Not Planned

These ideas raise too many concerns about privacy, safety, or trust for an app built on human connection and anonymity: AI chatbots that replace mentors, automatic mood analysis of conversations, token rewards for volunteers, and a DAO for decision-making.

## Patterns for Project Management

A lot of these practices are patterns, meaning named, reusable solutions to problems that keep coming up. The idea started in architecture and software picked it up. I'd write down Blankt's own patterns, like "first-timer-friendly issue," "weekly triage," "public decision record," and "safety review," so new maintainers can learn them and reuse them.

## Measuring Commitment and Performance

What you measure shapes what people pay attention to, so I'd pick a small set of indicators and be careful about what they mean. Commit counts and stars are easy to get but don't say much about how healthy a project is. I'd track things tied to our goals instead:

- **Responsiveness:** median time to first response on a new issue or pull request, and time to review for anything labeled safety or privacy.
- **Contributor retention:** the share of first-time contributors who come back for a second contribution within three months.
- **Contributor diversity:** how many people and organizations account for merged changes.
- **Service reliability:** the share of session requests matched with a mentor within 48 hours, and the share of reminders delivered on time.
- **Mentor health:** mentor retention across a semester, plus short anonymous check-ins about workload, since a burned-out mentor is a risk for the whole service.
- **Student experience:** the percentage of students who rate a session helpful in an optional one-question survey, and how many say they'd use the app again.

## Project Health

### Project Decay

Open source projects don't usually die all at once. They decay slowly: response times get longer, dependencies go out of date, the build breaks, and contributors drift off until the last maintainer quits. Eghbal (2016) writes about how much software infrastructure depends on small, under-resourced groups of maintainers, and how maintenance is the work nobody funds. Blankt has an extra problem because it runs on students, and students graduate. I'd expect many mentors and student contributors to turn over every year, so recruiting and training can't be a one-time thing.

### Maintenance Strategy

I'd treat maintenance as planned work. About one development cycle in four would go to refactoring, dependency updates, and paying down the debt in the tracker. I'd share responsibility early by naming co-maintainers with merge rights, and I'd write a governance document explaining how someone becomes a maintainer and how decisions get made. For mentors, each campus chapter would train its replacements before the graduating group leaves. Automatic alerts for outdated or vulnerable dependencies would catch problems early. I'd also keep a record of where the critical stuff lives (repositories, accounts, vendor dashboards) somewhere shared and access-controlled, so the project survives if I'm unavailable for a few weeks.

### Innovation and the Hype Cycle

Projects also have to decide when to try new things. The Gartner Hype Cycle (Stephan, 2025) describes how new technologies go through what can be described as a peak of inflated expectations and a trough of disillusionment before they become useful. For Blankt, the tempting ideas are AI chatbots that talk to students instead of mentors, automatic mood analysis of conversations, and token rewards for volunteers. All three raise serious worries about privacy, safety, or trust, and none really fits an app whose whole point is human connection and anonymity. My rule would be to let other people find the trough first. I'd only adopt something new if there's a real user need and a stable tool, test it as an optional experiment, and review it with the clinical advisers before students see it.

## Financial Sustainability and Technology Transfer

### Funding Model

Open source doesn't mean free to run. Blankt would have real costs for hosting, text and phone charges, security reviews, and clinical oversight, and ignoring that would put the project and its users at risk. Since the promise is that students don't pay, the money has to come from somewhere else. I'd also set firm rules about what we won't do: no ads, no selling or sharing data, and no features that make money from a student's distress.

My plan is a mix. Universities already care about student wellbeing, so I'd offer campus partnerships where a school covers the running costs of its own chapter, gets training and support, and receives aggregate, anonymous usage reports and never individual data. I'd add grants from foundations and public bodies that fund mental health and student success, plus donations through GitHub Sponsors or Open Collective. All of it would go in a public ledger so contributors and donors can see where the money goes.

### Crowdfunding and DAOs

I looked at two other options. A crowdfunding campaign could pay for one specific milestone, like a launch pilot, and it's also a way to test whether people want the project. But it's a one-time boost and not a foundation. The other option was a DAO, a decentralized autonomous organization where members vote with tokens. I wouldn't use one. Decisions about safety should be made by accountable people with the right expertise, not by token holders. As the project grows, a nonprofit or fiscal host fits better. It also ties back to the hype cycle point from earlier.

### Technology Transfer

Technology transfer means moving a technology from where it was built into wider use, and it matters if you want a project to reach lots of students. I'd pilot Blankt at one campus, write down everything we learn, and publish a deployment guide so student groups and counseling centers elsewhere can start their own chapters. Partnerships with university counseling centers would matter most, because they can provide clinical oversight and they're where a student gets referred when peer support isn't enough. The open license lets other organizations adapt the code and training for their own communities. If a university adopted the platform and ran it on its own, I'd count that as a win, because the goal is to help students and not to own the platform.

### Project Closure

Projects close when they've done what they were for, when something better replaces them, or when the maintainers can't keep going. For a service people might use during hard moments, closing has to be planned carefully. I'd decide ahead of time what conditions would shut Blankt down, like losing most of the maintainers, losing clinical oversight, or having a security problem we can't fix, and I'd announce them publicly well before the date. I wouldn't leave the service running with no oversight, because an unsupervised peer line has risks a closed one doesn't. Students and mentors would get clear notice and a list of other resources, including campus counseling and national crisis lines. Since the project holds so little data, closing would also mean deleting what's left and publishing confirmation that it's gone. Last, I'd archive the repository with a clear notice. If someone wants to continue the work, the open license and documentation make a handoff or a fork possible.

## Conclusion

A lot of college students are stressed, and many either have nobody to talk to or don't want to go through formal channels. A free, anonymous conversation with a trained fellow student can make reaching out feel more normal. Running a project like this takes more than good code. I'd keep the scope small and the safety rules firm, use a mainstream stack and take on technical debt on purpose, and protect privacy by collecting as little data as possible. I'd build a community that includes mentors, clinicians, and students as well as developers, give each group a clear way in, and run things with a public roadmap, small issues, weekly triage, and automation that handles the repetitive stuff. I'd measure health by response times, retention, and mentor wellbeing instead of vanity numbers, pay for it without ever making money off students, and plan for turnover and for the end of the project.

Honestly, most of the risks here are about people. Mentors who graduate, maintainers who burn out, and students who need help at a bad moment. Working open helps with those because it makes the work visible, spreads responsibility, and writes down what would otherwise live in one person's head.

## References

Beck, K., Beedle, M., van Bennekum, A., Cockburn, A., Cunningham, W., Fowler, M., ... Thomas, D. (2001). Manifesto for agile software development. https://agilemanifesto.org

Corrigan, P. (2004). How stigma interferes with mental health care. American Psychologist, 59(7), 614–625.

Cunningham, W. (1992). The WyCash portfolio management system. In OOPSLA '92 Experience Report. ACM.

Eghbal, N. (2016). Roads and bridges: The unseen labor behind our digital infrastructure. Ford Foundation.

Ehmke, C. (2014). Contributor Covenant: A code of conduct for open source communities. https://www.contributor-covenant.org

Eisenberg, D., Golberstein, E., & Gollust, S. E. (2007). Help-seeking and access to mental health care in a university student population. Medical Care, 45(7), 594–601.

Fowler, M. (2009). Technical debt quadrant. https://martinfowler.com/bliki/TechnicalDebtQuadrant.html

Lipson, S. K., Zhou, S., Abelson, S., Heinze, J., Jirsa, M., Morigney, J., Patterson, A., Singh, M., & Eisenberg, D. (2022). Trends in college student mental health and help-seeking by race/ethnicity: Findings from the national Healthy Minds Study, 2013–2021. Journal of Affective Disorders, 306, 138–147.

Repper, J., & Carter, T. (2011). A review of the literature on peer support in mental health services. Journal of Mental Health, 20(4), 392–411.

Snowden, D. J., & Boone, M. E. (2007). A leader's framework for decision making. Harvard Business Review, 85(11), 68–76.

Stephan, C. (2025, September 8). Get grounded with the 2025 Gartner Hype Cycle™ for emerging technologies. Gartner. https://www.gartner.com/en/articles/hype-cycle-for-emerging-technologies

University of California Office of the President. (n.d.). SMART goals: A how to guide. https://www.ucop.edu/local-human-resources/_files/performance-appraisal/How+to+write+SMART+Goals+v2.pdf
