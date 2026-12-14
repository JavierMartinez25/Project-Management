## Ticketing Companion: A Secured LLM-Powered Knowledgebase and TDX Companion for University of Illinois Technology Services Student Consultants
Maja Natan, Fall 2026, link to personal website.

IS 340: Integrative Project Management


### Introduction 

The University of Illinois Technology Services IT Service Desk is mainly staffed by student consultants, who take the responsibilities of looking at service tickets, finding technical problems, searching through our Knowledgebase (KB) for solutions, and giving the correct information to clients. However, finding relevant documentation in the KB can be difficult or time-consuming when problems are unfamiliar or if there is not an adequate amount of time to search through it with various keywords due to busy queues.

High volumes of tickets can delay the triage of tickets in the queue, which means clients are waiting for a response. This puts the University’s Office of the CIO’s service level agreements (SLAs) at risk of being violated due to increased triage times. Consultants may then feel obliged to “buy time” with replies rather than making meaningful progress in the ticket just to get the ticket out of queues. In addition, our customer satisfaction metrics, SLA violations, and resolution times only truly show our gaps in service when tickets are treated and reviewed consistently.

A ticketing companion is proposed and would be a secured large language model (LLM) powered TDX and Knowledgebase companion intended for use by University of Illinois Technology Services student consultants. The goal of the project is for it to help student consultants find relevant, approved solutions residing in the KB faster while still ensuring the university’s IT documentation is secure.

This project is particularly important to me personally because it helps to address a real problem I have witnessed in IT consulting at the University of Illinois by integrating artificial intelligence in a sustainable, secure way to improve workflow speeds. This project incorporates frameworks discussed in IS 340 and previously completed mappings and scoping in the course.

### Project Vision

An internal LLM would be used to turn anonymized and cleaned ticketing scenarios into search queries that are specialized to the ticket topic, with no need to access or feed the entire Knowledgebase into an LLM. Searches would be based on the permissions already established, and it would return a small set of relevant KB articles once it is prompted to assist the user. The companion would then return the top three most relevant articles, and in the future of the project, potentially cited guidance within an article.

Algorithms would be responsible for ranking the articles it believes are most relevant, but the consultant will always be the one to actually verify the article, choose what to do, and write the response for the client.

The main goal of the project is to simply find existing solutions quicker, not create new ones.

### Core Principles for Project Development

#### Principle 1: Planning

Milestone dates should be combined with continuous feedback and rapid prototyping, then rescoping as needed. The concept of agile development lets projects adapt when new information becomes available to the developers and relevant parties (Alicea, 2026; Watt 2014).

The ticketing companion would have milestone dates that establish when certain components should be completed, and the quick prototyping would let developers look at how feasible the proposed solution is in practice. Feedback from the main users, student consultants, would help find out which features are most necessary and which ones can be either removed or cut down. For example, if the query rewriting is performing exceptionally, going deep into semantic ranking could be unnecessary to aim for due to the development needed for it.

#### Principle 2: Human-Centered

The second principle is to provide suggestions based on evidence rather than decisions to make. Human judgment stays essential to the workflow. The paradox of automation discussed in IS 340 shows how human involvement becomes more important when incorporating automated systems for efficiency. Automation can reduce work, but it can also make humans less involved in the process and create issues when those systems fail (Alicea, 2026).

This is especially important in IT consulting since consultants might think that the highest-ranked article is always the correct solution, but the relevance depends on various factors that change from client to client. The companion would automate finding and searching for documentation, but the interpretation still relies on the consultant.

#### Principle 3: Participation

This principle relates to maintaining minimalist documentation and using feedback to set goals across each new version. Student consultants, as the primary users, will provide feedback about its accuracy, relevance, usability, and any errors. Developers then use this information to find ways to improve the tool, while service desk leads can evaluate if the companion is still meeting the needs of the IT Service Desk. This is especially important for keeping the project sustainable where staffing and IT aspects change constantly (Mozilla Foundation, n.d.).

### Open Canvas and Project Scope

#### Original Open Canvas

The original open canvas for this project focused on user satisfaction and ticket reviewing. Through development, the project shifted towards addressing challenges from the consulting perspective itself, where user satisfaction can subsequently increase. The open canvas started to establish the relationship between ticket progression efficiency and various satisfaction-related metrics.

#### Prioritization

The scope of this project is outlined using the MoSCoW framework, which gives categories to certain aspects of the project based on how important they are.

| Category | Requirements |
| --- | --- |
| Must Have | Internal LLM query rewriting based on anonymized tickets, authorized Knowledgebase searching, ranked source links, and human review. |
| Should Have | Short previews providing guidance from approved Knowledgebase articles, feedback from users, and performance metrics. |
| Could Have | Semantic ranking using more advanced deep learning methods, hyperlinks to related articles when viewing a Knowledgebase article, and follow-up questions when the model is unsure. |
| Won’t Have | External AI, bulk internal Knowledgebase training, model tuning with internal data, autonomous ticket changes, or unprompted interactions. |

