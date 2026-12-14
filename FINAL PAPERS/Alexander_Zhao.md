# AI in Hiring and Job Platforms: Developing an Open and Sustainable Educational Guide

Alexander Zhao, Fall 2026, https://github.com/Aphorism-Z

## Introduction

Artificial intelligence has become increasingly integrated into modern hiring processes, influencing how job opportunities are advertised, how applicants are evaluated, and how employers make recruitment decisions. Many companies use automated systems to screen resumes, rank candidates, and evaluate online assessments or video interviews. Although these technologies are intended to improve efficiency and reduce recruitment costs, they also introduce concerns regarding algorithmic bias and equal access to employment opportunities. For many job-seekers, understanding how these systems operate remains a significant challenge.

This project proposes the development of an openly accessible educational guide that helps job-seekers better understand the role of AI in hiring and digital job platforms. The proposed guide would combine academic research and real-world examples to make complex information more accessible to a general audience.

However, developing such a resource involves more than simply collecting information and designing a report. It requires appropriate technological choices and strategies for long-term maintenance. This paper explores how three major principles discussed in IS 340—working open, community building, and automation—could be applied to the development and management of this project. It also examines the proposed workflow, potential technical debt, practical challenges, and opportunities for future development.

## Project Motivation and Background

My motivation for this project comes partly from my personal experience as a college student searching for internships and employment opportunities. During the job application process, applicants often receive rejection emails without detailed explanations of how their applications were evaluated. In some situations, applicants may not even be aware that automated systems were involved in the decision-making process. This lack of transparency can make it difficult for individuals to understand their experiences and identify potential areas for improvement.

Existing research has also raised concerns about the fairness of AI-driven hiring systems. For example, Amazon previously developed an experimental AI recruiting tool that reproduced gender biases present in historical hiring data (Dastin, 2018). Schellmann (2024) further examines how algorithmic systems influence recruitment and access to employment opportunities. These examples demonstrate that AI does not necessarily eliminate human bias and may instead reproduce existing inequalities through automated processes.

Although information about these issues is available through academic publications, it is often distributed across different sources and presented in ways that may be difficult for individuals without technical backgrounds to understand. Therefore, I believe there is value in organizing this information into a centralized and accessible educational resource.

Rather than attempting to directly eliminate algorithmic discrimination or develop an alternative hiring system, this project focuses on improving public awareness. By helping applicants understand both the capabilities and limitations of AI hiring tools, the proposed guide could support more informed decisions while encouraging broader discussions about fairness and transparency in recruitment.

## Project Vision and Scope

The vision of this project is to develop an openly accessible, research-based educational guide that improves job-seekers' understanding of AI-driven hiring processes and the potential challenges associated with them. The project aims to establish a reliable informational resource that can be continuously improved through community participation, transparent development, and sustainable maintenance practices.

The initial product would take the form of a visually organized digital report designed using Canva. Its content would primarily be divided into three areas:

- The role of AI and digital platforms in modern hiring, including automated resume screening, candidate ranking, and job advertisement recommendations.
- Challenges and inequalities associated with AI hiring systems, including algorithmic bias and barriers experienced by disadvantaged applicants.
- Existing protections, potential solutions, and practical strategies that job-seekers could use when navigating AI-driven recruitment processes.

The primary audience would include college students and other individuals seeking employment. Potential contributors could include researchers and career advisors.

To maintain a realistic project scope, the initial development would prioritize producing a credible and understandable educational guide rather than creating a complex software application. Additional features, such as an interactive website and more advanced automated maintenance systems, could be considered in later development cycles.

This approach reflects the importance of defining project scope and prioritizing tasks discussed in IS 340. By establishing a manageable initial objective, the project could deliver meaningful value without introducing unnecessary complexity. The initial report would serve as a foundation for future development rather than representing the final limit of the project's potential.

## Working Open

Working open is one of the fundamental principles introduced at the beginning of IS 340. An important idea behind this principle is that a project should not necessarily be developed in isolation and only become accessible to the public after its completion. Instead, people outside the original project team should have opportunities to observe and participate in its development. This principle is particularly relevant to my project because its purpose is to make information about AI hiring more accessible to the public.

