## The Copenhagen Sustainable Tech Hub: Managing an Open-Source Platform for Urban Climate Collaboration
Mahitha Pamulapati, Fall 2026, [github.com/mahithapamula](https://github.com/mahithapamula)


### Abstract

This paper proposes the Copenhagen Sustainable Tech Hub, an open-source web platform that connects the people working on climate and sustainability problems in Copenhagen: companies with green technology, city departments with problems to solve, universities with research, and startups looking for partners and pilot sites. Today these groups mostly find each other through people they already know or by chance at conferences. The Hub would give them one shared place to post challenges and find collaborators, with pilot projects tracked in the open. Beyond describing the platform, the paper explains how I would manage it as an open-source project. I apply several principles from this course: writing a clear project vision and scope, building and measuring a contributor community, managing work through issues and a triaged roadmap, controlling technical debt, mapping and automating workflows, and planning for long-term sustainability and funding. The goal is a project that can start as a small pilot and still be running after its first round of funding ends.


### Introduction

Copenhagen has spent more than a decade building a reputation as one of the most climate-focused cities in the world. Its CPH 2025 Climate Plan, adopted in 2012 (City of Copenhagen, 2012), set the goal of becoming the world's first carbon-neutral capital by 2025, and the city is especially known for how many people bike there. Even so, in 2022 the city gave up on the 2025 deadline after its waste-to-energy plant failed to secure funding for carbon capture, and it now aims to be among the first carbon-neutral capitals by 2030 (Wenande, 2022; City of Copenhagen, n.d.). Part of the reason is that the work is spread across many different actors. A startup may have a sensor that measures building energy use but no building to test it in. A city department may want to cut emissions from its vehicle fleet but not know which local companies could help. A university research group may publish a promising method that never leaves the lab because no business ever hears about it.

The Copenhagen Sustainable Tech Hub is my answer to this coordination problem. It is a website where each of these groups has a profile and where challenges and pilot opportunities are posted publicly. Anyone can follow how joint projects are going. The first version is a pilot: a landing page for partners, a searchable partner directory, role-based login for the different kinds of users, and a feed of open data from the City of Copenhagen. The platform would be built with a React front end, a Django back end, a PostgreSQL database, Auth0 for authentication, and hosting on Amazon Web Services.

I chose to frame this as an open-source project because the problem itself is about openness. A platform meant to break down information silos between organizations should not be a closed product owned by one of them. If the code and the decision-making are public, the organizations using the platform can see how it works and help improve it. It also means that if the Hub works in Copenhagen, another city could copy and reuse it. The rest of this paper describes the project and then walks through how I would manage it using the open-source and working-open principles from this course.


### Background: The Coordination Problem

Sustainability work in a city involves what project managers would call many stakeholders with different incentives. Companies want customers and test sites. The city wants measurable emissions reductions and wants to spend public money responsibly. Universities want their research to have real-world impact and want partners for grant applications. Startups want visibility and early customers. These groups often want the same outcome but speak different languages and move at different speeds. A city procurement process can take months, while a startup may run out of money in that time.

Existing tools only partly solve this. Business networking sites are general and not focused on climate work. City websites post procurement notices but are not designed for open-ended collaboration. University technology transfer offices handle licensing but rarely reach small companies. What is missing is a neutral, shared space built specifically for matching climate challenges with the people who can solve them, and for making the results visible so that successful pilots can be repeated. The Hub is designed to fill that gap.


### Project Vision and Scope

The first principle I applied was writing a clear project vision before designing anything, as we practiced with the Open Canvas in Assignment 1 (Statement and Open Canvas). My vision statement for the Hub is: to make it easy for anyone working on climate solutions in Copenhagen to find the right partner, start a pilot, and share what they learned in the open. Every feature has to support at least one part of that sentence: finding partners, starting pilots, or sharing results.

Working through the Open Canvas also forced me to be specific about who the project is for and what is out of scope. The primary users are four groups: companies, city departments, universities, and startups. Contributors are developers, designers, translators, and writers who help build and document the platform. The value to users is faster partner matching and public visibility. Contributors get to work on real climate problems and build their portfolios, and they also get to know the companies and city teams using the platform.

Defining scope also means deciding what the project will not do (Watt, 2014). The pilot will not handle payments or contracts between partners, because those involve legal risk and would slow the project down. It will not try to serve every city at once; it focuses on Copenhagen so the team can learn from one real community before expanding. It will not build its own login system, because Auth0 already handles authentication securely. Keeping the scope this narrow is what makes a pilot realistic. In the course we discussed rescoping and descoping as normal parts of a project rather than signs of failure, and I expect the scope to be adjusted after the pilot based on what users actually use.


### Why Open Source, and How the Project Is Shared

Running the Hub as an open-source project solves several problems at once (Weber, 2004). The biggest one is trust. The city and competing companies are more willing to use a platform when they can see exactly how it handles their data and how matching works. It also widens the talent pool. Copenhagen has strong universities and an active tech community, and an open repository lets students and volunteers contribute without being hired. Reuse is another benefit. If another city wants its own hub, it can fork the code rather than starting from nothing, which spreads the benefit beyond Copenhagen.

All code would live in a public GitHub repository, and all planning would happen in public issues and discussions, following the working-open approach from the Mozilla Working Open material (Mozilla Foundation, n.d.). I would license the code under the Apache License 2.0 (Apache Software Foundation, 2004). Like the MIT License, Apache 2.0 is permissive, so companies and cities can use and modify the code freely. I chose it over MIT because it includes an explicit patent grant, which matters when companies with their own technology are contributing code. Documentation and other written content would be released under Creative Commons Attribution 4.0 so they can be translated and reused.

Open does not mean unmanaged. Anyone can fork the repository or open an issue, but changes to the main branch go through pull requests that must pass automated tests and be reviewed by at least one maintainer. A CONTRIBUTING file explains how to set up the project locally and what a good pull request looks like. A code of conduct sets expectations for how people treat each other. This combination keeps the project open while protecting the quality of the main codebase.

The project also connects naturally to open data, which we covered early in the semester. One of the pilot features is a feed of public datasets from the City of Copenhagen, such as energy and mobility data, displayed alongside the challenges they relate to. Data the Hub itself produces, such as anonymized counts of pilots started or challenges solved, would also be published openly so that researchers can study what works.


### Community Building and Measuring Commitment

An open-source project is only as strong as its community (Fogel, 2020), so the second major principle I applied was community building. The Hub actually needs two communities: the users who post challenges and form partnerships, and the contributors who build and maintain the platform. These overlap. A university student might contribute code and also represent a research group on the platform.

To get started, I would recruit a small founding team rather than trying to attract everyone at once. This would include a maintainer for the front end, one for the back end, a documentation lead, and a community lead who manages communication with partner organizations. I would recruit early users through the city's sustainability office, university innovation centers, and existing startup networks, aiming for a small group of committed pilot partners rather than a long list of inactive accounts. For contributors, I would label beginner-friendly issues as good first issues and hold an online onboarding session each month.

Public events are one of the best ways to grow both communities. I would run a hackathon each semester where students and local developers build features together, and a docathon focused on writing guides and translating content into Danish. These events produce real work, but they also turn interested people into regular contributors who feel ownership of the project.

To know whether the community is healthy, the project needs key performance indicators. For contributors, I would track the number of active contributors each month, how many first-time contributors make a second contribution, and the median time for a pull request to get its first review. For users, I would track the number of active partner organizations, the number of challenges posted, and, most importantly, the number of pilots that actually start because of a match made on the Hub. That last measure ties directly back to the vision. A platform with many sign-ups but no pilots would not be achieving its purpose, and these KPIs would make that visible early. Table 1 lists each KPI and what it shows.

<b>Table 1.</b> Key Performance Indicators for the Hub's Two Communities

| Community | KPI | What it shows |
| :-- | :-- | :-- |
| Contributors | Active contributors each month | Whether the contributor base is growing or shrinking |
| Contributors | First-time contributors who make a second contribution | Whether onboarding turns newcomers into regulars |
| Contributors | Median time for a pull request to get its first review | Whether review is becoming a bottleneck |
| Users | Active partner organizations | Whether the platform is reaching its four user groups |
| Users | Challenges posted | Whether partners are using the Hub to share problems |
| Users | Pilots started through a match on the Hub | Whether the Hub is achieving its vision |


### Managing Work Through Issues and a Roadmap

The third principle I applied was issue management. In Quiz 2 (Intro to Issue Management) I set up a project board for the Hub, and that board shows how the project's work would be organized day to day. Each piece of work is a GitHub issue placed in a column that shows its status. Building the pilot landing page for partners became the main tracking issue ([#87](https://github.com/OREL-group/Project-Management/issues/87)). Around it, smaller issues were sorted by status: the partner directory search and filters ([#79](https://github.com/OREL-group/Project-Management/issues/79)) is in To Do; Auth0 role-based login ([#81](https://github.com/OREL-group/Project-Management/issues/81)) is In Progress; a bug in the registration form ([#83](https://github.com/OREL-group/Project-Management/issues/83)) is marked Urgent; the City of Copenhagen open data feed ([#80](https://github.com/OREL-group/Project-Management/issues/80)) is On Hold while we wait for access details; Danish language support ([#84](https://github.com/OREL-group/Project-Management/issues/84)) is marked Future; and deploying the pilot to AWS ([#85](https://github.com/OREL-group/Project-Management/issues/85)) is Done. Figure 1 shows the board.

| ![](https://github.com/user-attachments/assets/05cfffd1-05de-41b4-aa90-09b4e2cc0194) |
| :--: |
| <b>Figure 1.</b> Quiz 2 Project Board, With Each Issue Feeding the Tracking Issue (#87) |

This structure makes triage possible. When a new issue arrives, a maintainer decides whether it is a bug or a feature, how urgent it is, and whether it fits the current scope. A broken registration form blocks new partners from joining, so it jumps ahead of everything else. Danish language support is important, but it can wait until the core features work, so it is parked in Future rather than deleted. On Hold makes dependencies visible: the open data feed cannot move forward until the city provides access, and labeling it that way keeps it from silently stalling. Sizing matters too. Large goals like the landing page are broken into smaller linked issues that one person can finish in a reasonable amount of time, which is how a project moves from one big idea to many manageable pieces.

The issues roll up into a roadmap with three stages. The first is the pilot: landing page, partner directory, role-based login, and deployment. The second is the collaboration release: posting challenges, matching partners, tracking pilot progress publicly, and adding the open data feed. The third is the expansion release: Danish language support, an API so other tools can connect to the Hub, and the documentation another city would need to launch its own version. Figure 2 maps the three stages as a project plan. Each stage has goals written in the SMART format. For example, the pilot goal is: *onboard ten partner organizations, with at least two from each user group, and start at least two pilot projects through the Hub within six months of launch.* That goal is specific, measurable, achievable for a small team, relevant to the vision, and time-bound.

| ![](https://github.com/user-attachments/assets/0b7d3d13-ca64-478a-b39d-bd03fba7144d) |
| :--: |
| <b>Figure 2.</b> Project Plan for the Hub's Three Roadmap Stages |


### Project Complexity and Adaptive Planning

Not every part of the Hub can be planned in the same way, and the Cynefin framework from the course (Snowden & Boone, 2007) helps explain why. Some work is clear or complicated: deploying to AWS or adding a search filter has known solutions, so it can be planned and estimated in advance. Other work is complex: whether companies and city departments will actually use the platform to collaborate depends on people and politics, and nobody can really predict it. For complex work, Cynefin recommends probing, sensing, and responding, meaning small experiments, watching what happens, and adjusting.

That is why the Hub uses an agile approach with two-week development cycles (Project Management Institute, 2017) rather than a fixed plan for the whole project. At the end of each cycle, the team looks at what was built and checks the KPIs. We would also talk with pilot partners about what is and is not working. If partners are ignoring the directory but asking for a way to post challenges, the roadmap changes. Feedback is collected through a public discussion board and a short survey after each pilot starts. This keeps the project responsive and avoids spending months building features nobody wants.


### Workflow Mapping and Automation

In Assignment 3 (Workflow Mapping) I mapped a workflow process, and applying that to the Hub shows where work can get stuck. The core user workflow (Figure 3) looks like this: an organization signs up and is verified, creates a profile, either posts a challenge or browses existing ones, connects with a potential partner, agrees to start a pilot, and finally posts updates and results. Mapping this flow showed two risky points. Verification could become a bottleneck if one person has to approve every organization by hand, and the step from connecting to actually starting a pilot is where partnerships are most likely to fade away.

| ![](https://github.com/user-attachments/assets/78592ef8-0565-4cd1-9a21-7b61789d2e16) |
| :--: |
| <b>Figure 3.</b> Core User Workflow, With the Bottleneck and Drop-off Points Shaded |

The contributor workflow can be mapped the same way: find an issue, claim it, create a branch, open a pull request, pass automated checks, get a review, and merge. Here the likely bottleneck is review. If pull requests wait weeks for feedback, new contributors lose interest and leave.

Automation addresses several of these bottlenecks, which connects to our unit on automation and DevOps. GitHub Actions would run tests and code style checks on every pull request, so reviewers spend their time on design and logic instead of formatting. Merges to the main branch would deploy automatically to a staging site, and tagged releases would deploy to production on AWS, which reduces the risk of manual deployment mistakes. Bots would welcome first-time contributors and label new issues by area. They would also flag any pull request that has gone a week without a review. On the user side, organizations with a verified email domain could be approved automatically, leaving human review only for unusual cases, and partners would receive an automatic reminder if a connection has not turned into a conversation after two weeks. The goal is not to automate everything but to automate the repetitive steps so people can focus on judgment and relationships.


### Managing Technical Debt

Any pilot built quickly will take shortcuts, and my technical debt analysis in Assignment 2 shaped how I would handle them. Some debt is a reasonable trade-off. For example, the first version of the partner directory might use simple database queries for search instead of a dedicated search engine, because there will only be a few dozen organizations at first. That choice is fine as long as it is written down and revisited before the platform grows.

The danger is debt that nobody tracks. To prevent that, every known shortcut gets its own issue with a technical-debt label, explaining what was done and when it should be fixed. A portion of each development cycle is reserved for paying down debt rather than only adding features. Documentation debt counts too: if the setup instructions are out of date, new contributors cannot get started, which directly hurts the community. Keeping the README and contributing guide up to date is treated as real work with its own issues. Dependency updates for React, Django, and other libraries are automated where possible so the project does not fall behind on security patches.


### Sustainability and Funding

Many open-source projects fail not because the idea is bad but because they lose their maintainers or their money. Our unit on project sustainability and the Gartner Hype Cycle is relevant here. A platform like the Hub could get a burst of attention at launch, followed by a drop in interest once the novelty wears off. The plan is to expect that dip and use it to focus on the partners who are getting real value, rather than chasing new sign-ups.

To avoid depending on one person, the project would have a clear governance model (Cotton, 2022). A small steering group would set priorities each quarter. It would include someone from the city and someone from a partner university, plus a few longtime contributors. Maintainer roles would be documented and shared, so no single person is the only one who knows how to deploy or review a part of the code. Decisions and meeting notes would be published in the repository so new members can catch up.

Funding would come from a mix of sources so the project does not rely on one. In the pilot phase, the main source would be a grant or in-kind support from the city's climate program and partner universities, which already have budgets for innovation and research impact. Companies that benefit from the platform could become sponsors through GitHub Sponsors or Open Collective, with all spending published openly. Hosting costs could be reduced through cloud credits for nonprofit and research projects. Later, if other cities want their own hub, the project could offer paid setup and support while keeping the code itself free, a common model for sustaining open-source software. Technology transfer also plays a role: when a university research project finds a company partner through the Hub, that success story becomes evidence the project can use in future grant applications.


### Conclusion

The Copenhagen Sustainable Tech Hub is a response to a real coordination problem: the companies, city departments, universities, and startups working on climate solutions often cannot find each other quickly enough to act. By putting challenges and pilot results in one open place, the Hub tries to make it easier for these groups to actually work together.

Managing the project well matters as much as the software. Throughout this paper I applied principles from the course: a clear vision and scope written through the Open Canvas, community building measured with concrete KPIs, issue management with triage and a SMART-goal roadmap, adaptive planning guided by the Cynefin framework, workflow mapping and automation, deliberate management of technical debt, and a plan for governance and funding that does not depend on any single person or source. I think these give the Hub a realistic path from a small pilot in Copenhagen to something other cities could copy. Working in the open is also what would make people trust the Hub in the first place, which is why I think it is the right way to manage a project like this.


### References

Apache Software Foundation. (2004). *Apache License, Version 2.0*. https://www.apache.org/licenses/LICENSE-2.0

City of Copenhagen. (n.d.). *Climate city contract: 2030 climate neutrality commitments*. NetZeroCities. https://www.kk.dk/sites/default/files/2025-06/04.06.25%20-%20Orienteringsnotat%20om%20tildelingen%20af%20EU%20Cities%20Mission%20Label%20til%20K%C3%B8benhavns%20Kommune.pdf

City of Copenhagen. (2012). *CPH 2025 Climate Plan*. City of Copenhagen, Technical and Environmental Administration.

Cotton, B. (2022). *Program management for open source projects: How to guide your community-driven, open source project*. The Pragmatic Bookshelf.

Fogel, K. (2020). *Producing open source software: How to run a successful free software project* (2nd ed.). https://producingoss.com/

Mozilla Foundation. (n.d.). *Working open*. Open Science Leadership Workshop. http://mozillascience.github.io/open-science-leadership-workshop/01.2-working_open.html

Project Management Institute. (2017). *Agile practice guide*. Project Management Institute.

Snowden, D. J., & Boone, M. E. (2007). A leader's framework for decision making. *Harvard Business Review, 85*(11), 68–76.

Watt, A. (2014). *Project management*. BCcampus. https://opentextbc.ca/projectmanagement/

Weber, S. (2004). *The success of open source*. Harvard University Press.

Wenande, C. (2022, August 23). Copenhagen abandons 2025 CO2-neutrality goal. *The Copenhagen Post*. https://cphpost.dk/2022-08-23/news/copenhagen-abandons-2025-co2-neutrality-goal
