# Race and Representation in Clinical Drug Trials
Livia Lin, Fall 2026, [Dashboard](https://aaliyahali.github.io/projects/final-project)

## Abstract

This project presents Race and Representation in Clinical Drug Trials, an open-source data visualization and exploratory analysis examining demographic representation with new drugs approved by the U.S. Food and Drug Administration (FDA). The purpose of this project is to present a public-interest reporting platform on updates regarding clinical drug trials in the U.S. Built using ProPublica’s compiled FDA Drug Trials Snapshots alongside National Cancer Institute (NCI) Surveillance, Epidemiology, and End Results (SEER) cancer incidence statistics and U.S. Census Bureau demographic benchmarks, the project investigates systemic participation gaps across major disease categories, with a focus on oncology trials.

## Introduction

When the U.S. Food and Drug Administration approves a new prescription medication, it signals to the public that the treatment has been rigorously tested and is therefore safe and effective. However, that guarantee rests on the performance of the clinical trials that are designed to evaluate the drug. Clinical trials are carefully monitored studies where real patients receive an experimental therapy while researchers measure clinical outcomes, side effects, and effectiveness. If the patients enrolled in those trials do not reflect the broader population that will ultimately rely on the medication, the resulting evidence may not generalize equally across all demographic groups. Differences in genetics, comorbidities, environmental exposures, and social determinants of health can all influence how a drug performs in practice.

Developed to be an open-source project, the project contains two interactive dashboards exploring the representation across demographics, and various graphs that dive deeper into specific demographics and diseases, with fully reproducible data-cleaning and analysis notebooks available on GitHub. By making both the visual storytelling and the underlying analytical pipeline publicly accessible, this dashboard allows public health researchers or healthcare advocates to access the methodology and contribute updated FDA Drug Trials Snapshots to expand the platform to additional therapeutic areas. Ultimately, the project aims to foster a transparent, community-driven resource that emphasizes healthcare inequities and supports ongoing advocacy for inclusive clinical research. 

Between January 2015 and August 2018, the FDA approved 155 new drugs and published demographic breakdowns for each trial, recording the percentage of participants who were White, Black, Asian, women, or aged 65 and older. Investigative news organization ProPublica compiled these Drug Trials Snapshots into a unified dataset to examine racial representation in medical research. Using FDA’s data obtained from ProPublica’s foundation to create an interactive analytical tool allows users to explore the representation across various disease categories. The dashboard further concentrates on cancer trials, specifically the representation of Black patients. 
Purpose
The main purpose of the Race and Representation in Clinical Drug Trials is to make demographic disparities in medical research transparent through open-source data visualization. In public health and biomedical policy, representation gaps are often discussed in abstract percentages or buried inside dense regulatory documents. This project bridges that gap by translating regulatory records into an interactive, visual workspace where anyone can see both macro-level trends and drug-level realities.

Specifically, the project attends to three core objectives:

- Surfacing Systemic Underrepresentation: By allowing users to toggle between demographic groups across therapeutic areas, the dashboard highlights where clinical trials succeed in inclusive recruitment and where they fall sharply short.
- Connecting Enrollment to Disease Burden: Raw participation percentages can be misleading without epidemiological context. By integrating NCI SEER cancer incidence data and U.S. Census population benchmarks, the project demonstrates the disconnect between those who are most prone to disease and those who are included in the trials used to approve treatments.
- Enabling Open-Source Collaboration and Reproducibility: Rather than locking the analysis behind proprietary tools or static screenshots, the project is designed to be forked, audited, and extended on GitHub. Developers and researchers can inspect every transformation in the data-cleaning notebook and propose new visualizations via pull requests.

By operating as an open-source project, it aims not only to document historical disparities, but also to build a collaborative community committed to tracking progress in clinical trial diversity over time.

### Target Audience and Community

Because clinical trial representation sits at the intersection of data science, healthcare, and public policy, the project is designed for a diverse multi-disciplinary audience.

### Primary Users

Healthcare Advocates and Patients: Individuals and advocacy organizations working to improve health equity can use the interactive dashboard to quickly locate evidence of underrepresentation in specific disease areas without needing programming skills to parse raw regulatory files.
Educators and Students: Instructors in disciplines such as data science, public health, and biostatistics can use the site as a teaching case study, while students can clone the repository to study how multiple public datasets are cleaned, linked, and interpreted.
Data Scientists: Practitioners interested in reproducible research can examine the Python scripts to test alternative statistical aggregations and contribute new interactive modules to the dashboard.
Clinicians and Policy Researchers: Medical professionals and policy researchers can use the dashboard to support discussions around inclusive trial design, recruitment standards, and regulatory accountability.

### Building an Open-Source Community
A central goal of open-sourcing this project is to cultivate a contributor community around transparent health data. Through a public GitHub repository, contributors can participate in several ways:

Data Contributors: Format and submit newer FDA Drug Trials Snapshots (2019–2026) or additional disease-specific incidence datasets (such as cardiovascular or neurological prevalence data).
Visualization and UX Contributors: Improve chart accessibility, add screen-reader-friendly data tables, refine colorblind-safe palettes, or optimize mobile responsiveness.
Domain Experts and Educators: Open GitHub Issues to present clinical context, flag nuances in disease-specific recruitment, or suggest discussion guides for classroom use.

By removing barriers to contribution with clear documentation and modular notebooks, the project encourages a feedback loop between data scientists and public health professionals.

Below is an open canvas to further understand the purpose.
![image of open canvas](https://github.com/livialin1/Project-Management/blob/main/FINAL%20PAPERS/LLopencanvas.png)
## Project Plan
To take this project from a group class project, to a documented open-source web dashboard, the project follows a structured workflow with six phases. While the phases are organized sequentially to ensure data integrity before the launch of the dashboard, the open-source project allows further refinement as community feedback arrives.

- Phase 1: Problem Framing & Secondary Research (Weeks 1–2)
The first phase focuses on understanding the regulation of FDA drug approvals. This involves reviewing ProPublica’s investigative reporting, studying how the FDA compiles Drug Trials Snapshots, and identifying authoritative external benchmarks. Specifically, the NCI SEER Cancer Statistics Explorer and the U.S. Census Bureau’s 2020 Decennial Census. Key points identified during this phase include inconsistent demographic reporting across older trials, missing values, and normalizing raw participant counts against actual disease incidence.

- Phase 2: Data Acquisition & Cleaning Pipeline (Weeks 3–4)
In this phase, the raw datasets are placed into a dedicated Data Cleaning notebook. The team standardizes disease category labels, handles missing or unreported demographic percentages, and aligns the 2015–2018 time window across both the ProPublica FDA dataset and the NCI SEER incidence records. The output of this phase is a well-documented Cleaned Dataset saved in an open format, a CSV file, so that any contributor can load it without specialized software.

- Phase 3: Exploratory Analysis & Visual Design (Weeks 5–6)
Using the cleaned data, the Analysis & Visualization notebook is created to test statistical patterns and prototype chart types. During this phase, the team designs:

    - An interactive dashboard with a demographic dropdown selector.
    - A bar chart showing average participation by disease category.
    - A linked histogram displaying individual drug distributions when a category bar is clicked.
    - A normalized comparison chart contrasting share of U.S. cancer cases against share of cancer trial participants.
    - A dot plot for oncology approvals.

- Phase 4: Web Integration & Open-Source Package (Weeks 7–8)
The finalized visualizations and narrative are integrated into a Jekyll website. Simultaneously, the repository is structured for open-source release, with ReadMe, Contribution, and License files and direct links to the cleaning notebook, the analysis notebook, and the cleaned dataset.

- Phase 5: User Testing & Accessibility Review (Week 9)
Usability and accessibility testing are conducted with peers and target audiences. Testers evaluate whether the dropdown filters, click-to-filter bar interactions, and double-click reset behaviors are intuitive. Feedback is also gathered on chart legibility, annotation clarity, and narrative flow.

- Phase 6: Launch, Community Onboarding & Maintenance (Week 10 and Beyond)
The project is published live on GitHub with the repository opened for public issues and pull requests. Post-launch maintenance focuses on verifying external data links, onboarding contributors interested in adding new FDA data, and refining accessibility features.

Below is a workflow map to better understand the six phases.
![image of workflow map](https://github.com/livialin1/Project-Management/blob/main/FINAL%20PAPERS/LLworkflowmap.png)

## Key Findings

To ensure the visualizations communicate meaningful public health insights rather than surface-level statistics, our background research focused on cross referencing trial enrollment with real-world disease burden. Across the 155 FDA-approved drugs from January 2015 to August 2018, the default dataset provided in the dashboard, four major findings emerged and directly shaped the design of the dashboard:

- Severe Underrepresentation in Cancer Trials: Of all therapeutic areas in the dataset, oncology exhibits the most alarming disparity. According to NCI SEER data from 2015 to 2018, Black Americans consistently experience the highest cancer incidence rates per 100,000 people compared to White, Asian, and Hispanic Americans. Yet in FDA cancer drug trials, Black participation averages only ~3%. When normalized across the three compared racial groups, Black Americans account for roughly 37% of cancer cases but only ~3% of cancer trial participants.
- Drug-Level Clustering Near Zero: Averages alone can mask how widespread a gap is. By plotting every individual FDA-approved cancer drug in a sorted dot plot, the analysis reveals that the vast majority of cancer drugs were approved based on trials where Black patients represented less than 5% of participants. Furthermore, several cancer drugs were approved with effectively zero recorded Black participants.
- Cardiovascular Trials Fail to Reflect Disease Burden: In cardiovascular drug trials, Black participation falls to ~3.6%, despite Black Americans facing disproportionately high rates of heart disease and hypertension. This mirrors the oncology gap and shows that underrepresentation is not isolated to a single medical specialty.
- Category-Specific and Sex-Based Variation: Participation varies substantially by disease category and demographic group. For example, Black participation jumps to ~21% in Infectious Disease trials, the highest of any category, largely driven by HIV and Hepatitis C trials that actively recruit from communities with higher disease prevalence. Meanwhile, Women exceed 50% participation in Cancer trials, but fall below the parity line in Neurological and Cardiovascular trials.

## Strategy

To make this dashboard both an impactful public interest report and a sustainable open-source project, our strategy combines interactive information design with transparent programming practices. 

### Open-Source Architecture on GitHub
The project is hosted in a public GitHub repository that serves as both the codebase for the live Jekyll website and the workspace for data analysis. Hosting on GitHub provides built-in version control, issue tracking, and pull request workflows:

- Modular Repository Structure: The repository separates raw and cleaned data, Jupyter notebooks, and web templates. This separation allows contributors to update a dataset or fix a chart bug without having to navigate unrelated site configuration files.
- Reproducible Pipelines: By publishing both the Data Cleaning Notebook and the Analysis & Visualization Notebook, every number, percentage, and chart on the website can be traced back to its exact source line. Contributors can clone the repository, install dependencies from a standard environment file, and reproduce the entire analysis locally.

### Interactive Visualization Strategy
Rather than presenting static PNGs alone, the dashboard uses interactive filtering and linked views to encourage active exploration:

- Dropdown Demographic Selector: Users can switch seamlessly between demographics.
- Linked Bar Chart and Histogram: Clicking any disease-category bar in the top chart filters the histogram to show how individual drugs within that category are distributed. Double-clicking resets the view to all categories.
- Normalized Burden vs. Enrollment Views: Pairing raw participation rates with normalized SEER incidence shares prevents misinterpretation and makes the cancer disparity immediately visible.

### Open-Source Licensing Strategy
To maximize reuse while respecting upstream data providers, the project adopts a dual-licensing approach:

- Code & Notebooks (MIT License): All Python scripts, data-cleaning notebooks, visualization code, and Jekyll site customizations are released under the permissive MIT License, allowing researchers, journalists, and developers to reuse and adapt the code freely.
- Narrative & Visualizations (CC BY 4.0): Written analysis and original charts are shared under Creative Commons Attribution 4.0, enabling educators and advocates to cite and republish the visuals with credit.
- Upstream Data Attribution: The repository explicitly documents and respects the terms of its source datasets. These are the ProPublica Standard Terms of Use, the NCI SEER public research data, and the U.S. Census public domain tables.

## Support and Maintenance
An open-source data project is only as trustworthy as its maintenance practices. To ensure the Race and Representation in Clinical Drug Trials dashboard remains accurate, accessible, and relevant over time, ongoing support focuses on four key areas:

- Automated & Periodic Link Verification: Because the project cites external government and journalistic databases (ProPublica, NCI SEER, U.S. Census), periodic checks are needed to ensure source URLs and dataset download links remain active and properly archived.
- Dataset Expansion & Versioned Updates: The current dataset covers January 2015 through August 2018. Through GitHub Issues and community pull requests, contributors can append newer FDA Drug Trials Snapshots (2019–2026) as new releases, allowing the dashboard to track whether representation gaps are narrowing or persisting.
- Accessibility & UX Enhancements: Ongoing maintenance includes adding keyboard navigation support for interactive charts, providing alternative text and downloadable CSV summaries for screen-reader users, and ensuring mobile responsiveness across devices.
- Community Governance & Documentation: Maintaining clear contribution guidelines in the Contribution markdown file, issue templates, and code-review standards ensures that external contributions maintain high statistical rigor and clean visual design.

## Conclusion

The Race and Representation in Clinical Drug Trials dashboard demonstrates how open-source data science and interactive visualization can transform complex regulatory records into an accessible public resource. By examining 155 FDA-approved drugs alongside NCI SEER cancer incidence data, the project exposes critical participation gaps, most notably the disproportion between Black Americans’ share of cancer cases and their representation in cancer drug trials, as well as low enrollment in cardiovascular trials.

Framing this work as an open-source project on GitHub ensures that the analysis does not end as a static report. With reproducible cleaning and visualization notebooks, as well as a cleaned public dataset, and licensing, the platform invites researchers, students, clinicians, and advocates to verify the findings, contribute post-2018 FDA data, and expand the dashboard to new disease areas and demographic intersections. Looking ahead, building partnerships with public health educators, data journalism programs, and patient advocacy groups can further amplify the project’s impact, turning transparent data into a catalyst for more inclusive and equitable clinical research.
