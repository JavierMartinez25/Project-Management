## The Coded Gaze, Running an Algorithmic Bias Resource as an Open-Source Project

Emma Wolf, Fall 2026, [github.com/emma-w0lf](https://github.com/emma-w0lf)

### Introduction

My proposed site for this project is an educational website about algorithmic bias. While I created an initial version of this website for my IS 308 final project, I decided to write about how I could change it into an open-source project while applying the principles of this course.

The website contains many different sections, including facial recognition and healthcare AI, case studies of how facial recognition algorithms have led to wrongful arrests, a timeline of the history of algorithmic harm, profiles of prominent scholars in the area, and a short quiz to test knowledge and increase retainment.

The goal of the website is to centralize knowledge related to the topic as well as educate visitors. Right now, research is spread across journals, court filings, and the news, but it's impossible to find all of this info at once despite it being critical to know. For example, facial recognition algorithms have a 34.7% error rate for darker-skinned women (Buolamwini & Gebru, 2018). I also want this centralized resource to ensure that every single fact and figure is tied to a source.

Accuracy is extremely important when it comes to certain issues, especially healthcare. Despite this, healthcare algorithms are far from perfect. Some used past spending as a way to understand their patients' needs, but this underestimated Black patients' needs (Obermeyer et al., 2019). I hope with this website readers and teachers can rely on it as a reputable way to find this information.

For specifically the transition to an open-source project, the current state of the website is a one-person prototype that was built for one deadline, so I will cover what it takes to turn it into and maintain it as an open-source project with continuous contributions. This paper will go over different principles learned in class applied to have this project meet its goal.

### Project Vision and Project Transparency

The vision statement for my website is to make trustworthy evidence on algorithmic bias easy to find, learn, and teach from. Trustworthy means that every statistic on the site should be sourced and double-checked before publishing, learn means that there is a clear way to help with knowledge retention, and teach from means that the content of the website needs special licenses from this so its content can be reused.

To help break this project into parts, I used Open Canvas (Mozilla, n.d.) to help me picture it better and get a sense of direction. I came up with the following:

- Problem: research on algorithmic bias is spread across many resources, so it is hard for a student or general reader to find.
- Audience: students and instructors who want a reliable overview, plus general readers who are curious about AI bias.
- Solution: a free static website where every part of it is sourced and anyone can suggest edits through GitHub.
- Unique value: every number on the site links back to its original citation, unlike news articles, blog sources, or similar resources.
- Contributors: students, researchers, and developers who can help with the code.
- Channels: I would find contributors through GitHub, instructors who assign the site for part of their course, and campus events.
- Costs: hosting on GitHub Pages is free, so the cost is mainly time from volunteers.
- Metrics: I would measure success by the number of active contributors, the number of merged pull requests and how many courses use the site.

#### Project Transparency

I really wanted to ensure there was project transparency for this site. For me that means making a project's materials, plans and decisions public by default instead of keeping it private. It also affects how the site has to be licensed, how data is shared, and decision making.

For licensing, the code would use the MIT license which lets anybody reuse or modify it. All of the written content would use Creative Commons Attribution 4.0 (CC BY 4.0), which allows reuse if the source is credited. This allows an instructor to use a case study in their course materials legally, encouraging the teaching part of my vision.

Having data transparency means that all the statistics are in a public data file rather than hardcoded per page. Every entry would have the number, source, page number, and the date it was last verified. This also is a unique opportunity to have a valuable dataset public, and also have anybody curious about the data check against the original source.

Ownership-wise, I would start as the only maintainer, but this is dangerous because if I don't have time or I lose interest, the site could depreciate quickly. To reduce this risk, anybody who has five merged pull requests will be invited to become a second maintainer. I would make sure to have a contributing guide and a code of conduct public so that expectations are clear.

### Technical Debt

Technical debt is the future cost that builds up when a project chooses a quick solution instead of a sustainable one (Cunningham, 1992). When I looked back at my original IS 308 prototype, I realized it had a lot of technical debt, mostly because I built it quickly as the only author with one deadline in mind. To keep track of it, I made a debt log of the biggest problems and how I would fix them.

| Debt in the prototype | Planned fix | Risk |
| :-- | :-- | :--: |
| "34.7%" typed 8 times, "17.7%" typed 6 times | One statistics data file, referenced by ID | High |
| All content hard-coded in JavaScript | Rebuild with Astro, one Markdown file per case study | High |
| Clickable boxes and nav links a keyboard cannot reach | Real buttons and links, keyboard testing | High |
| Ongoing legal cases out of date | "Last verified" dates, quarterly review | Medium |
| No tests, no reduced-motion setting | Automated checks on every pull request | Medium |

    <b>Table 1.</b> Technical debt log for The Coded Gaze prototype.

The repeated statistics are the clearest example. The 34.7% figure from the Gender Shades study (Buolamwini & Gebru, 2018) is typed by hand eight separate times in my code; if that number ever needed to be corrected, someone would have to find every single copy, and it's very likely one would get missed. On a site about bias, having two different versions of the same statistic would make readers question everything else on the site, so it also is a measure of how to improve trust.

The content being stuck inside JavaScript has the biggest effect on collaboration. Right now, all of the text lives inside the site's code, which means nobody can fix a typo or add a new case study without knowing how to program. Moving the site to Astro, a static site generator that builds pages from plain text files, would let every case study be its own Markdown file. This way, writers and researchers could contribute without touching any code.

Accessibility debt matters a lot because of what the site is about. Some of the clickable parts of the site are plain boxes that keyboard and screen reader users can't reach, and the site also ignores the reduced motion setting that people with motion sensitivity turn on. A website about technology leaving people out shouldn't be leaving people out itself. Overall, my plan is to write down the debt openly and improve it before inviting outside contributors, so that the expectation is clear from the get-go with no mixed signals.

### Issue Management and Scope

#### Issues and Roadmap

Issues make the work on a project visible, which lets contributors see what needs to be done and pick tasks that match their skills. For Quiz 2, I created issues for this project on the class Kanban board. Choosing the first case studies to feature (#160) is done, and writing the case study pages (#165) is in progress. Making the timeline accessible (#162) is marked as urgent since it currently blocks keyboard and screen reader users. Creating a single file for statistics (#163) is next in line. Testing the interactive features (#164) is on hold until the timeline is finished so that nothing gets tested twice, and adding a quiz section (#161) is a future feature. I also made a "good first issue" for new contributors, which is creating the technical debt log. It's low risk and helps a newcomer learn how the project is organized.

Each issue also has a comment explaining how the work could be done and how it could be rescoped if it ends up being bigger than expected, which keeps work from getting stuck. To organize everything, I grouped the issues into a roadmap. Version 0.5 would create the statistics file and debt log, and version 1.0 would finish the move to Astro and fix the inaccessible elements. Version 1.5 would add new topics like algorithmic bias in hiring and housing, mostly written by contributors. Finally, version 2.0 would add an instructor kit with lesson materials and a quiz that can be exported for classes.

#### Cynefin

Not every problem should be handled the same way. The Cynefin framework sorts problems by how predictable their causes and effects are so that the response actually fits the problem (Snowden & Boone, 2007). My project has an example in each of the four main domains.

- Clear: a typo or a broken link. The fix is obvious, so it follows the normal process and gets fixed right away.
- Complicated: moving the site to Astro. There is a right answer, but it takes some analysis to find, so it should be planned ahead and reviewed carefully.
- Complex: lawsuits that are still in court and new research that keeps coming out. Since the facts are still changing, the best approach is to keep an eye on sources and update the site in small steps instead of writing a final answer.
- Chaotic: an incorrect statistic gets published on the live site. For a site about bias this is a big deal for credibility, so the first step is to take it down, and only then figure out what went wrong and correct it.

#### Rescoping

Rescoping means changing the size of a task when it turns out to be too big. Making the timeline accessible started as one issue, but it actually involved content changes, layout changes, and interactive features all at once. To make it more manageable, I would descope it by first publishing a simple accessible text version of the timeline and then adding the interactive version in a later release. This gets something useful to users sooner and lowers the risk of a big change that never gets finished.

### Workflow and Automation

#### Contribution Workflow

Mapping out a workflow makes the path from an idea to a published page clear for everyone involved. I designed the workflow for adding a new case study around two main rules. A contributor should never have to write code, and nothing goes live until a second person has checked the sources.

1. A contributor proposes a case by opening an issue with at least one primary source, like a court filing or news report.
2. They draft the case using a Markdown template with the same sections as the rest of the site, which are what happened, the outcome, and why it matters.
3. They submit it as a pull request through GitHub's web editor, which works right in the browser and doesn't need any setup.
4. A reviewer checks every number in the draft against its citation.
5. Once the pull request is merged, the site updates automatically.

To support this, the project would have a README explaining what the project is and a contributing guide that walks through this workflow step by step. I would also add a style guide for neutral, well-sourced writing, and use GitHub Discussions so decisions are recorded publicly instead of getting lost in private messages.

#### Automation

On a volunteer project, reviewers' time is the most limited resource, so I want automation to handle every check that doesn't need a human. GitHub Actions would build and publish the site every time a change is merged, and a weekly link checker would catch broken source links, which is really important for a site built on citations. An accessibility scan would also run on every pull request so the keyboard problems from my debt log can't come back. The most important check would stop the site from building if someone types a number directly into a page instead of pulling it from the statistics file, which permanently solves the repeated 34.7% problem. Lastly, Dependabot would keep the site's dependencies updated with small changes that are easy to review.

### Community Building

For an educational site like this one, the most valuable contributors probably aren't programmers. Because of this, I defined four contributor roles. Writers would draft new case studies, and source checkers would verify each statistic against its citation. Designers would focus on accessibility and layout, and instructors would use the site in their classes and let us know what's missing.

To help people get started, beginner-friendly tasks would be labeled as good first issues, like the debt log. I would also hold a docathon once a semester, possibly with an IS class or the University Library. A docathon is basically a hackathon for writing, where people spend an afternoon drafting and fact-checking case studies together. Events like this make it easier for people to make their first contribution and help contributors get to know each other.

To measure how the community is doing, I came up with four KPIs for the first year:

- 10 active contributors
- A median of 7 days from pull request to merge, so contributors don't lose interest while waiting
- 100% of sources re-verified every quarter
- 3 courses using the site

The last one is the most meaningful to me, since it shows whether the site is actually useful for teaching.

Community health is also really important for this project. The topic involves real people who were harmed by biased systems, so discussions can get sensitive. The code of conduct would set expectations for respectful discussion based on evidence, and the style guide would ask contributors to describe affected people with care and stick to published sources instead of speculation. I would also add an acknowledgments page to publicly recognize contributors, which would hopefully encourage them to come back after their first contribution.

### Sustainability

A lot of open-source projects don't fail because of one big problem, but because maintenance slowly stops (Eghbal, 2020). The Gartner hype cycle describes how interest in a technology rises to a peak, drops into a "trough of disillusionment," and then slowly recovers (Fenn & Raskino, 2008). Public attention to AI bias works in a similar way, since it spikes whenever there's a big news story and fades afterward. A project that depends on that attention would die in the quiet periods, so I designed this site to survive the years between headlines with free hosting, automated checks, and a small group of maintainers.

Funding-wise, the site is static, so hosting it on GitHub Pages costs nothing. If costs come up later, like a custom domain or supplies for a docathon, donations could be collected through Open Collective, which shows publicly how the money is spent. A small teaching grant would also be an option.

To give the project a clear direction, I set a SMART goal, which is a goal that is specific, measurable, achievable, relevant, and time-bound (Doran, 1981). My goal is to publish five new peer-reviewed case studies by the end of Spring 2027, each with a verified primary source.

Since we talked about project decay in class, I also wanted to plan for the possibility of the project ending. If nobody is able to maintain the site anymore, the repository would be archived and the site would be frozen as it is. The "last verified" dates would stay visible on every page so readers know how current each fact is. I think an honest archive is much better than a site that quietly keeps spreading outdated information.

### Conclusion

Applying the principles from IS 340 really changed how I think about this website. Before this class, I saw it as a finished project that I turned in for a grade. Now I see it more as a starting point that needs a clear vision, a community, and a plan to stay accurate over time.

The biggest lesson I took away is to store each fact once. Having multiple truth sources stack up fast, especially as you start scaling.

I also learned that contributing shouldn't require code. The people who know this research best are writers, researchers, and librarians, so the workflow has to work for them and not just for developers.

Finally, routine checks should be automated, and a project should plan for decay from the very beginning, including how it would end if it had to.

Overall, I think these changes would let my one-person prototype turn into a resource that other people can build on, trust, and teach from.

### Use of Generative AI

I used Claude (Anthropic, 2026) to shorten my submission, since the original was too long. I also had it revise my text for spelling and grammar.

### References

Anthropic. (2026). *Claude* (Opus 5.5) [Large language model]. <https://claude.ai>

Buolamwini, J., & Gebru, T. (2018). Gender shades: Intersectional accuracy disparities in commercial gender classification. *Proceedings of Machine Learning Research, 81*, 77–91. <https://proceedings.mlr.press/v81/buolamwini18a.html>

Cunningham, W. (1992). The WyCash portfolio management system. In *Addendum to the Proceedings of OOPSLA '92* (pp. 29–30). ACM. <https://doi.org/10.1145/157709.157715>

Doran, G. T. (1981). There's a S.M.A.R.T. way to write management's goals and objectives. *Management Review, 70*(11), 35–36.

Eghbal, N. (2020). *Working in public: The making and maintenance of open source software*. Stripe Press.

Fenn, J., & Raskino, M. (2008). *Mastering the hype cycle: How to choose the right innovation at the right time*. Harvard Business Press.

Mozilla. (n.d.). *Open leadership training series*. <https://mozilla.github.io/open-leadership-training-series/>

Obermeyer, Z., Powers, B., Vogeli, C., & Mullainathan, S. (2019). Dissecting racial bias in an algorithm used to manage the health of populations. *Science, 366*(6464), 447–453. <https://doi.org/10.1126/science.aax2342>

Snowden, D. J., & Boone, M. E. (2007). A leader's framework for decision making. *Harvard Business Review, 85*(11), 68–76.
