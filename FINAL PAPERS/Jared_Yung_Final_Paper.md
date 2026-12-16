## CareerLens: An Open-Source Job-Search and Career Analytics Dashboard

Jared Yung, Fall 2026

### Introduction

Searching for internships and entry-level jobs often requires students to move between several websites and manually compare opportunities. Job postings can present information inconsistently, especially when describing locations, experience requirements, and compensation. Some listings include salary ranges, while others leave compensation unspecified. These differences make it difficult for applicants to organize their searches and identify opportunities that match their goals.

CareerLens is a proposed open-source job-search dashboard designed to simplify this process. The platform would collect job postings from authorized data sources, organize them into a consistent format, and display them through an interactive interface. Users could filter opportunities by location and salary while accessing links to the original listings. The first version would focus on reliable data collection and basic filtering, with additional features introduced as the project develops.

Building this platform would involve more than selecting tools and writing code. Its sustainability would depend on clear responsibilities, useful documentation, and a community willing to maintain it. This proposal explains how CareerLens would combine those project management practices with a manageable technical design.

### Purpose and Vision

CareerLens would help students and recent graduates compare employment opportunities without repeatedly searching the same websites or maintaining separate spreadsheets. Its main purpose would be to make important information easier to locate and interpret. Missing information would remain clearly identified rather than being replaced with unsupported estimates.

The long-term vision would be a community-maintained platform that users could adapt to different career interests. Contributors could suggest additional data sources, improve data cleaning, or develop features for particular industries. Expansion would depend on user feedback and available maintenance capacity. The project would prioritize a dependable foundation before introducing more complicated features such as personalized recommendations.

### Target Audience

The primary audience would be college students and recent graduates looking for internships and entry-level positions. These users may have limited time to search and may be unfamiliar with the different titles employers use for similar work. CareerLens would help them compare opportunities by presenting key information in a consistent format.

Secondary audiences could include career advisers and student organizations that support professional development. They could use the dashboard to explore available opportunities and identify common information gaps. However, any summaries would describe the collected postings rather than represent the entire labor market. The platform’s coverage would depend on its selected sources and collection methods.

### Core Features and User Experience

The initial version of CareerLens would display job titles, companies, locations, salary information, and links to original postings. Users would be able to filter opportunities by location and minimum salary. Listings without compensation information would display “Salary not provided,” and users could choose whether to include those listings in their results.

The platform would also check for duplicate records and display when information was last collected. These features would help users understand the quality and freshness of the data. Because a stored posting might no longer be accepting applications, users would follow the original link to confirm availability before applying.

The interface would emphasize readable text and clearly labeled controls. Salary information would distinguish hourly and annual compensation when those details are available. The dashboard would avoid presenting those amounts as directly comparable without a documented conversion method. Early usability testing would examine whether users can find relevant opportunities and understand incomplete information.

### Technology Stack

CareerLens would use Python for data collection and cleaning, PostgreSQL for storage, and Streamlit for the dashboard. This stack would keep the number of major components relatively small while supporting the project’s initial requirements. Each tool would have a specific responsibility, making it easier to maintain or replace individual components.

Python scripts would request postings from an authorized API and extract the fields needed by the dashboard. Cleaning functions would standardize field names, preserve missing values, and check required identifiers. Collection failures would be logged so maintainers could distinguish an unsuccessful request from a successful search that returned no matching jobs.

PostgreSQL would store structured records and support the dashboard’s queries. Each posting would retain its source and source-specific identifier to help prevent repeated collection from creating duplicates. Streamlit would provide the initial interface, allowing contributors to build the dashboard while keeping most application logic in Python.

The repository would separate collection scripts, cleaning functions, database operations, and interface code. Setup instructions would explain how these components work together. This organization would make it easier for contributors to understand the project and test changes without modifying unrelated parts of the application.

### Open-Source Project Management

CareerLens would publish its application code in a public GitHub repository under a proposed MIT license. Open-source licensing establishes permission for others to use, modify, and distribute software. A publicly visible repository alone does not provide those permissions (GitHub, n.d.). The project’s code license would remain separate from the conditions governing external job data.

