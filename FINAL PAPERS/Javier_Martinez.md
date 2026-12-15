
# Horror Games on Steam: Managing an Open-Source Dataset

Javier Martinez, Fall 2026, https://github.com/JavierMartinez25

IS 340: Integrative Project Management

## Introduction and Project Background

Video games are often seen as entertainment, but they can also be studied as cultural data. How video games are categorized, described, and presented online can tell us a lot about genres and how people understand them. Steam is a good example of this because it uses tags and descriptions to help users discover games based on their interests (Valve, n.d.-b). However, categorizing video games is not always simple because many games overlap with different genres, themes, and gameplay styles.

During the Spring 2026 semester, I worked on a project for IS 310: Culture as Data, where I created a dataset of horror games on Steam. My original idea was to study video game genres and how they have changed over time. However, I realized this was too broad and narrowed my focus to horror games. The purpose of the project was to understand how horror games are represented through Steam tags and game descriptions and to identify which other genres, themes, and gameplay styles are commonly associated with them.

At the beginning of the project, I considered manually collecting information about different horror games. However, that would have taken a significant amount of time, so I eventually created a Python script to collect information from Steam store pages and organize it into a dataset. The original project includes a Python web scraping script, a CSV dataset, a Jupyter Notebook, documentation, and a final essay explaining the results.

The dataset contains four main columns: the game title, its Steam URL, the associated tags, and the short description on its store page. This information allowed me to identify common patterns and examine how horror connects with categories such as psychological horror, survival, action, atmospheric games, and multiplayer experiences.

For this paper, I would like to develop my previous project into an open-source project that could continue beyond the original class assignment. Instead of being the only person responsible for collecting, organizing, and interpreting the data, I would create an environment where others could contribute and improve it over time. I will explain how I would manage this project by applying concepts such as working open, community management, version control, technical debt, automation, project roadmaps, and sustainability.

## Project Vision, Scope, and Open Canvas

My project's vision is to understand how horror games are represented on Steam through tags and game descriptions. By creating and analyzing a dataset of horror games, my goal is to show that horror is not just one specific type of game but can include different genres, themes, and gameplay styles. Developing this as an open-source project would allow others to contribute to the dataset, explore their own research questions, and improve how the information is collected and analyzed.

One of my main goals would be to keep the project scope realistic. Watt (2014) discusses scope planning as an important part of determining what work a project needs to accomplish. For my project, I would keep focusing on horror games on Steam instead of immediately expanding into other genres or gaming platforms. Expanding too quickly could create additional responsibilities that the team may not have enough time or resources to handle.

Once the project becomes more established, contributors could discuss applying the same methodology to other genres. However, this would be a potential future goal rather than a requirement for the initial release.

### Open Canvas

The Open Canvas assignment helped me think about my project from both a product perspective and a community perspective. It allowed me to identify the problem my project addresses, the intended users, the resources required, and the types of contributors who could help develop it.

The main problem is that horror games on Steam can be difficult to categorize because they often overlap with different genres and gameplay styles. My solution is to organize Steam tags and descriptions into a dataset that allows users to identify common patterns and genre connections. The unique value proposition is that users can analyze information from multiple games without visiting hundreds of individual Steam store pages.

The main users of this project would be gamers, students, and researchers interested in horror games or video game data. Students could use the dataset for assignments, while researchers could use it to study the ways digital platforms categorize cultural products. GitHub would be the main channel for sharing the project, its documentation, and its findings.

Ideal contributors would have skills in Python, data collection, data analysis, GitHub, or knowledge of video games. However, I would not limit contributions to people with programming experience. Contributors could also help improve documentation, identify errors, suggest research questions, or provide feedback. Some of the first people I would reach out to are my previous IS 310 group members and other students interested in gaming or data analysis.

The resources required would include Steam store data, a computer, Python, GitHub, data analysis tools, and time to keep the project running. My key metrics would include the number of games collected, tags analyzed, common patterns identified, and the overall quality of the dataset. I would also consider whether others can reproduce the analysis, since a large dataset would not necessarily make the project successful if the information is inaccurate or difficult to use.