Although the proposed guide would be designed using Canva, the development process could be managed through a public GitHub repository. The written content and research sources could be stored separately from the visual report, allowing contributors to examine the information without having to directly edit the Canva document. GitHub's version control system would also make it possible to track changes over time. If a contributor identifies an inaccurate statement or discovers a more recent study, they could open an issue explaining why a particular section needs to be revised.

Another relevant concept is the Open Canvas framework developed by Mozilla. The Open Canvas helps project managers consider community development and resource requirements alongside their product goals (Mozilla, n.d.). In my previous assignment, I identified a close relationship between the users and potential contributors of this project. Someone who initially reads the guide may later discover an issue with its content and become a contributor by providing feedback.

However, working open does not mean that every proposed change should be accepted. Since the guide discusses issues that could influence people's employment decisions, maintaining the credibility of its content is especially important. Contributions would therefore need to undergo a review process before being incorporated into the published report.

Ultimately, adopting an open approach would allow the project to benefit from knowledge beyond that of its original authors. It would also reflect the transparency that the project itself advocates for in AI-driven hiring systems.

## Community Building

Although working open creates opportunities for public participation, making a project accessible does not necessarily mean that people will actively contribute to it. Building a community requires an additional effort from the project manager. For my project, I would initially focus on reaching college students who are actively searching for employment, since they are more likely to relate to the issues discussed in the guide.

One concept that is particularly relevant to this project is the 90-9-1 Rule introduced by Nielsen (2006). According to this rule, approximately 90% of users in an online community tend to observe without actively contributing, while 9% contribute occasionally and only 1% account for most contributions. This suggests that it would be unrealistic to expect every reader of the guide to participate in its development. Instead, the project should accommodate different levels of community involvement.

For example, readers could initially participate by completing a short feedback questionnaire about their experiences with AI-driven hiring. This would provide a relatively easy way to contribute without requiring technical knowledge or familiarity with GitHub. Individuals who become more interested in the project could gradually take on greater responsibilities, such as researching a particular hiring technology or reviewing an existing section of the guide.

Another important aspect of community building is establishing trust between project managers and contributors. If users spend time providing feedback but never receive a response, they may eventually lose interest in the project. To address this issue, I would acknowledge meaningful contributions and explain how feedback influences subsequent revisions.

In the long term, an active community could also reduce the project's dependence on its original authors. Since AI hiring technologies continue to evolve, maintaining the guide individually may become increasingly difficult. Encouraging community members to participate in its maintenance could help the project remain relevant even after the original contributors move on to other responsibilities.

## Automation

As the project grows, maintaining the educational guide may require a considerable amount of manual work. Since AI hiring technologies are constantly evolving, information that is accurate at the time of publication may become outdated within a few years. Automation could help address this problem by reducing the amount of time contributors spend on repetitive maintenance tasks.

One possible application of automation would be checking the availability of external references. As the guide would rely heavily on online resources, manually checking every reference could become increasingly time-consuming. A simple Python script could periodically identify broken links and notify project maintainers when a source becomes unavailable. GitHub Actions could be used to execute this process automatically, allowing contributors to spend more time conducting research and improving the actual content of the guide.

However, not every aspect of the project would benefit from automation. Bainbridge (1983) introduces an interesting concept known as the paradox of automation, which suggests that human involvement can become even more critical as automated systems become more efficient. In the context of my project, an automated system may successfully determine whether a reference is accessible, but it cannot reliably determine whether the information provided by that reference remains accurate or relevant. Human judgment would still be necessary when evaluating research findings.

Another consideration is the cost of implementing automation itself. As discussed by Settle (2021), organizations may underestimate the learning curve and maintenance costs associated with automated processes. Since the initial product would be a relatively small educational report, developing a complicated automation system from the beginning would likely create unnecessary technical debt. I would therefore introduce automation gradually as the project expands and specific maintenance tasks become more demanding.

Considering that the project itself discusses the limitations of automated decision-making, I believe its development process should reflect a similar understanding of automation. Technology should support the work of human contributors rather than replace their responsibility for the quality of the published information.

## Project Roadmap and Workflow

To keep the initial development of the project manageable, I designed a six-week roadmap in a previous assignment. As shown in Figure 1, the roadmap divides the development process into smaller tasks and establishes an approximate timeline for each of them. Rather than attempting to complete the entire report at once, this approach allows contributors to focus on specific objectives at different stages of the project.