The repository would include a README describing the project’s purpose and setup process, a contribution guide, and a code of conduct. The contribution guide would explain how to report a problem, propose a feature, and submit a pull request. Clear documentation would reduce confusion and help new contributors participate without relying entirely on direct assistance.

Contributors would develop changes on separate branches and submit pull requests for review. A maintainer would check whether each change addresses its linked issue, includes appropriate verification, and updates documentation when necessary. Larger changes would require discussion before implementation to avoid spending time on features outside the project’s agreed scope.

Initially, the project lead would coordinate releases and maintain the roadmap. As participation increased, experienced contributors could take responsibility for individual components. Important decisions would remain documented in issues or discussions so that project knowledge would not depend on private conversations.

### Issue Management and Scope Control

A GitHub project board would organize tasks into Todo, On Hold, In Progress, Urgent, Future, and Done. Each issue would identify a specific task, an owner, and clear completion criteria. Labels such as `bug`, `enhancement`, and `documentation` would describe the type of work, while the board status would indicate its progress.

For example, adding location and salary filters would begin in Todo. Integrating another API could remain On Hold until the original collection process works reliably. A failure that prevents the application from processing postings could receive Urgent status. Personalized recommendations would remain in Future until the project has enough reliable data and development capacity.

The team would revise issue scope when necessary. If a task becomes too large, maintainers would divide it into smaller issues. If a proposed feature depends on unavailable data or an expensive service, the team could narrow its requirements or postpone it. This approach would help prevent scope creep while keeping useful ideas available for later development.

### Managing Initial Technical Debt

CareerLens would incur some technical debt from its first implementation. A scheduled collection script and a basic dashboard would meet early requirements, but they would not address every future reliability or usability need. The database structure would also reflect assumptions about the first data source that might require revision later.

The strategy would be to accept limited, documented shortcuts while avoiding unnecessary complexity. For example, the initial version could support one API and one search configuration. This would reduce development work, but the limitation would remain visible in the backlog. Separating source-specific collection code from shared cleaning functions would make future expansion easier.

Code reviews and tests for important behavior would help reduce avoidable debt. Relevant checks would include handling missing salaries, preserving source identifiers, and preventing duplicate records. Maintainers would give technical debt issues owners and review them alongside feature requests. This would keep maintenance from becoming an indefinite responsibility that nobody addresses.

### Technical Debt Over Five Years

Over a five-year period, external API changes could create substantial maintenance work. A provider might change its authentication process, response format, pricing, or access conditions. These changes could require revisions to collection scripts or migration to another source. Keeping provider-specific code separate would reduce the number of components affected.

Dependency updates would create additional work. New versions of Python libraries or dashboard tools could change existing behavior. The team would need to review updates, run checks, and revise documentation before deployment. Repeatedly postponing updates could make eventual migration harder because several compatibility problems would need to be addressed together.

Growth could also expose limitations in the original design. Larger datasets might require better database indexes or more efficient queries. More users could increase hosting costs and place pressure on the dashboard. If future interface requirements exceeded the initial implementation’s capabilities, the team might need a separate frontend and backend. That change would require development time and testing.

Organizational practices could create debt as well. Contributors might skip documentation or leave temporary fixes in place under deadline pressure. Staff turnover could make those decisions harder to understand. Regular maintenance reviews and documented decisions would help the project respond before these problems significantly slow development.

### Development Plan and Timeline

The proposed initial development period would last six weeks. During the first week, the team would define the intended audience, select the initial data source, and establish the minimum requirements. Contributors would also set up the repository and create issues. The milestone would be an agreed project scope with assigned responsibilities.

Weeks two and three would focus on data collection and storage. Contributors would retrieve sample postings, handle missing fields, check for duplicates, and load cleaned records into PostgreSQL. This phase would be complete when sample records could move through the collection process and be retrieved from the database successfully.