## Applying Open-Source and Working Open Principles

One of the main concepts from this course is working open. There is an important difference between making a project publicly available and actually managing it using open-source principles. For example, I could upload my dataset and Python script to a public GitHub repository, but that wouldn't automatically mean other people know how to contribute.

The Mozilla Foundation (n.d.) explains that working open requires organizing a project so people outside the original team can participate meaningfully. For my project, this would involve making the development process transparent and giving contributors access to information about the project's goals, current tasks, and decisions.

I would use public GitHub issues to talk about potential improvements and problems. For example, if someone noticed that certain games appeared more than once in the dataset, they could create an issue explaining the problem. Other contributors could then discuss possible solutions and decide how to address it. Keeping these discussions public would allow future contributors to understand why certain decisions were made.

Working open would also involve sharing progress throughout the project instead of waiting until everything is completed. Receiving feedback earlier could help the team identify problems before spending too much time working on something that may not be useful. This also connects to Agile methodology, where a project can be improved gradually through feedback and smaller development cycles.

### Open-Source Licensing

Another important part of managing an open-source project would be choosing an appropriate license. According to the Open Source Initiative (2024), open-source software involves more than allowing people to view the source code. It must also allow redistribution and modification under appropriate licensing terms.

I would consider using the MIT License for the project's original Python code because it allows others to use, modify, and share the code while keeping the original copyright and license notice.

However, I would need to treat the dataset differently from the code. Since the information comes from Steam store pages, some of the content belongs to Valve or individual game developers. Publicly accessible information does not necessarily mean it can be freely redistributed.

Before expanding the project, I would review Steam's applicable terms to determine what information and collection methods are permitted (Valve, n.d.-a). If certain information could not be redistributed, I could still make the original code, documentation, methodology, and independently created example data available. This would allow the project to follow open-source principles while respecting the rights of other people and organizations.

## Project Management and Organization

### GitHub and Documentation

GitHub would be the main platform I would use to manage the project. Since my original project was already developed using GitHub, continuing to use it would make the transition easier. I would create a separate repository for the open-source version while keeping a reference to the original IS 310 repository.

The repository would include the project's code, documentation, contribution guidelines, licensing information, and a roadmap. The README would be especially important because it would explain the project's purpose, how the dataset is structured, what tools are required, and how someone can contribute.

Fogel (2023) discusses the importance of establishing clear documentation, communication channels, and contributor guidelines when developing an open-source project. I think these resources are especially important for my project because new contributors may not have the same background knowledge as the original team.

### Issue Management and Kanban Boards

I would use GitHub Issues to organize tasks and keep track of problems that need to be addressed. Examples include identifying duplicate entries, improving the data-cleaning process, updating documentation, creating visualizations, or fixing problems in the Python code.

I would also use a GitHub Project Board to organize these issues using a simple Kanban-style system. The board would have four main categories:

- To Do: Tasks that need to be completed.
- In Progress: Tasks that contributors are currently working on.
- In Review: Tasks that have been completed but still need to be reviewed.
- Done: Tasks that have been reviewed and completed.

This would make it easier for contributors to understand the project's current status and reduce the chances of multiple people working on the same task without knowing about each other.

I would also apply issue triaging by ranking tasks by importance. For example, a problem that causes inaccurate data would have a higher priority than creating an additional visualization. Larger issues could also be divided into smaller tasks to make them easier for contributors to complete.

Since the project would initially have a small team, I would avoid making the management process too complicated. I think a simple project board and issue tracker would be enough to keep everyone organized.

### Version Control and Development Workflow

Version control would be important because multiple contributors could make changes to the same project. I would use Git branches so contributors can work on changes without directly affecting the main version of the project.

Once a contributor completes a change, they could submit a pull request explaining what they changed and why. Pull requests let collaborators discuss and review changes before they become part of the project (GitHub, n.d.-a).

