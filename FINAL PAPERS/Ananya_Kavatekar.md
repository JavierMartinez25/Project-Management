# Developing Healthcare Software through Project Management Principles

Ananya Kavatekar, Fall 2026, [LinkedIn](https://www.linkedin.com/in/ananya-kavatekar/)

## Abstract

Healthcare professionals across the United States spend considerable time within and outside the clinical setting completing clinical documentation and coding required for medical insurance billing. This added administrative burden on top of their already stressful clinical duties to patients contributes to burnout and increased human errors in submitted insurance claims which contributes to claim denials and frustration for both physicians and their patients. InvoGenix is an AI-powered healthcare software tool that is designed to reduce this strain on clinicians by automatically extracting medically relevant terminology from patient and physician interaction to structured clinical notes and ICD-10 (International Classification of Diseases, 10th Revision) code sets for billing.

This paper overviews InvoGenix as a real-world case study of my work managing an AI software project designed for a stringent regulatory environment that is healthcare.

This paper explores InvoGenix through three project management principles that were taught during class: documentation and communication, version control and working open, and community building through stakeholder engagement.

It also overviews the technical debt of the project and explores RAF Lens, an ad hoc tool developed alongside the core product, to showcase how new software tool additions can be scoped, developed, reviewed, and integrated responsibly.

## 1. Introduction

Clinical documentation is a critical part of the healthcare lifecycle between diagnosing and treating patients. This documentation is simply the notes taken on patients including through details on the physician's assessment of the patient's conditions / complaints, medical assessments conducted, the results of those evaluations, and ultimately the care plan prescribed for the patient. What is not so simple for physicians is balancing the actual clinical part of assessing and treating their patients while also handling administrative tasks mainly built for insurance billing.

Research conducted on these competing clinical and administrative tasks showcases that it is contributing to significant issues. Murad et al. (2024) conducted a systematic review of over 100 articles on the healthcare documentation burden. They identified that time spent recording clinical notes, building billing code sets, overtime due to administrative tasks, and workflow fragmentation was a source of serious tension of clinicians consistently. The research showcases how documentation and ICD-10 coding impact a multitude of aspects of a physician's experience in practice.

For this reason, InvoGenix was developed to address this administrative burden, particularly for under-resourced medical practices that do not have access to advanced features through their minority electronic health record systems and fewer staff for managing administrative tasks unlike larger hospitals that have dedicated scribing and coding staff.

Developing this healthcare software, however, presents many challenges beyond the sheer implementation of the technical specifications. The team has to coordinate development with a thorough understanding of physician and electronic health record system interaction. A step that is difficult to take as electronic health record system views and system design is kept incredibly classified by the companies that host them, contributing to a developer having to work on reverse engineering the types of endpoints and interactions needed to integrate to the system from simple conversations. Further, when it comes to the features of the tool itself, clinical practice includes a wide range of specialties and therefore documentation tasks, this contributes to a significant task in cohorting user interviews and analyzing the generalizability of the needs and feedback presented by those from differing specialties. Lastly, unlike many consumer software tools that handle a low amount of personal data, this type of tool works with highly Protected Health Information (PHI) that has steep punitive clauses for both accidental and intentional misuse or disclosure. For this reason, the evaluation of the tool's safety and reliability from failure or unexpected behavior is integral and burdensome on development.

These challenges that were mentioned are what makes thorough project management an essential part of the organization’s development. This paper explores how three principles related to collaborative and open project management can and are applied to InvoGenix. These principles include documentation and communication, version control and working open, and community-building through stakeholder engagement. This paper also analyzes the technical debt of the tool.

## 2. Project Description and Vision

InvoGenix is an AI assistant designed to automate clinical documentation and medical coding. This is the intended workflow for the tool during a patient and physician encounter. First the physician opens the InvoGenix application on their workstation (laptop) which resides in the visitation room. Then they start the transcription when the patient and physician interaction begins. The tool will then transcribe the interaction live attributing the speech of the various entities in the room (to ensure that patient self-diagnoses are not weighted heavily against a physician's assessment), extract all medically relevant context, and finally at the end of the interaction generate a clinical note that is customized to the physician's personal preferences.

It also matches the medical context against the most appropriate specialized medical codes that are related to the visitation. The notes and codes are presented side by side for the physician to review. They can make edits directly into the note and send feedback to the tool for future customization improvement and the physician can select the ICD-10 codes that they believe align with the visitation on the right. Together these materials can then be exported into the electronic health record system by the physician.

The goal is not to replace clinical judgment from practitioners, it's to reduce repetitive administrative work that cuts into the time to actually diagnose and treat patients.

One thing to note is that an accurate transcript does not automatically equate to a useful note and a well-written note does not automatically equate to appropriate coding because these matters depend on adequate and thorough medical context in the conversation itself. Which is why metrics of success for the tool need to combine quantitative and qualitative measures.

The product serves several stakeholder groups. Physicians prioritize accuracy and readability of the notes so they have adequate context on the patient in their next visitation whether it is with them or someone else. The clinic’s admin prioritizes accurate and thorough medical billing coding as they want to establish the financial stability and operation of the practice. And the technological team at the practice prioritize the tool's safety above all else operational as it needs to ensure it does not impede on all current EHR operations and ensures there are no leakages in personal information on patients inside and outside of visitations.

For this reason, the start and end of every iteration of developing this tool involves interviews with each of these stakeholders to ensure that the tool aligns with their needs and strict requirements. Engineering is coordinated around these interviews.

The course introduces project awareness through purpose, outcomes, and process (P-O-P). For InvoGenix, the purpose is to reduce administrative strain while ensuring clinical accountability. Outcomes include thorough clinical notes, appropriate ICD-10 coding suggestions, reliable EHR transfers of information, and maintainable software.

RAF Lens, an ad hoc tool to aid insurance reimbursement calculation for Medicare-heavy clinics, illustrates how an additional capability/feature can be explored without immediately pivoting the core product. RAF Lens relates to InvoGenix's broader interest in documentation and coding, but it is not the same workflow as generating a clinical note from a patient physician interaction. For that reason, it is treated as a separately scoped tool that allows the team to test its purpose and usefulness without placing an unfinished feature into the core clinical workflow. The team’s current project-management question is whether the feature solves a validated problem, can be tested safely, and should remain separate or eventually be integrated.

## 3. Principle One: Documentation and Communication

Documentation helps coordinate projects involving many moving parts such as engineers, product stakeholders, and partner entities/systems. Without it decisions can be based on one-off conversations or personal discretions that do not align with overall understanding and goals. This can create inefficiency in the development process and even risk the efficacy of the tool being built.

All product requirements that are written need to clearly highlight the problem, the intended users, the expected functionality, needed safety constraints, and the criteria for evaluating the success of an incorporation. Documentation should distinguish the existing features and functionality from features that are currently proposed or being developed.

Features that are being discussed by the team or during user interviews should be documented separately including information on their purpose, proposed interaction with the current system, their potential risks, and their resource needs.

A second application for documentation in project management is mapping and managing third-party dependencies. A dependency inventory should record each service's purpose, dependent components, costs, risks, and recovery procedures as done in InvoGenix’s core technical white paper that is reviewed by pilot location IT teams for thorough understanding of the product's function and touch points on external systems including the electronic health record system and laptop that physicians are using at the practice.

As the course recommends, agile and lean documentation materials mean that documents should be as simple as possible to follow, avoid overlapping/duplicate coverage of material, and should be consistently kept updated.

For InvoGenix, this means maintaining workflow diagrams, architecture and dependency references, feature requirements, decision records, and runbooks all as separate documents in the best format for their type of information (PDF, Excel sheet, etc.) within a central repository where they can be reviewed and updated easily. Updates are also kept track of through version history and comments highlighting when updates are made. The goal is to ensure that the entire team is on the same page throughout time and we are able to backtrace whenever needed.

## 4. Principle Two: Version Control and Working Open

As briefly mentioned above, version control is critical for software development. This is especially true for our team as there are multiple contributors that are working at different times, many times without a formal meeting to continually hand off and continue development progress.

Version control standards allow us to accurately track modifications whether little or large, review those changes made, identify any issues there may be with the modification, and restore to earlier versions if needed to prevent unintended issues with the tool. We uphold version control through GitHub which gives us a central way to document development tasks, assign those tasks, and monitor changes.

The current issues are assigned priorities and statuses based on the dependencies. For example, documenting all the third-party dependencies is currently in progress, while evaluating fallback strategies is dependent on first evaluating the baseline performance of the tool. Defining critical failure risks is urgent, but recurring monitoring is marked as future work. Each issue also highlights the problem, owner/teammate responsible, expected deliverable, and completion criteria. All changes made to the tool are marked to be reviewed by other assigned members before release.

## 5. Principle Three: Community-Building and Stakeholder Engagement

InvoGenix already has strong stakeholder engagement as the organization has conducted numerous interviews with physicians, clinic administration, technology teams across the past two years. The feedback is used to inform development decisions and validate modifications made to the platform. I organize the feedback by the workflow within the platform that it is related to, looking for recurring issues users may have with the current tool and create the requirements for updates including relevant tasks, resources needed, risks, and success criteria.

It is valuable we speak to each of these differing stakeholders mentioned because physicians care most about elements such as the clinical note structure following their preferences, while administrators care most about the accuracy of billing codes for financial purposes, while the technology team at the practice cares most about the safety of the tool with their system over its actual performance. For this reason, requests made by any of the stakeholders with differing concerns need to be assessed based on their impact rather than treated as having the same priority.

Additionally, physicians from different specialties have different workflows so feedback across specialties and practice settings also helps determine whether an issue is common or specific to one type of practice.

## 6. Managing Technical Debt and Third-Party AI Dependencies

Technical debt is particularly critical to manage for healthcare software as it is widely documented that unexpected outages or even quiet failures and degradation in services provided can contribute to massive health and financial outcomes for patients.

Oracle (Health) and Epic both have new headlines regarding how software errors contributed to the deaths of patients at facilities that utilize their Electronic Health Record System.

Thankfully, InvoGenix produces a supporting software that is not designed for the functionalities whose failure or misrepresentations are expected to have this level of adverse effect (such as failure to relay information on a medication or lab test order or misrepresentation of such pieces of information showcased). Still, as this software is meant to work in an eventually integrated manner with these Electronic Health Record software systems its reliability still matters because inaccurate documentation, coding suggestions, or failed information transfers could create downstream problems.

Technical debt is future maintenance work created when short-term decisions make a system harder to maintain or change. For InvoGenix, this includes risks beyond our own code because the application depends on services such as Deepgram, the GPT API, and Azure. Their availability, interfaces, performance, and pricing can change independently of our team. An API change could interrupt an integration, while a model update could affect generated notes. I developed a proposed five-week workflow to map dependencies, establish performance baselines, assess failure scenarios, plan safeguards, and validate and document recovery procedures. Recurring monitoring would compare performance against those baselines.

| Dependency | Potential failure | Possible failure impact | Proposed mitigation |
| --- | --- | --- | --- |
| Deepgram | Service outage or transcription degradation | Incomplete or inaccurate transcript for interaction | Maintain representative transcription tests and documented escalation procedures |
| GPT API | Model changes or API unavailability | Inconsistent generated documentation to physician’s chosen template | Track versions and compare outputs against established evaluation cases |
| Azure | Infrastructure interruption or configuration changes | Reduced application availability | Document dependencies, access ownership, and recovery procedures |
| Cross-service integration | Changes to one component affect downstream workflows | Errors in the final documentation process | Conduct end-to-end testing following significant changes |
| Monitoring | Inconsistent evaluation or unclear ownership | Performance degradation goes unnoticed | Assign responsibility and maintain recurring review records |

The risk register lists potential failures, impacts, and proposed mitigations. Since the team is small it will be extensive to have comprehensive fail-safes and monitoring tools currently as we have not had a pilot with users started. For that reason, these risks and mitigation strategies are marked but will not enter development until it is needed to onboard a pilot partner and the risks could become actualized. The initial priority will be mitigating high-impact failures so that clinics considering partnership have an understanding of the foresight and ability of the team to protect against that specific class of failures.

## 7. Implementation Roadmap and Evaluation

All the principles mentioned could be combined into a practical roadmap. The first step is consolidating the product requirements, workflow documentation, the dependency inventory, and the GitHub backlog so the team can see what is complete, in progress, and proposed. The next step would be to establish repeatable tests for transcription, note generation, coding recommendations, response time, and the associated financial costs to them. The team can then rank and prioritize high-impact risks, document fallback procedures, and schedule recurring reviews.

Evaluation should include technical and workflow measures. Transcription and coding quality, latency, and cost should be considered alongside physician editing time, correction frequency, and user feedback. A system that generates notes quickly may not reduce administrative work if physicians still spend significant time correcting them. The roadmap should remain flexible as user needs and external services change.

## 8. Conclusion

Throughout this paper, I constructed how InvoGenix showcases that developing helpful AI-powered healthcare software extends significantly beyond developing functional technical models. This type of project requires extensive engineering coordination, user research, and external dependency monitoring and safeguarding.

Centralized documentation and communication throughout the core team and partners provides a clear, shared knowledge on the product requirements, technical specifications, and current priorities for development and implementation.

Version control and transparent issue management make the development process traceable for the team. It helps each of us contributors to coordinate changes even when there could not be a hands-on meeting to overview it. Community-building through continued stakeholder engagement also helps ensure that product decisions remain connected to the needs of clinicians, administrators, and technical contributors.

Overall, the success of InvoGenix or a project like InvoGenix cannot be evaluated simply on its degree of quality on the average clinical documentation generated when used. It can better be evaluated through whether it is able to reduce physician strain in a safe and reliable manner consistently.

## References

Fischman v. Epic Systems Corp., No. 3:26-CV-00770-D, Memorandum Opinion and Order (N.D. Tex. Sept. 30, 2026). <https://cases.justia.com/federal/district-courts/texas/txndce/3%3A2026cv00770/416479/49/0.pdf>

InvoGenix. (2026a, April). *Protected health information security and access architecture* [Technical white paper].

InvoGenix. (2026b). *Managing third-party AI technical debt: Proposed workflow process map* [Internal project-management artifact].

Kavatekar, A. (2026). *InvoGenix third-party dependency and technical debt issue register* [Project-management artifact].

Murad, M. H., Vaa Stelling, B. E., West, C. P., Hasan, B., Simha, S., Saadi, S., Firwana, M., Viola, K. E., Prokop, L. J., Nayfeh, T., & Wang, Z. (2024). Measuring documentation burden in healthcare. *Journal of General Internal Medicine, 39*(14), 2837–2848. <https://doi.org/10.1007/s11606-024-08956-8>

U.S. Department of Veterans Affairs, Office of Inspector General. (2024, March 21). *Scheduling error of the new electronic health record and inadequate mental health care at the VA Central Ohio Healthcare System in Columbus contributed to a patient death* (Report No. 23-00382-100). <https://www.vaoig.gov/reports/hotline-healthcare-inspection/scheduling-error-new-electronic-health-record-and-inadequate>

Yli-Huumo, J., Maglyas, A., & Smolander, K. (2016). How do software development teams manage technical debt? An empirical study. *Journal of Systems and Software, 120*, 195–218. <https://doi.org/10.1016/j.jss.2016.05.018>