During week four, the team would build the Streamlit dashboard and connect it to the stored data. The milestone would be a working prototype with location and salary filters. Week five would focus on testing and feedback from a small group of students. Problems would become GitHub issues, and contributors would return to earlier development tasks when corrections were necessary.

Week six would focus on resolving critical issues, completing setup documentation, and preparing the first stable release. Features that were not necessary for the initial release would remain in the backlog. Brief weekly meetings would address blockers and decisions, while routine progress updates would remain on the project board.

### Testing and Release Management

Testing would cover the full process from an API response to a displayed posting. The team would check how the application handles missing fields, repeated records, unsuccessful requests, and filters that return no results. A sample of dashboard records would be compared with source responses to confirm that processing preserves their meaning.

Automated checks would run on proposed changes where practical. User testing would address questions that automated checks cannot answer, such as whether filter labels are understandable. Reported problems would include enough detail for another contributor to reproduce them.

CareerLens would use semantic versioning for its documented public interfaces. Under this system, incompatible API changes increase the major version, compatible additions increase the minor version, and compatible bug fixes increase the patch version (Preston-Werner, n.d.). Early development releases would remain below version 1.0.0. The first stable release would establish the interfaces the project intends to support, and release notes would explain significant changes.

### Community Building and Contributor Engagement

CareerLens would initially seek feedback from students interested in career development and data science. Demonstrations through student organizations could help determine whether the dashboard addresses a useful problem. Outreach would invite specific contributions, such as testing filters, reporting inaccurate information, or improving setup instructions.

New contributors would receive small, clearly described issues. Updating documentation or adding a test for missing salary values could provide a manageable introduction. Maintainers would answer questions and explain review decisions so that contributors could learn from the process. GitHub’s open-source guidance recognizes that responding to issues and reviewing contributions are important parts of project maintenance (GitHub, n.d.).

Community discussions would help identify priorities, but every suggestion would not automatically become a feature. Maintainers would consider its usefulness, development cost, and maintenance requirements. Contributors would receive explanations when proposals were postponed or declined, helping keep decision-making transparent.

### Contributor Roles and Incentives

The project would need contributors responsible for data collection, database maintenance, interface development, and documentation. One person could initially fill several roles, but responsibilities would remain explicit. A maintainer would coordinate releases and help ensure that essential tasks have coverage.

Contributors could gain recognition through release notes and a contributor list. They would also develop practical experience with APIs, databases, code review, and collaborative planning. Documentation writers and testers would receive recognition alongside developers because their work would directly affect the platform’s usability.

As participation increased, experienced contributors could mentor newcomers and share maintenance responsibilities. The project would avoid promising financial compensation without an established funding source. Its initial incentives would center on learning, recognition, and contributing to a useful public project.

### Sustainability and Evaluation

CareerLens would require a realistic operating budget and shared maintenance knowledge. The initial deployment would use limited resources, with API and hosting costs reviewed as usage changed. If expenses exceeded available support, the team could reduce update frequency or narrow coverage while evaluating alternatives.

Evaluation would consider both user value and maintenance effort. Useful measures would include successful collection rates, duplicate records, and how easily testers complete a search task. The team would also examine whether contributors can follow setup instructions and receive useful responses to questions.

Periodic reviews would determine whether the project should expand, improve existing features, or reduce its scope. A growing feature list would have limited value if the platform became unreliable. The goal would be to maintain a useful service at a level the community could reasonably support.

### Conclusion

CareerLens proposes an open-source dashboard that helps students and recent graduates compare job opportunities. Its initial version would emphasize reliable collection, clear presentation, and useful location and salary filters. Future improvements would depend on user feedback and the team’s ability to maintain them.

The project’s management plan connects technical choices with collaborative development. Defined issues, documented responsibilities, and a six-week schedule would guide the first release. Continued attention to technical debt and contributor onboarding would support the project as its requirements changed. Its long-term value would depend on keeping both the information and the development process dependable.

### References

GitHub. (n.d.). *Starting an open source project*. Open Source Guides. https://opensource.guide/starting-a-project/

Preston-Werner, T. (n.d.). *Semantic versioning 2.0.0*. https://semver.org/