For example, if someone wanted to improve the way the dataset handles missing descriptions, they could work on a separate branch, test the changes, and submit a pull request. Another contributor or maintainer would inspect the changes before merging them into the main branch.

This connects to separating development from production. Contributors can experiment in the development environment, while the main branch and published releases contain reviewed versions of the project. This would help prevent incomplete changes from affecting the dataset that other people are using.

## Managing an Open-Source Community

### Team Structure and Governance

At the beginning of the project, I would aim to have a small team of around three to five contributors. I think this is a realistic team size because the project does not initially require many people or a complicated management structure.

As the original creator, I would initially serve as project manager and maintainer. My responsibilities would include organizing the project, reviewing contributions, maintaining the project's vision, and helping resolve problems. Other contributors could focus on programming, data collection, data analysis, or documentation depending on their interests and skills.

I would also want contributors to be involved in decision-making. For example, if someone suggested adding new columns to the dataset, the team could consider whether the additional information would be useful and whether there are enough resources to maintain it.

Although I would initially be responsible for final decisions, I would want those decisions to be based on community feedback. If the project grows, contributors who consistently produce valuable work could eventually become maintainers themselves. This would reduce the project's dependence on one person.

### Distributed Collaboration

One advantage of open-source projects is that contributors don't need to be in the same physical location or work at the same time. Since contributors might have different class schedules, jobs, or personal responsibilities, I would use asynchronous communication as the main method of collaboration.

I would use GitHub as the main location for project-related discussions and decisions. If the team needed more direct communication, we could also use Discord or occasional online meetings. However, we would still document important decisions from those conversations on GitHub so contributors who were not present could understand what happened.

I think this would make the project more flexible and lessen the need for everyone to be available at the same time.

### Building and Maintaining the Community

One challenge of managing an open-source project is encouraging people to contribute and stay involved. Simply creating a public repository does not guarantee that people will want to contribute.

I would create beginner-friendly issues that let people with less experience contribute without needing to understand the entire project. Examples include identifying missing information, correcting documentation, or checking whether a visualization is understandable. This connects to the concept of no-code contributions discussed in class (Alicea, 2026).

I would also give constructive feedback when reviewing contributions and recognize contributors for their work. Since most contributors would likely be volunteering their time, I would not expect everyone to work on the project every day. Instead, I would try to create an environment where people can contribute based on their availability and interests.

## Technical Stack and Technical Debt

### Choice of Tools and Initial Technical Debt

The main tools I would use for this project are Python, GitHub, Steam store data, CSV files, and data analysis tools. My original project used Python libraries such as Requests, BeautifulSoup, and pandas. I would also continue using Jupyter Notebook because it makes it easier to combine code, explanations, and visualizations in one place.

At the beginning, I would store the dataset as a CSV file because CSV files are simple to work with and don't require users to set up a database.

I think my choice of tools would create relatively low technical debt at the beginning. These tools are enough to collect, clean, analyze, and share the dataset without making the project more complicated than it needs to be. However, some technical debt would still exist because the first version of the project would likely focus more on getting the dataset working than on making every part of the code perfectly organized.

Technical debt can happen when a quicker or easier solution is chosen, and more work is needed later (Alicea, 2026). For example, my original Python script was mainly designed to collect the information needed for my class project. It lacks a complete system for handling unsuccessful requests, checking for duplicate information, or automatically testing whether the output is correct.

My strategy for minimizing initial technical debt would be to keep the technical stack simple and use only the tools necessary for the project. I would also document known problems and create GitHub issues for improvements that may not be immediately necessary but could become important later. This would let the team track technical debt as the project develops.

### Technical Debt Over a Five-Year Period

Over a five-year period, one source of technical debt would be migrating to newer versions of Python, data analysis libraries, or other parts of the technical stack. Updates could require changing existing code so that it continues to work with newer versions.