These priorities outline the minimum functions needed for the companion and help to prevent scope creep during certain stages of development. The features that are deemed additional will be considered based on how useful they are in practice and the resources needed for it.

### Project Contributors & Beneficiaries

Clients of the IT Service Desk are the direct beneficiaries of the Ticketing Companion, as they will experience quicker responses, more accurate responses, and feel more satisfied in their experience with the IT Service Desk.

Student consultants are the primary users, as they are the ones handling Tier 1 ticketing queues and will be the ones to provide the main feedback on the relevance of suggested articles, accuracy, and errors.

IT Service Desk Team Leads would act as the proposed sponsors and help with operational authority. They would monitor service metrics before and after the integration of the tool to determine if the companion’s use can continue or even span further.

The developers and analysts of the tool should be somewhat familiar with IT ticketing, and they will build the companion, integrate a secure internal LLM, and ensure the tool is focused on permissions and security. They will also log test results and documentation, and conduct modifications after they get feedback on it.

The data and security owners would be the ones responsible for reviewing the tool and approving its integration into specific approved parts of Technology Services.

### Project Roadmap and Workflow Mapping

The refined workflow map has stayed mostly consistent with the original workflow map, showing five main milestones for the project, which include a continuous feedback loop at the end. These milestones help guide workflow and display what should be created before other components are worked on.

| Milestone | Timeline | Description |
| --- | --- | --- |
| Milestone 1: Scope | Weeks 1-2 | Define the project scope, essential functionality, and security requirements. |
| Milestone 2: Design and Build | Weeks 3-5 | Develop a mock LLM and Knowledgebase integration that generates search queries and retrieves relevant mock articles. Quick prototyping would help identify problems before integration with university systems. |
| Milestone 3: Testing | Weeks 6-7 | Conduct functional and stress testing to evaluate the companion’s accuracy, reliability, and compliance with project requirements. |
| Milestone 4: Deployment | Weeks 8-9 | Show a mock demonstration or small scale prototype. The form of deployment would depend on IT approval. |
| Milestone 5: Iteration | Week 10+ | Collect feedback, evaluate performance metrics, address bugs and technical debt, and establish goals for newer releases. |

This roadmap combined both milestones and consistent development, as it lets development revisit past stages when feedback deems it appropriate and necessary.

### Strategy and Units of Work

In IS 340, the organizational strategy framework is outlined, which shows the separation of planning a project into various levels: program, unit, and functional. These levels all connect and help to reach larger goals with smaller tasks and allocation of work (Alicea, 2026).

Looking at the program level, the main goal is to improve the quality of service by reducing the time that consultants spend finding documentation in the KB for their tickets.

The unit level mainly focuses on dividing it into aspects such as ticket context, the internal LLM, KB searching, user interface, and heavy testing.

At the functional level, the project splits into units of work that are small, which are referenced as Earth Shots. These are simple issues that have concrete resolutions that can also be a good way to bring in other contributors. For example, if the UI has issues displaying links in the size of the pop-up UI, a new contributor can easily take this issue and reach a clearly defined goal by fixing it. Moon Shots are things that are more difficult to reach, such as actually integrating the LLM’s query rewriting capability, conducting searches under authorization, adding source links, source excerpts, and more. This would be a goal that needs multiple contributors or larger allotments of time to complete.

Overall, dividing a project into smaller manageable units of work lets contributors finish their own tasks while still having a connection to the entire project goal.

### Product Workflow

The product’s workflow starts once a student consultant opens a TDX ticket and chooses to prompt the companion to get assistance with finding documentation. The internal LLM begins to develop a search query based on the ticket context after it is anonymized and censored of any PII in the ticket. The companion then shows the consultant the most relevant articles to the issue, and the consultant reviews them. If there are no matches that are scored relevant enough, the companion will be transparent about this and show no matches to prevent hallucinations or irrelevant articles. This will then direct the consultant to regular escalation to their Lead or manual searching. The tool will only direct consultants to sources; it will not take action on any tickets or send replies to clients.

Figure 1 displays an AI-generated theoretical user interface of the proposed Ticketing Companion created using ChatGPT (OpenAI, 2026).

| ![Ticketing Companion interface mock-up](./ticketing-companion.png) |
| :--: |
| <b>Figure 1.</b> AI-generated mock-up of the proposed Ticketing Companion interface using a made-up Wi-Fi (IllinoisNet) troubleshooting ticket. |

*Note.* Image generated using ChatGPT (OpenAI, 2026). This is a conceptual mock-up and is not an actual University of Illinois TDX screenshot. The generated image contains no real ticket data or real U of I TDX interface details.

