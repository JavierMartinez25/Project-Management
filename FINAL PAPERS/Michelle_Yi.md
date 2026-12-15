## IlliniFind: Managing the Development of a Privacy-Conscious Campus Lost-and-Found Platform

Michelle Yi, Fall 2026, [michyi.com](https://www.michyi.com/)

### Abstract

I lose everything I own, from keys to my phone to even clothes. In the past two years alone, I've lost four water bottles. Each time, I would try to find it by tracing my steps, guessing which front desk to ask, and mostly just hoping it would show up. I'm proposing *IlliniFind* as one place for UIUC students to report lost items, post things they find, search listings, and make private claims. A moderator would review a claim before an item is returned. The technology stack consists of Next.js with Supabase and PostgreSQL for the first version. I'm organizing the project around three things: keeping the first version focused, building privacy and safe returns into the process, and planning for someone to maintain it after launch. This paper features a user flow, proposed architecture, phased roadmap, risk register, and pilot plan with fictional reports to show how I would manage the project.

### Introduction

Here is what usually happens when I lose something on campus. First I retrace my steps. Then I try to work out which building's front desk might have it. However, there have been times where I remembered losing my item outside and wasn't sure where to go. Is it the nearest building and what if there are no buildings nearby? I have seen other students post on the public school-wide social media stories that they have found lost items, or seeking the items that they've lost. That informal system sometimes works, but it depends on the right person seeing the right post before the story disappears.

The process also varies by location and item. For example, Campus Recreation says that reusable water bottles and drink containers are kept for 48 hours, while other lost-and-found items are disposed of after 30 days (University of Illinois Urbana-Champaign Campus Recreation, n.d.). The 48-hour window is quite short, especially if someone doesn't realize an item is missing right away. That's one reason I want the platform to make each office's location and holding rules easy to find.

I've decided to call the platform IlliniFind. It would give students one place to post lost or found items, search current listings, and make private claims. Moderators would review claims before a user is able to claim their item. If a student finds an item that an office handles, the site should direct the student to the appropriate office instead of encouraging them to keep it. UIUC's Division of Public Safety (DPS), for instance, lists property it accepts and items it does not accept, and gives instructions for handling certain sensitive items (University of Illinois Urbana-Champaign Division of Public Safety, n.d.).

I created GitHub issues in the Issue Creation assignment, and I'm using them as a starting plan for this project. They cover researching campus procedures (#137), identifying what students need (#131), designing the user flow (#133), planning for safe returns and privacy (#134), and building the first version (#135). I’d look into AI matching later (#132), after planning the basic version, and keep keyword search as a simpler option. I may change the requirements or technology as I learn more. The screenshot below shows the issues I created.

![](Michelle_Yi_fig1.png)

### Project Vision and Scope

I want students to have one reliable place to check when they lose something on campus. For the first version, I want someone to be able to report an item, have a moderator review it, and search for a possible match. If they think they found their item, they can ask to claim it privately. Once the claim is checked and the item is returned or sent to the right office, the listing can be closed.

Students who lose or find things are the main users. I also have to plan for moderators and campus staff, such as front desk workers, Housing, and DPS. Students need a quick way to post and search so they'll actually use the platform. Moderators need to spot fake or unsafe posts, and campus offices need the site to respect their existing rules and direct items to the right place.

To decide what belongs in the first version, I used the MoSCoW method (Cotton, 2022) to sort features into must-haves, should-haves, could-haves, and things I'm leaving out for now. The must-haves are: reporting, search, private claims, moderation, and status updates. The first release will not include image-recognition matching, university single sign-on, or automatic integration with every building's front desk. Some may be useful later, but none is required to test whether the core reporting, search, and claim process works. This will give me an MVP that I can put in front of people to get useful feedback.

### Background Research and Data Sources

Before deciding exactly what to build, I'd map how lost-and-found works across UIUC. DPS's public page lists which item it accepts, how it handles certain valuables, and what it does not accept (University of Illinois Urbana-Champaign Division of Public Safety, n.d.). University Housing policies cover items left in the residence halls, such as belongings left after move-out (University of Illinois Urbana-Champaign University Housing, n.d.). As touched on earlier, Campus Recreation's website describes its holding period for water bottles and other items (University of Illinois Urbana-Champaign Campus Recreation, n.d.). These examples show that each campus unit can handle items differently, but they don't prove that students find the process confusing. Therefore, I would need to check that by talking with students and front-desk staff, rather than assuming that my experience is universal.

Other teams have created lost-and-found systems before this project proposal. Murugiah and Mat Nawi (2025) describe *FinditHere*, a campus lost-and-found web application with features like item reporting and search, automated text-based matching and alerts, and claims. While the platform is quite similar to IlliniFind's proposal, IlliniFind is designed around UIUC's specific offices and holding rules, and it adds private claim verification and safe-return guidance. Zhou et al. (2024) describe *LostNet*, which uses computer vision to match images of lost items with images of found items. Their study used a custom dataset of 10,499 images across 10 categories. LostNet is a useful example, but its results come from that specific dataset, so I can't assume that the same model would work just as well with items reported at UIUC. Building a dataset like that would also take much time to label and maintain, and may raise privacy questions. In class, we looked at choice of technology as one of the common reasons projects fail (Shaker, 2010), which made me question whether AI matching is worth the extra complexity for a first version. For now, I’d keep AI matching as a later possibility instead of making it part of the MVP.

Finally, I would create synthetic test reports to test whether the initial system works. These would use fictional items with object description, approximate location, date, and time. They would not include real data (like real names, phone numbers, or identifiable photos).

### Proposed Solution and Technology Stack

For the first version, IlliniFind would do four main things:

1. **Report:** Users will be able to submit a lost or found item with its category, description, approximate location, date/time, and optional photo. For items found outdoors, the site will suggest an appropriate campus office or drop-off point.

2. **Search:** Users can search for active listings with keywords, and filter through them by category, location, and date.

3. **Claim:** Users can submit private claims with identifying details that are not shown in the public listing.

4. **Moderate:** Moderators will review reports and accordingly approve or reject claims.

The following user flow shows how these steps fit together. Phase 1 begins with someone submitting a report with details, a moderator reviewing it, and the public listing going live with only the details students need to search. If there is a possible match, the process moves to phase 2, the private claim and return phase. Here, the student claiming the item shares private proof of the item, a moderator verifies details and ownership, a safe return is arranged, and the report is closed and archived.

![](Michelle_Yi_fig2.png)

The item matching would begin with filters for category, location, date, and keywords. The site could suggest possible matches, but it wouldn’t make the ultimate decision on who owns an item. To help check claims, a moderator would leave one identifying detail out of the public listing. For instance, a listing might say “green Owala, found in Grainger,” but leave out the stickers. Someone trying to claim the item could describe the stickers privately, and a moderator would check that detail before helping arrange a return. This helps address the risk of people falsely claiming and retrieving items by requiring a detail for moderators to ask about before approving a return.

For my technology stack, I would like to use Next.js with React for the interface and Supabase for the PostgreSQL database, and file storage. The diagram below shows a proposed system architecture: how everything will work together. This stack could help a small team build the website and its backend together. Supabase would let me set access rules in the database, so only moderators can view private claim details. That way, the information isn’t protected only because it’s hidden on the page.

![](Michelle_Yi_fig3.png)

The database should keep public listing details separate from private claim information. Each report would include the item category, description, approximate location and date, an optional photo, and its status. A claim would include the identifying details and the contact information of the person trying to claim the item. Only authorized moderators would be able to see the private claims. The system would also keep a history of when a report was reviewed, when a possible match was found, and whether the item was returned or the report was closed.

### Project-Management Principles

#### Principle 1: Scope features in stages

I want to keep the project focused on getting one complete workflow working instead of adding too many features. Scope creep is a common reason projects fail (Alicea, 2026), and it would be easy to keep adding features to this platform, such as AI matching, notifications, campus-wide integrations, etc. I would approach the project by using the GitHub issues in this order: first, research campus processes and user needs (#137 and #131), then design the user flow (#133) and safe return guidelines (#134), then build the core platform (#135). I’d revisit AI matching (#132) later.

The first release needs to just answer one question: can a student report an item, find a possible match, and claim it safely? I’d treat Issue #132 (Explore AI-Powered Item Matching) as a research task to revisit after the basic reporting and search flow is clear. If AI turns out to be too difficult or not worth it, keyword search can stay as the fallback.

For each issue, I’d name an owner, set a priority, write an acceptance criteria, and note any dependencies. I wouldn’t let real reports go live until I know who will moderate, what information can be public, how a claim will be checked, and when old data will be deleted.

#### Principle 2: Build privacy, safety, and accessibility into the workflow

Lost items can contain quite a lot of personal information, such as names on IDs, photos on phones, or addresses on mail. Therefore, I’d use the NIST Privacy Framework to think through what data IlliniFind needs, why it needs it, and how that information should be handled (National Institute of Standards and Technology, 2026). In practice, that means IlliniFind should only ask for the information it needs to help return an item, keep contact information private, and delete old reports and photos on a set schedule.

I made safe returns a separate issue (#134: Establish Guidelines for Safe Item Returns) because getting an item back shouldn’t put anyone in an unsafe situation. The platform should encourage returns in busy public places during the day and let people coordinate without posting their phone numbers publicly. It should also direct people to a campus office when that’s where an item needs to be turned in. Before launch, I’d check each office’s current rules because they vary.

Accessibility is also a launch requirement. The platform should work with a keyboard and screen reader, use readable contrast, and work well on mobile devices. I’d use WCAG 2.2 as a checklist, put the relevant requirements into the GitHub issues, and include them in usability testing (World Wide Web Consortium, 2023).

#### Principle 3: Plan for maintenance and handoff

A lost-and-found site that nobody moderates can quickly fill with stale or fake posts. In class, we discussed what can happen when a project depends on one person and maintainers burn out (Alicea, 2026). For IlliniFind, a point of failure is me graduating next semester. Before launch, I would need to know who will moderate, how they’ll be trained, how new contributors can join, and who can eventually take over. I would write a handoff guide with key information someone needs to maintain the site, so they can take over after I graduate without starting from scratch.

Planning and code can happen openly on GitHub, but real item reports and contact details should never appear in public issues. New contributors can use issue templates, feature labels, milestones, and code review. A project is not finished when it ships; maintenance and handoff belong in the project plan too (Alicea, 2026).

Hosting, photo storage, and moderator time all have costs. For IlliniFind to last long-term, ideally a campus office or student organization would agree to take it on. If no one does, I’d keep it as a small student-run pilot and be clear that it doesn’t cover the whole university.

### Roadmap, Roles, and Risks

I used the GitHub issues to plan the 15-week roadmap below. Each phase has a deliverable and connects to one or more of those issues, except the pilot, which would need a new issue. In Week 15, I’d review the pilot results and decide whether keyword search works well enough before considering AI matching.

![](Michelle_Yi_fig4.png)

A larger team could include a project coordinator, UX researcher or designer, front-end and back-end developers, an accessibility reviewer, and a moderator. If the team is small, people can take on more than one role, but I’d still assign a clear owner to each responsibility.

I used the failure-mode analysis we discussed in class: for each step, I asked what could go wrong and how much harm it could cause (Alicea, 2026). The following table shows the risks I identified.

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Someone falsely claims an item | Medium | High | Withhold identifying details; require moderator review |
| Personal information appears in a listing or photo | Medium | High | Review reports before publication; give photo guidance; restrict storage and access |
| Students continue using social media instead | High | Medium | Make mobile reporting quick and provide shareable listing links |
| Too few moderators or moderator burnout | Medium | High | Recruit a campus partner; limit the pilot size and review workload |
| No campus office adopts the platform | Medium | Medium | Run a limited student pilot and document a possible handoff |
| A listing conflicts with a campus unit’s policy | Medium | Medium | Verify procedures by item and location; show current office instructions and links |

One risk I’m especially concerned about is that students may keep relying on Instagram and Snapchat stories. I don’t think IlliniFind has to replace that habit. Each listing could have a shareable link, so students can post it to their story and still direct everyone to one place. IlliniFind also stands as a place for students to post and search listings that stay available longer than a 24-hour story.

### Evaluation

I’d use the pilot to learn whether students use the platform successfully. I’d follow the feedback loop from class: gather input, make sense of it, decide what to change, and then make those changes (Alicea, 2026). Testers would use fictional reports to post lost items, find a possible match, and ask to claim it. I’d track task completion, task completion length, whether search finds the intended match, whether private details stay private, and whether the return instructions make sense. If I compare keyword and AI matching later, I’d also compare how often it finds the right item with how often it suggests the wrong one. I’d use the first round of testing to get a baseline before setting specific goals.

### Conclusion

I came up with this idea because I lose everything I own and I often see students posting about lost items on social media. I’ve also been on the other side: when I come across a lost item on campus, I *usually* don’t do anything because there isn’t an easy place to report it. IlliniFind would give both the person who lost something and the person who found it one place to go, and I think that’s a good reason for it to exist.

Campus units have different rules for lost items. Making the site itself is probably the easy part. The harder part is understanding campus rules, protecting people’s information, making returns safer, and finding someone who can keep the platform running after I graduate. In this paper, I’ve laid out a plan for IlliniFind’s first version, including the basic report, search, and claim features, along with privacy, safety, and accessibility. After creating this pilot, I’d test it with fictional reports and use what I learn to decide what to improve.

This paper lays out a plan to create a place for anyone at UIUC to turn to when they lose something or find something someone left behind.

### References

Alicea, B. (2026). *IS 340: Integrative project management* [Course lecture materials]. University of Illinois Urbana-Champaign.

Cotton, B. (2022). *Program management for open source projects: How to guide your community-driven, open source project*. Pragmatic Bookshelf.

Murugiah, V., & Mat Nawi, R. (2025). FindItHere: Lost and found item matching web application. *Applied Information Technology and Computer Science, 6*(2), 453–472. [https://periodical.uthm.edu.my/index.php/aitcs/article/view/20420](https://periodical.uthm.edu.my/index.php/aitcs/article/view/20420)

National Institute of Standards and Technology. (2026). *NIST privacy framework 1.1*. [https://www.nist.gov/privacy-framework/privacy-framework](https://www.nist.gov/privacy-framework/privacy-framework)

Shaker, K. (2010). Why do projects really fail? *PM Network, 24*(7), 20–21. [https://www.pmi.org/learning/library/identify-factors-cause-project-failure-2442](https://www.pmi.org/learning/library/identify-factors-cause-project-failure-2442)

University of Illinois Urbana-Champaign Campus Recreation. (n.d.). *General policies*. [https://campusrec.illinois.edu/policies/general](https://campusrec.illinois.edu/policies/general)

University of Illinois Urbana-Champaign Division of Public Safety. (n.d.). *Lost and found property*. [https://www.police.illinois.edu/campus-safety-tips/lost-and-found-property/](https://www.police.illinois.edu/campus-safety-tips/lost-and-found-property/)

University of Illinois Urbana-Champaign University Housing. (n.d.). *Hallmarks*. [https://www.housing.illinois.edu/MyHousing/Hallmarks](https://www.housing.illinois.edu/MyHousing/Hallmarks)

World Wide Web Consortium. (2023). *Web content accessibility guidelines (WCAG) 2.2*. [https://www.w3.org/TR/WCAG22/](https://www.w3.org/TR/WCAG22/)

Zhou, M., Fung, I., Yang, L., Wan, N., Di, K., & Wang, T. (2024). LostNet: A smart way for lost and find. *PLOS ONE, 19*(10), e0310998. [https://doi.org/10.1371/journal.pone.0310998](https://doi.org/10.1371/journal.pone.0310998)