As discussed in class, replacing layers of a technical stack can happen gradually, meaning old and new solutions may have to exist at the same time during migration. This could increase the time and effort needed to maintain the project.

Another potential source of technical debt would be changes to Steam. Since the project depends on information from Steam store pages, changes to the website's structure or data access policies could affect how the original code works. If the team does not address these issues over time, the project could experience project decay, where existing tools and data gradually become outdated or less useful.

Cost and scalability could also create technical debt over five years. Some tools or services could change their pricing, licensing, or availability, making it necessary to move to another solution.

For example, if the dataset became much larger or more complex, storing and processing all the information in CSV files might become difficult to manage. At that point, the team could consider moving to a database. However, this would require updating existing code, transferring the data, testing the new system, and updating the documentation.

I would not immediately switch to a more complicated system simply because it might be useful in the future. Instead, I would evaluate whether the existing system still meets the project's needs.

## Automation in Project Management

One of the main benefits of automation in an open-source community is that contributors spend less time on repetitive tasks. Things like organizing contributions, tracking bug reports, and checking whether certain requirements have been met can be automated, giving contributors more time to focus on improving the project.

For my project, I could use GitHub Actions to perform basic checks when someone submits a pull request. GitHub Actions lets developers automate workflows and run tests when changes are submitted to a repository (GitHub, n.d.-b).

For example, an automated check could identify missing columns, duplicate entries, or formatting problems in the dataset. This would allow contributors to spend more time reviewing the actual contribution instead of manually checking every small detail.

However, automation cannot determine whether an interpretation of the data is meaningful. An automated system could count how often the Atmospheric tag appears, but it would not necessarily understand what that pattern means in relation to horror as a genre. Human involvement would still be necessary to interpret results, provide feedback, and make decisions.

This connects to the paradox of automation discussed in class, where human input can become even more important as automated systems become more efficient (Alicea, 2026). If contributors become too dependent on automation, they may lose awareness of how the data is processed or why certain errors occur.

For a small-scale project with three to five contributors, I think selective automation would be more effective than fully automating project management. Since the team is small, direct communication and coordination would already be relatively easy. Introducing too many automated systems could create unnecessary complexity and make contributors feel micromanaged.

The time spent setting up and maintaining automated systems could also outweigh the time saved, resulting in diminishing returns. Because of this, I would mainly use automation for repetitive technical tasks while keeping community management, decision-making, and communication human-driven.

## Project Roadmap

For this project, I would use the eight-week timeline that I originally developed for Reflection #3. Having a roadmap would make it easier to organize the project into smaller stages and identify what needs to be completed before moving to the next stage. This connects to the project lifecycle and scheduling concepts Watt (2014) discusses.

| Timeline | Stage | Main Objective |
| --- | --- | --- |
| Week 1 | Project Planning | Establish the goals, scope, research question, and project organization. |
| Week 2 | Data Collection | Review existing data and collect additional information through permitted methods. |
| Week 3 | Data Cleaning | Organize the dataset and address missing or duplicate information. |
| Weeks 4–5 | Data Analysis | Use Python to identify common patterns in horror game tags and descriptions. |
| Weeks 6–7 | Results and Review | Create visualizations and review the accuracy of the analysis. |
| Week 8 | Final Project | Publish the initial release, documentation, and findings. |

**Table 1.** *Eight-week project roadmap adapted from IS 340 Reflection #3.*

I would use the roadmap alongside the GitHub Project Board so contributors can see how individual tasks connect to the project's larger goals. If a certain stage takes longer than expected, the team could revise the timeline or reduce the scope instead of rushing through important tasks.

I would consider the initial release to be the minimum viable product, or MVP. It would include the reviewed code, shareable data, documentation, and the basic analysis needed for the project to be useful.

Since this is an open-source project, the eighth week would not necessarily be the end of the project. Instead, it would mark the completion of the first version. Contributors could continue suggesting improvements, fixing problems, and expanding the project afterward.