### Security and Privacy Requirements

Keeping internal knowledge *internal* is a core requirement of the product. Only established Knowledgebase internal users and consultants would be allowed to use this tool. The companion has to respect the permissions and restrictions that are already set up.

Processing will all happen inside of an internal, approved environment. Things such as names, phone numbers, emails, identification numbers, ticket numbers, and other identifying or personal information are excluded before the internal LLM even begins its work. Ideally, the internal LLM would rewrite the main symptoms of a ticket into the most efficient and relevant search terms. The existing KB would give articles and links that are permitted for use, so the model does not need to be fed the entire KB. In the future, with proper security and privacy approvals met, it could use excerpts from KB articles to provide more efficient guidance to users.

For development, synthetic tickets and mock KB articles would be used. Real information would never get uploaded for testing or sent to third-party sources, such as GitHub or other AI models.

The relevant security, KB, and IT professionals would need to approve all aspects of the tool, including model usage, model hosting, access, data storage, data flow, and monitoring before the companion can begin to interact with TDX and the Knowledgebase. If the proper approval is not given, the project will not proceed to these environments.

### Development Environment & Documentation

The project would use a private GitHub repository for the source code and its version history, given that the University approves the usage of this method. GitHub Issues would be used to assign tasks to individuals or teams, write logs of possible technical debt, track bugs, and track milestones. Developers would use different branches and pull requests to see the changes before merging.

Microsoft Teams would be the primary source of communication, as this is an established tool in use by Technology Services.

The project would have lean documentation, ensuring that enough information is provided for new collaborators, established collaborators, and overall teamwork flow without making it overly bulky for users to refer to. The project would internally store a README, data flow description or diagram, rules for access, testing reports, changelog, and a basic guide for the tool. Potentially, these could be stored in U of I Box if appropriate security measures and approvals are met.

### Testing

The baseline for testing would be comparing normal manual KB searching against companion-assisted searching with similarly paired ticketing situations. The tests would evaluate the relevance of articles shown, no-match behavior, link validity, access permissions, and excluding all sensitive data. During further testing, consultants would rate the usability and relevance of the output from the companion.

A pilot would first need to get approved and then be limited to one queue as well as a predetermined scope of the Knowledgebase. This can show developers and leads the impact of the companion and determine if it is adding value to the service provided before broadening the scope.

### Metrics and Success Criteria

| Metric | Description & Success |
| --- | --- |
| Search time | Measure the median time required to find a relevant Knowledgebase article and compare manual searching with companion-assisted searching. Success: at least a 25% reduction. |
| Article relevance | Divide the number of reviewed queries with a useful article in the top three recommendations by the total number of reviewed queries. Success: at least 80% relevance. |
| Source validity | Verify that displayed links exist and support the suggested guidance for the ticket. Success: 100% valid citations. |
| Unauthorized disclosures | Success: zero unauthorized disclosures during testing and operation. |
| SLA violation rate | Divide the number of tickets breaching an applicable SLA by the total number of tickets subject to that SLA. |
| Resolution time | Measure the median time from ticket opening to resolution, comparing similar ticket types. |
| Customer satisfaction | Positive survey responses increase after implementation, log sample size and ticket mix. |

During each pilot study, SLA violations, customer satisfaction, and resolution time would be tracked to then be used to determine the performance of the tool. Factors such as incidents, ticket complexity, and overall volume would need to be considered when analyzing performance. The metrics listed are proposed criteria for success and will be subject to change during testing.

### Risk Management and Technical Debt

#### Planning for Failure

A potential failure of the tool is guiding consultants in the incorrect way if it chooses an article that is irrelevant to a ticket. To combat this, the companion should have guardrails in place to avoid recommending articles when it is not confident in the evidence being sufficient. In addition, adaptation has to be considered in the environment of intended use. A consultant might not choose to use the companion if it is not easy to integrate into their regular workflow or if the suggestions are not consistently accurate. To address this, feedback will be integrated into the process of development to ensure that the tool gets positive feedback from the intended users, who are student consultants. Without active users, it will be difficult to identify smaller issues in the everyday usage of the tool.

#### Technical Debt

Technical debt occurs when short-term shortcuts in development create additional work and maintenance costs later along the lifespan of the project (Alicea, 2026). This is something that needs to be addressed in every single project, and while taking shortcuts cannot always be avoided, addressing potential technical debt and prioritizing fixes over time can be ideal for projects while ensuring it can still develop over a reasonable timeline.

