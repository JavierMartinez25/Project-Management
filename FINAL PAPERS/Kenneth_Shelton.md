## Air Maps

Kenneth Shelton, Fall 2026.

### Introduction  

Air quality is a measure of how many airborne pollutants are in an area. It can often go unnoticed, but air pollution can pose a significant risk to our health, especially for those suffering from respiratory issues. There are also several substances that contribute to pollution that have varying harmful effects on people and the environment. Most weather apps track air quality and display it on heat maps. The problem is that not many of these apps provide comprehensive information. For example, Apple’s weather app covers air quality only in North America, Western Europe, and some parts of Asia. WeatherBug, another popular app, has a map that shows general air quality in more places, but does not have separate maps for separate pollutants. 

The goal of this project, then, is to design an open-source digital air quality heat map that covers as much of the world as possible, where users have the ability to select different layers corresponding to different pollutants. Additional information will also be available in menus outside the map about the origins and health risks of each pollutant.

### Concept

| ![](https://user-images.githubusercontent.com/38323286/233691025-55deb1db-3e35-4589-8c55-4f859f8e41cd.jpg) | 
| :--: |
| <b>Figure 1.</b> Air Maps concept. |

### Target Users     

Most people besides very young children should be able to use this app, and there will be
translations for popular languages as new locations are added. Air Maps will be especially useful to people with respiratory issues who must be more aware of air quality than others. The interface should be simple and contain familiar symbols so that users can intuit how to correctly use the app. Even if they are unsure of some features, errors using them would be minimal. For example, if someone were to accidentally delete one of their saved locations, they could easily add it back.
 
However, those who are visually impaired will not be able to use the app effectively. The app will
have settings for color blind people, so most people who are not suffering from complete color
blindness will have little problem. It is those who have total color blindness or conditions that
block or blur vision who will have trouble. Those users must use screen readers to dictate air
quality numbers, which obviously does not have the same effect as viewing a heat map.

### Literature Review

Alkan (2024) modeled air quality in the Çanakkale province of Turkey using ArcGIS, which is a family of geographic information system software. The pollutants he modeled were CO, SO2, NO2, NOx, and particulate matter. He ran into missing data, and I expect Air Maps will too because many regions will likely have partial data. Either they will report one pollutant while lacking another, or there will be an absence of data entirely.

Hernández-Gress and González (2026) evaluated kriging based on pollution data from Mexico City. Kriging is an interpolation method for estimating a value at a location where you have no data source by using measurements from surrounding sources. They found that the hour of the day and the season have a large impact on the accuracy of predicting pollution levels, meaning that this must be factored into Air Maps since it is likely going to heavily rely on interpolation.

Talianu et al. (2025) used OpenStreetMap to map air quality in Bucharest, Romania. The study shows that different pollutants behave differently across space and time. For example, PM10 is caused primarily by traffic in warm seasons, so it is concentrated near roads, but becomes more uniformly distributed in cold periods.

The literature suggests that mapping air quality accurately across entire regions is challenging because there are no ground-based sensors in many locations since they are expensive, and interpolation can be quite inaccurate. Also, the time of day significantly affects pollution, so Air Maps’ data should be hourly.

### Licensing      

The Apache License would be best since it is permissive, meaning anyone can use, modify, and distribute Air Maps code, and it has some important protections. I wish for as many people as possible to benefit from this. It includes a patent retaliation clause to protect users from lawsuits by contributors, so if someone sues the project alleging patent infringement, their patent license terminates. This makes corporate and institutional contributors more comfortable participating. It requires anyone distributing modified versions to document significant changes they made. This helps prevent someone from altering anything important, such as thresholds for healthy pollution levels, and making it appear the original maintainers were responsible. Also, it states that using the project’s code does not grant permission to use the project's name or branding.

### Technology Stack     

* Initial data source: OpenAQ supplies open-source air quality data from around the world, including individual pollutant readings. We will likely have to find new sources in the future since OpenAQ does not have data everywhere.
* Database management: PostgreSQL is an open-source database management system, and PostGIS is an extension for it that is used for geographic data.
* Data storage: We will likely only need to spend up to $25 per month if we use a vendor such as Supabase. Within a few years, we may have to switch platforms, which could increase the cost to over $100. Alternatively, we could host our own storage at that point.
* Base map: OpenStreetMap is a crowdsourced road map of the world and will be the base for displaying data.
* Mapping: Leaflet is an open-source JavaScript library for creating web maps that is easy to learn thanks to an abundance of community resources.
* GitHub: Used for version control, and our documents and Kanban board will be located in our repository.
* Microsoft Teams: For meetings and informal communication.

### Contributors

The project relies on both technical roles and non-technical support for language localization, accessibility, and management. We should post on social media and community forums. Searching communities that use tools in our tech stack would be a good place to find programmers. Tagging the GitHub repository with clear topics, such as “air quality”, “help wanted”, and “leaflet”, will make Air Maps easier to find. We could also encourage university students studying computer science, information systems, geography/GIS, or environmental science to join. Reaching out to faculty and student coding clubs and participating in initiatives like Google Summer of Code could provide us students seeking projects. Overseas expansion depends on local knowledge as much as code, so listing the project on foreign directories can attract multilingual volunteers for UI translations. We could also connect with regional environmental groups, universities, and respiratory health organizations to bring in locals who know about pollution in their area. This will be especially helpful when we need data from sources besides OpenAQ.

#### Roles

* Project lead and maintainers: Steward the project’s vision, merge reviewed pull requests, manage bi-weekly releases, and enforce the code of conduct.
* Data contributors: Write and maintain ingestion scripts and validate data during city onboarding.
* Mapping Contributors: Develop Leaflet heat maps for each pollutant: carbon monoxide (CO), nitrogen dioxide (NO2), nitrogen monoxide (NO), ozone (O3), particulates under 10µm (PM10), particulates under 2.5µm (PM2.5), and sulfur dioxide (SO2).
* Translators: Translate text in the app into new languages as more locations are added. The languages will be the lingua franca of each area.

### Agile Methodology

Because open-source contributors typically volunteer asynchronously across multiple time zones, we will adopt the agile method using two-week sprints and hold a meeting to set goals before each sprint. We will use a Kanban board on GitHub to track issues with daily updates. This way, we will deliver a minimum viable product early, starting with major cities and the most common pollutants, then expand later. Community polls hosted via GitHub Discussions or social media would allow users to vote on which cities or countries should be added next.

Adding new locations is Air Maps' most repeatable task, so this will be its main workflow:
1. Choose a city: A contributor opens a new city issue, specifying the region and known data sources.
2. Evaluate OpenAQ: A contributor checks whether OpenAQ already contains data on the city and verifies hourly availability.
3. Gather pollutant data: A contributor configures ingestion into PostgreSQL, noting missing data.
4. Map integration: The city's coordinates, boundaries, and pollutant overlays are wired into Leaflet.
5. Add more data, if necessary.
6. Quality assurance: Contributors validate ingested data, update documentation, and pass a maintainer review before merging.

| ![](https://user-images.githubusercontent.com/38323286/233691025-55deb1db-3e35-4589-8c55-4f859f8e41cd.jpg) | 
| :--: |
| <b>Figure 2.</b> City onboarding workflow. |

### Key Performance Indicators

To ensure Air Maps provides measurable value, maintainers will publish a quarterly community health dashboard using these KPIs and their recommended levels.
* Hourly ingestion uptime: ≥ 99% scheduled ingestion success.
* Median time to review pull requests: < 48 hours.
* Accessibility compliance: zero web content accessibility guideline violations.

### Documentation

Clear documentation is the main way to lower the barrier to entry for new volunteers and limit technical debt as the codebase grows. We will store Markdown files in the same GitHub repository as the source code.

* README: Explains the purpose of Air Maps, lists supported pollutants, links to the map, and gives a quick-start guide for running Leaflet and PostgreSQL.
* Contributing: Walks contributors through the city onboarding workflow, issue labels, and Microsoft Teams.
* Code of conduct: Establishes community behavioral standards.
* License: States the Apache software license rules.
* Technical and Localization Guides: Document our PostgreSQL and PostGIS database schemas, OpenAQ scripts, translation guides, and other practices.

To keep these guides accurate over time, pull request templates will include a required documentation checklist whenever a contributor edits database schemas, user features, data ingestion steps, or other practices. We will also run automatic link checkers and hold quarterly reviews so onboarding instructions remain reliable for new volunteers.

### Communication

Because open-source contributors typically volunteer asynchronously across multiple time zones, Air Maps will rely on asynchronous communication. We will split communication across two platforms. GitHub will hold records, including issues, pull requests, and release notes, while Microsoft Teams will handle topic channels, informal chat, and recorded video calls.

#### Communication Types

* Written updates: Every two to three days. Share progress and problems, and ask for pull request reviews in Teams.
* Sprint planning: Bi-weekly 45-minute video call discussing which cities to add, issue tickets, and updates.
* Sprint review and demo: Bi-weekly 30-minute video call showcasing new locations and features.
* Retrospective meeting: Monthly 30-minute video call for reviewing problems and documentation, and planning to reduce technical debt.
* Roadmap meeting: Quarterly hour-long town hall video call discussing long-term goals.

If we gain overseas contributors, we will rotate sprint calls between morning and evening times so the same region is not regularly stuck with late-night meetings. Every live call will be recorded and have a written recap posted to GitHub Discussions.

### Roadmap

Air Maps follows a roadmap built around two-week sprints, moving from a prototype to global coverage. Progress and long-term milestones are reviewed during quarterly roadmap meetings so priorities can shift as new contributors and data sources emerge.

1. Weeks 1-2: Develop a working prototype along with instructions, rules, and other documentation for contributors.
2. Weeks 3-4: Automate data ingestion.
3. Weeks 5-6: Map additional cities and add a pollutant information page.
4. Weeks 7-8: Add accessibility features and start work on translating to other languages.
5. Months 3-12+: Search for new data sources and prepare to self-host storage if necessary.

### Technical Debt

Most of the technology in this project is open-source, so there is a low initial operating cost, both monetarily and in terms of ease of use, thanks to community resources. However, these tools may not scale with the project as it grows. OpenAQ already does not have data for many locations, so eventually we must find a new source. Data in some areas may also fail to transfer or become outdated if a sensor no longer exists there. Searching for new data sources will take time, and they will have disparate formats. Storage cost will also increase as the project grows, and self-hosting may be necessary at some point. A team of contributors will have to dedicate their work to maintaining storage if we self-host. We must also keep up with updates. Smaller ones can be ignored for a certain period, but if they will not cause new issues, they might as well be implemented. Contributors will be allowed to use LLMs, which they will likely use mostly for coding and documentation. They should use their best judgement when policing AI output. Usually that means readers should be unable to tell an LLM was used.

### Sustainability

Mapping global air quality by individual pollutant will be challenging. Sensor placement is uneven, pollutants disperse differently depending on weather, time of day, and location, and poor interpolation can easily mislead users. Communities with the highest pollution exposure are often underinformed. Air Maps will address this gap by combining environmental informatics with open-source project management.

Using an open-source tech stack lowers the barrier for new contributors. With the agile method, asynchronous communication, and permissive licensing, this will be a project that can evolve as the community grows. Air Maps will be software for the public good.

### References

Alkan, Y. Air quality suitability map of Çanakkale urban area (CBS based): importance of green spaces. Int. J. Environ. Sci. Technol. 22, 6885–6902 (2024). https://doi.org/10.1007/s13762-024-06103-8 

Hernández-Gress, E. S., & Conchouso González, D. (2026). When Does Geostatistical Interpolation Work? Monthly and Hourly Sensitivity of Ordinary Kriging for Urban Air Pollutant Mapping in Mexico City. Algorithms, 19(3), 213. https://doi.org/10.3390/a19030213 

Talianu, C., Vasilescu, J., Nicolae, D., Ilie, A., Dandocsi, A., Nemuc, A., & Belegante, L. (2025). High-resolution air quality maps for Bucharest using a mixed-effects modeling framework. Atmospheric Chemistry & Physics, 25(9), 4639–4654. https://doi.org/10.5194/acp-25-4639-2025