## Risks, Success Metrics, and Long-Term Sustainability

One of the main risks of this project is its dependence on Steam. Changes to the platform could affect the availability or accuracy of the data. To reduce this risk, I would document the methods used to collect the information and maintain different versions of the dataset when permitted.

Another challenge would be maintaining data quality and understanding what the dataset actually represents. Two games might share similar tags while providing very different experiences. The dataset would represent how horror games are categorized on Steam rather than provide a complete explanation of horror as a genre.

There is also a risk of scope creep. As the project grows, contributors might suggest adding more genres, platforms, reviews, or other types of gaming data. Although some of these ideas could be useful, I would evaluate them based on whether they support the project's original vision and whether the team has the resources to maintain them.

### Evaluating Success

I would evaluate the success of this project based on both dataset development and community growth. My key performance indicators would include:

- The number of games and tags included in the dataset.
- The number of missing or duplicate entries identified and resolved.
- The ability of contributors to reproduce the analysis.
- The number of useful contributions and resolved GitHub issues.
- The number of active contributors and feedback received from users.

However, I would not measure success only by the number of GitHub stars or the number of people who visit the repository. A smaller community that regularly makes valuable contributions could be more useful than a large number of people who never become involved.

### Long-Term Sustainability

Long-term sustainability would depend on whether the project can continue without relying entirely on me. If I am the only person who understands how the code works or how decisions are made, then the project could become difficult to maintain if I become unavailable.

To prevent this, I would document important processes and gradually share responsibilities with other contributors. I would also regularly review the technical stack and address maintenance issues before those become larger problems.

Financial sustainability would also be important. Since the project would initially use freely available programming and collaboration tools, I would try to keep operating costs low. However, if the project eventually requires additional storage or computing resources, the team would need to evaluate whether those expenses are necessary and how to support them.

I think one advantage of working openly is that even if the original creator stops actively working on a project, others can potentially continue developing it. Having clear documentation, appropriate licensing, and an organized repository would make that transition easier.

## Conclusion

Developing the Horror Games on Steam dataset as an open-source project would allow it to grow beyond its original purpose as a class assignment. By using GitHub, working open principles, and a structured project roadmap, the project would give contributors opportunities to improve the dataset, explore new research questions, and collaborate on its development.

Keeping the scope realistic, managing technical debt, and using automation where needed would help maintain the project without adding unnecessary complexity. The long-term goal would be to develop a reliable, accessible dataset that a community of people interested in video games and data analysis can continue to maintain and improve.

## References

Alicea, B. (2026). *IS 340: Integrative Project Management* [Course materials]. University of Illinois Urbana-Champaign. https://github.com/OREL-group/Project-Management

Fogel, K. (2023). *Producing open source software: How to run a successful free software project* (2nd ed.). https://producingoss.com/en/producingoss.html

GitHub. (n.d.-a). *About pull requests*. GitHub Docs. https://docs.github.com/en/pull-requests/get-started/about-pull-requests

GitHub. (n.d.-b). *Understanding GitHub Actions*. GitHub Docs. https://docs.github.com/en/actions/get-started/understand-github-actions

Martinez, J. (2026). *Horror games on Steam dataset* [Data set and source code]. GitHub. https://github.com/CultureAsData-UIUC/is310-spring-2026-group-2/tree/main/Semester%20Project/Javier/Final%20DataSet

Mozilla Foundation. (n.d.). *Working open basics*. Working Open Project Guide. https://mozillascience.github.io/open-science-leadership-workshop/01.2-working_open.html

Open Source Initiative. (2024, February 16). *The open source definition*. https://opensource.org/osd

Valve. (n.d.-a). *Steam subscriber agreement*. https://store.steampowered.com/agreement/

Valve. (n.d.-b). *Steam tags*. Steamworks Documentation. https://partner.steamgames.com/doc/store/tags

Watt, A. (2014). *Project management* (2nd ed.). BCcampus. https://opentextbc.ca/projectmanagement/