One example of potential technical debt in the ticketing companion would be the utilization of inflexible, hard-coded TDX read-only fields. If the companion is only instructed to look at a very specific place for information, and the user interface or software slightly changes that field, the tool could effectively lose the ability to read that same information even though it is still extremely visible for a regular user. To prevent technical debt from a feature like this, developers can work to keep the integration and reading capabilities of the tool very flexible, documenting all of the decisions they made in the development, and testing it heavily before release. For example, testing it on different views, such as fullscreen, half-screen, or pop-out, could expose where it struggles. If the flexibility is not plausible within the timeline, the issue can be tracked in GitHub issues, with a scheduled time in the future to work on upgrading the feature to maintain the project’s capabilities throughout updates.

However, critical issues such as security or privacy concerns will not be omitted to reach a certain milestone or release deadline. Technical debt that falls outside of this could be addressed later on in the feedback loop portion of the project.

### Project Lifecycle and Sustainability

#### Feature Lifecycle

Ensuring that the companion maintains its usability value after the initial release would require evaluating changing article relevance, any broken links, permission changes, and overall model updates due to the nature of evolving IT policies and procedures. Stress tests would be conducted with every new version before its release to ensure that critical and minute issues can be identified prior to its release.

The simplicity cycle of projects shows that adding complexity to a product does not always improve the functionality of a tool (Alicea, 2026). By evaluating the actual meaningfulness of a potential feature or change, unnecessary features can either become simplified or fully omitted. Especially on smaller projects, developer time can then instead be allocated to either improving current systems or fixing issues.

#### People and Ownership

A maintainer would need to be approved and assigned by Technology Services to continue the management of the project. Consultants will still be able to continue providing data about the companion’s performance, gaps, and overall feedback

A Technology Services-approved maintainer would need to be assigned. Consultants would continue reporting performance gaps and contributing feedback as the main users of the tool. Since consultants will change over time due to graduation, job changes, etc., perspectives on the tool will be dynamic. With new hires, ease of use can be analyzed separately as well to see how it helps new consultants feel familiarized with IT Service Desk situations.

This division of work establishes how different individual contributors can complete smaller portions of a bigger project over a period of time by separating tasks into manageable contributions that get assigned. This is especially relevant here since the IT Service Desk Tier 1 consultants are all students, meaning that turnover is quite quick among consultants. In addition, certain consultants may opt to work towards promotion to Team Lead, giving them a different role in the lifespan of the ticketing companion. Having a thoroughly maintained documentation of the project and division of labor into smaller issues can create opportunities for future contributors to assist in maintaining the tool.

### Resources & Funding

Relevant resources such as internal computing, development timelines, security reviews, and maintenance would need to be allocated as deemed appropriate for the scope of the project. The first mock prototype of the tool would show the concept of the tool and allow for the appropriate parties to evaluate its performance, adherence to both privacy and security standards, and encourage commitment to this tool as a resource that is feasible for use in the organization. Non-sensitive performance results would be shared in the mock prototype to enhance the reputation of the tool and further encourage support for the tool’s long-term sustainability.

The proposed value of the project would be measured through the improvements in the IT Service Desk’s service quality and consultant KB search efficiency rather than trying to push commercialization of the project.

### Conclusion

The Ticketing Companion proposed shows how integrative project management principles can be applied to a real problem within the University’s IT consulting. The Open Canvas began the original project idea and began the process of refining the scope of the project; MoSCoW prioritization established a concrete scope of work, and the workflow mapping provided a real example of how development can be organized over time through managed and divided contributions.

Success for this product would deliver a read-only LLM-powered companion that seamlessly finds authorized Knowledgebase solutions for the ticket that is being viewed after being prompted for assistance. Student consultants and Team Leads would be the primary groups to validate the usability and efficiency of the product. The success outcomes outlined included lower search times, accurate article matches, and quicker ticket resolution times. With this assistant, there would also be fewer instances of consultants attempting to “buy time” when the answer is difficult to find within the Knowledgebase.

The next steps for the project include establishing an internal model, getting approval for the model, creating appropriate TDX and Knowledgebase user interfaces, and finding security and privacy reviewers.

The Ticketing Companion intends to improve the access that consultants have to the existing knowledge in the University’s Knowledgebase rather than replacing the expertise of IT Service Desk Tier 1 student consultants. Combining project planning, human-centered automation, participation, and workflow management, the project’s core goal is to improve the quality and efficiency of Tier 1 IT consulting at the University of Illinois IT Service Desk.

### References

Alicea, B. (2026). IS 340: Integrative Project Management. University of Illinois Urbana-Champaign. https://github.com/OREL-group/Project-Management

OpenAI. (2026). ChatGPT [Used to create the Ticketing Companion interface mock-up in Figure 1]. https://chatgpt.com/

Watt, A. (2014, August 14). Book title: Project management – 2nd edition. Project Management - 2nd Edition. https://opentextbc.ca/projectmanagement/

Working Open textbook. (n.d.) Mozilla Foundation. http://mozillascience.github.io/open-science-leadership-workshop/01.2-working_open.html