![Six-week project roadmap showing eight planned tasks](Alexander_Zhao_roadmap.png)

**Figure 1.** *Proposed six-week project roadmap for the AI hiring educational guide.*

An important consideration when designing this workflow is the relationship between different tasks. For example, the visual design of the report should primarily take place after the main research findings have been organized. Starting the design process too early could result in unnecessary revisions if the content changes significantly. However, some tasks could overlap to improve efficiency, such as collecting additional research sources while drafting the report.

This approach relates to the concept of momentum-seeking, which emphasizes breaking larger projects into manageable tasks and achieving tangible progress through smaller accomplishments. Completing individual sections of the guide would allow contributors to observe their progress and identify potential problems before the entire report is finished.

The six-week roadmap would represent only the initial development cycle. After publication, feedback from readers could be used to identify tasks for subsequent development cycles. The project would therefore continue to evolve rather than ending with the completion of its first report.

## Technical Debt and Practical Challenges

Technical debt refers to the additional work that may be required in the future as a result of choosing a simpler or more convenient solution during development. Technical debt can accumulate over time if it is not properly addressed, making it increasingly difficult to resolve. Although my project does not involve extensive software development, the choice of tools would still introduce some initial technical debt.

As mentioned in my previous technical debt assignment, Canva would be a suitable tool for the initial development of the guide because it allows contributors to create visually appealing reports without extensive technical knowledge. However, maintaining a large report through Canva could become increasingly difficult as the amount of content grows. For example, adding a new section might require contributors to manually adjust the layout of several existing pages. To minimize this problem, I would adopt a relatively simple and consistent design from the beginning.

Over a five-year period, dependence on Canva could become another source of technical debt. The platform may change its pricing structure or discontinue certain features that the project relies on. If Canva becomes unsuitable for the project, migrating to another platform could require considerable effort. One possible solution would be to maintain the original written content in Markdown files on GitHub. This would allow the project to retain its content independently of the platform used for visual presentation.

Another practical challenge would be maintaining the accuracy of the information. As AI hiring technologies evolve, some of the original research findings may become less relevant. Without regular maintenance, outdated information could gradually undermine the credibility of the guide. I would therefore treat content maintenance as an ongoing responsibility rather than postponing it until major revisions become necessary.

I believe that accepting a manageable amount of initial technical debt is more realistic than attempting to eliminate it entirely. The priority should be to prevent short-term development decisions from becoming significant obstacles to the project's future growth.

## Conclusion

Through planning this project, I have developed a better understanding of how project management principles can be applied beyond traditional software development. Although the proposed product is an educational guide about AI in hiring, its development involves many of the challenges discussed throughout IS 340.

Working open would allow the project to benefit from contributions beyond its original authors, while community building would help sustain public involvement over time. Automation could further support the project by reducing unnecessary manual work. However, the effectiveness of these approaches would depend on how they are implemented according to the project's actual needs.

One of the most important lessons I have learned from this course is that completing a product does not necessarily mean completing a project. A successful project should also consider what happens after its initial release. For my proposed guide, its long-term value would depend on whether it remains accurate and useful to job-seekers as hiring technologies continue to evolve. I hope that applying the principles discussed in this paper would help transform a relatively simple educational report into a sustainable resource that contributes to public understanding of AI-driven hiring.

## References

Bainbridge, L. (1983). Ironies of automation. *Automatica, 19*(6), 775–779. https://doi.org/10.1016/0005-1098(83)90046-8

Dastin, J. (2018, October 10). Amazon scraps secret AI recruiting tool that showed bias against women. *Reuters*.

Mozilla. (n.d.). *Develop an open project strategy with Open Canvas*. https://mozilla.github.io/open-leadership-training-series/articles/opening-your-project/develop-an-open-project-strategy-with-open-canvas/

Nielsen, J. (2006, October 8). *Participation inequality: The 90-9-1 rule for social features*. Nielsen Norman Group. https://www.nngroup.com/articles/participation-inequality/

Schellmann, H. (2024). *The algorithm: How AI decides who gets hired, monitored, promoted, and fired—and why we need to fight back now*. Hachette Books.

Settle, M. (2021, March 2). The seven deadly sins of automation mismanagement. *Forbes*. https://www.forbes.com/sites/marksettle/2021/03/02/the-seven-deadly-sins-of-automation-mismanagement/
