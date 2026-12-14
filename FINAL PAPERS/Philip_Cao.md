## DataNexus: A Community-driven Platform for Accessible Public Data
Philip Cao, FALL 2026


### Introduction and Motivation    

There is an abundance of publicly available data on the internet, but accessing and 
making use of this data can be difficult. Discovering relevant data may be challenging when 
there are so many different sources to look from, each with varying levels of quality and 
reliability. Additionally, even when relevant sources are found, retrieving and working the data 
can require technical knowledge. These challenges are not just exclusive to beginners or 
individuals who are new to working with data but even for experienced individuals working with 
data.

When people think about data science, they often associate it primarily with analyzing 
data, identifying patterns, creating visualizations, and drawing conclusions. However, data 
analysis is only a part of the larger process of data science. This makes sense as analysis is 
usually considered the “fun and interesting” part and is something most beginners attempt to start 
with. However, before analysis can happen, you need data that needs to first be located, 
retrieved, cleaned, and prepared for usage. These earlier stages are essential to the data science 
process, yet technical barriers associated with these early stages could make working with public 
data challenging, especially when you are not working with pre-prepared datasets. 

To address these challenges, I came up with the idea of DataNexus, a community-driven 
platform that focuses on connecting individuals seeking public data with contributors who have 
the technical knowledge and expertise to help retrieve and prepare them.

### Project Vision

My vision with DataNexus is to create a community-driven platform that makes publicly 
available data more accessible to individuals interesting in working with or learning to work with 
real data. By bringing people together across varying levels of expertise and technical 
knowledge, the platform aims to simplify the process of discovering, retrieving, and preparing 
public data for usage. Users of the platform would be able to make requests on specific data 
sources they are interested in. As a result, contributors with the necessary technical skills can 
help retrieve, clean, and prepare that data. Additionally, once the data is retrieved, cleaned, and 
prepared, these datasets could be made available to through a centralized public library, allowing 
for discovery and reuse. DataNexus is not just a place where people can share data, but a place 
where people work together to make data accessible. 

### Project Description
The functionality of the DataNexus platform follows 5 core steps as shown below in <b>Figure 1.</b>   

| ![](FINAL%20PAPERS/Cao_IS340_General%20Project%20Chart.jpg) | 
| :--: |
| <b>Figure 1.</b> How DataNexus Works. |   

These 5 core functions of DataNexus are as follow: 
- Request Data: Users can put in a request on the platform for data retrieval from a 
specific data source. The user should provide the source they want the data retrieved 
from, along with details of what they want included in the dataset (e.g. variables, size, 
preferred format, date ranges, etc.).

- Community Contribution: Community Contributors can pick up a request from a user 
and review the requests to identify the appropriate techniques needed to retrieve the 
requested data. If additional information is needed, contributors may request clarification 
or additional details from the user.

- Retrieval and Preparation: Contributors will retrieve, clean, and prepare the data into a 
usable format. Tools may vary between contributors but common tools for data retrieval 
and cleaning include, but not limited to, Python and its various libraries.

- Review: the prepared dataset is reviewed by other contributors to check for data quality 
and proper documentation. Once review is completed and the dataset matches community 
standards, it can be published on the platform. If corrections or changes to the dataset or 
documentation are needed after publication, the dataset will return to this stage to be 
updated and reviewed once again before publishing. All changes will also be documented 
and visible for users.

- Discovery and Reuse: Datasets are published on the DataNexus platform once they are 
reviewed where it can be discovered and reused by other users. During the initial stages 
of the project, the datasets can be hosted on a public GitHub Repository since the number 
of available datasets would be relatively small. As the platform and number of datasets 
grow, it may become necessary to transition to a dedicated database or another storage 
solution to store the datasets.

Additionally, <b>Table 1.</b> Shows some of the additional features on the DataNexus Platform.

<div align="center">

| Feature | Purpose |
|---|---|
|Dataset Library| Centralized collection of published datasets where users can browse, search, and download.|
|Dataset Tags and Categories|Allow datasets to be organized by tags and categories based on their topics, domains, or subject area. Helps promote easier search and discovery of relevant datasets for users.|
|Version History|Keeps a record of changes made to datasets and their documentation. This allows users to track update and changes as well as promoting transparency.|
|Open Community Forum| A space where users and contributors could discuss datasets, ask questions, share knowledge with each other, or seek assistance.|
|Keyword Filtering in Search| Allows users to search for datasets using keywords to help narrow down results alongside the usage of tags and categories.|
|Request Tracking| Allows users to monitor the progress of their submitted requests (i.e. processed, under review, etc.). Additionally, this can also help contributors identify open requests.| 
|Dataset Ratings and Feedback|Allows users to provide feedback on datasets, report potential issues, or suggest improvements to the dataset.|
|Usage Metrics| Metrics associated with datasets such as number of downloads, views, and citations.|

<b>Table 1.</b> Features in DataNexus.

</div>

Some of these features follow recommendations from a paper called “Data Discovery 
Paradigms: User Requirements and Recommendations for Data Repositories” by Wu et al., that 
may help make datasets more discoverable. The features like tags, categories, and keyword 
filtering in search follows a recommendation that accommodates for various data searching 
behaviors by users by including more search options to discover datasets (Wu et al., 2019). 
Additionally, it is also suggested that metrics like the number of downloads and views on a 
dataset are made available to users as it can help users determine whether a dataset is widely 
used and may influence their decision to use the dataset (Wu et al., 2019). Additionally, these 
metrics can also help contributors assess whether a dataset may be hard to discover and whether 
changes to tags or keywords may be needed to make it more discoverable. 

### Target Audience and Contributors  

DataNexus is intended for individuals who are interested in  accessing and working with 
public data, particularly those who may face technical challenges when it comes to data retrieval. 
This may include, but are not limited to, university students interested in learning data science or 
working with real data, data enthusiasts or independent learners who want to explore and work 
with public data, and individuals with limited technical knowledge who struggle with retrieving 
and preparing data themselves. 

In addition to the users of DataNexus, the platform also needs contributor who works on 
bringing these datasets together. The target contributors will vary depending on the phase of the 
project. In the initial stages of the project, potential contributors might include programmers or 
developers who can write scripts and know how to retrieve data through various data retrieval 
techniques, individuals who have a background in data science that can clean, transform, and 
prepare datasets. This initial group of contributors will be responsible for establishing the 
platform and maintain its technical foundations. 

Once this stage of development is complete, we can expand the profile of the target 
contributors. As the platform gets bigger, we want to allow contributors who may consider 
themselves as novices or beginners when it comes to working with data. This allows new 
contributors to be individuals who can learn from more experienced contributors and still be able 
to make the own contributions to the platform.  

These contributors would not be expected to perform complex tasks but instead work 
with smaller tasks to help build technical knowledge. This may include students or learners who 
want to gain hands on experience working with real data, beginner programmers who may work 
on small tasks like modifying scripts, community participants who can help improve 
documentation, and novice data contributors who are interested in learning how to retrieve, 
clean, and prepare datasets with guidance from more experienced contributors. This not only 
brings in new contributors but also encourages community engagement and interaction for 
learning. 

### Project Management Principles

The development of the DataNexus platform involves the implementation of three 
principles in project management. These principles are: Managing Technical Debt, Workflow 
Mapping, and Community Building. These principles are not only important for managing the 
process of the project but also managing and encouraging participation from the community the 
project is built around.

__Principle 1: Managing Technical Debt__


A vital principle in project management is technical debt. In the DataNexus project, one 
of the sources of technical debt is the usage of a public GitHub Repository for early storage of 
datasets. This follows the idea of choosing an easy, quick solution in the early stages instead of 
choosing a harder, longer solution that would take longer (Alicea, 2026). In the case of 
DataNexus, the implementation of using a GitHub Repository for initial dataset storage is what I 
consider an easy and quick solution for dataset storage because setting up a GitHub Repository is 
relatively simple. However, this solution would incur technical debt over time.  

The issue with using a public GitHub Repository is that it has limitations regarding 
repository size and performance. As the project grows and the number of dataset grows, we may 
encounter storage and performance issues, requiring consideration of other solutions such as a 
dedicated databases or cloud storage. Transitioning to these alternatives may incur recurring 
expenses, such as storage fees. Additionally, it may incur further technical debt because 
contributors may need to learn how to use and maintain these new storage solutions. This could 
require additional time and resources to ensure that contributors are able to properly manage and 
access datasets. 

One way to manage this is that DataNexus should anticipate these costs before they 
become a problem and plan accordingly to ensure a smooth transition. Planning may include 
identifying specific criteria for when to transition such as repository size, number of datasets, and 
storage costs. Additionally, researching possible options in advance may help in estimating 
expenses and avoid making rushed decisions that could result in more technical debt.

__Principle 2: Workflow Mapping__


One of the most important processes in the DataNexus project is the process in retrieving, 
cleaning, preparing, and publishing datasets. As a result, a workflow map for the process is 
created for contributors to follow as shown in <b>Figure 2</b>.

| ![](FINAL%20PAPERS/Cao_IS340_Workflow_Mapping.jpg) | 
| :--: |
| <b>Figure 2.</b> Workflow Mapping for Data. |   

This workflow maps out a consistent process for handling dataset requests and helps 
contributors understand the tasks involved.  

The first part of the workflow involves evaluating the data source to determine whether 
the data is reliable. This could include checking the origins of the data and whether the original 
source is trustworthy, as well as evaluating the quality of the data itself. 
Once the source and data is determined to be reliable, the data is retrieved. This can be 
done scripts such as a Python script that either scrapes a data source or retrieves data directly 
from an API. Python scripts also automate repetitive tasks, reducing the amount of manual work 
contributors need to perform. 

When the data is retrieved, it undergoes cleaning and transformation. This step can also 
be done with the help of Python scripts which can help with repetitive tasks in cleaning and 
formatting the data. Since data retrieval is done based on user requests, this step in the process 
will follow the details provided by the user. 

Once these steps are complete and we have a dataset, the dataset will undergo community 
evaluation. Community contributors will evaluate the dataset for data quality control as well as 
checking whether the dataset and documentation follows community standard. This helps 
establish consistency across datasets, especially when different contributors may have different 
approaches to retrieving and preparing data 

When review of the dataset is complete, the dataset is stored as well as copies of the 
dataset are to be archived before being published for user discovery. At this point, the dataset can 
still undergo changes based on user feedback. Changes according to feedback will loop back to 
the review stage where changes will be made before undergoing another review by community 
contributors. 

This workflow map is beneficial to DataNexus because it helps ensure consistency by 
having contributors follow a common process even when they are working with different 
datasets. Additionally, the workflow helps contributors understand how the tasks are related to 
each other and it brings in quality control as review stages help ensure datasets meet community 
standards before publication.

__Principle 3: Community Building__


Another important principle applied in this project is community building. This is a very 
important principle for DataNexus as one of the main ideas of DataNexus is that it is a 
<b>community-driven platform</b> that relies on the participation and collaboration of its community. 
Therefore, building a welcoming, inclusive, and active community is essential for the long-term 
sustainability of DataNexus. 

To build a community, you must first inform others of what the project is about. This will 
be done through a README where both new contributors and users can read and learn about the 
purpose and the goals of DataNexus. The README should tell newcomers what the project is 
about, how they can get involved, and community guidelines. Additionally, the README will 
contain a user guide for how to do things such as search datasets, make requests, and how to 
navigate the platform. As for contributors, the README should also contain information on 
contribution guidelines, community expectations, and dataset quality standards. 

Additionally, GitHub will be used as a platform where users and contributors can 
participate in the project through issues and tasks with varying levels of difficulty. This allows 
newcomers to start with smaller tasks, learn about the project, and potentially become 
contributors themselves, creating a path for newcomers to be more involved over time. Early 
stages of the project can make use of platforms like Discord for discussion and announcements. 
This provides a great way for both users and contributor to discuss, ask questions, share ideas, or 
ask for help and encourage community interaction and participation in the project.

### Project Roadmap and Sustainability 

The development of the DataNexus platform will follow a roadmap that is split into 5 
phases. <b>Table 2.</b> Shows the 5 different phases of development for the platform and the main goals 
of each phase. These phases are a proposed development roadmap rather than a strict timeline. 
These phases may change overtime as new requirements emerges in development.

<div align="center">

| Phase | Main Goal |
|---|---|
|Phase 1: Initial Development | Establish a GitHub Repository, create the README, define contributing and community guidelines, build an initial dataset library. |
|Phase 2: Community Development |Introduce the feature of dataset requests, recruit contributors with technical expertise, establish a Discord server for community interaction, and implement a review process for datasets as more contributors join.|
|Phase 3: Platform Expansion |Introduce dataset tagging and categories, keyword searching, filters, dataset version history, usage metrics, and request tracking.|
|Phase 4: Storage Improvements| Evaluate storage alternatives, improve platform infrastructure, and work on gradual migration of datasets.|
|Phase 5: Community Growth | Hosting community events, establishing workshops for teaching, and establishing university partnerships. |

<b>Table 2.</b> DataNexus: Phases of Development.

</div>

While the roadmap is important for establishing DataNexus, ensuring long-term 
sustainability of the project is equally important. As a community-driven platform, DataNexus 
relies on both technical infrastructure and community participation to ensure the platform 
remains operational. As the project grows, we will need to take into account possible costs in 
technical costs such as increasing storage requirements, maintenance of new tools, and operating 
expenses of the project. Possible methods in addressing these costs can be the implementation of 
voluntary community donations to help keep the platform running as it will alleviate some of the 
financial costs. 

In addition, maintaining an active community is important in the sustainability of 
DataNexus to ensure that datasets continued to be contributed, reviewed, and maintained on the 
platform. The plan for long-term sustainability of the community is to form partnerships with 
universities and host workshops. Partnerships with universities allows DataNexus to host real 
events where the community can reach a new audience. Additionally, workshops can also be 
hosted where contributors of the project can teach data science skills while also encourage 
participants to become contributors of the platform while exposing more people to the project. 

### Conclusion      

Public data has the potential to provide valuable opportunities for individuals interested 
in learning from and working with real-world data. However, it is often that individuals without 
the necessary technical knowledge face obstacles when it comes to retrieving, preparing, and 
discovering data. DataNexus aims to address these challenges by creating a community-driven 
platform where individuals can collaborate to make public data more accessible.  

Through the platform’s data request system, community contributors, and a centralized 
library of datasets, DataNexus provides an opportunity and platform for people with varying 
levels of technical expertise to participate in making data accessible. Furthermore, applying 
project management principles such as managing technical debt, workflow mapping, and 
community building. By applying these principles, we can establish a clear plan for developing 
and ensuring long-term sustainability of the platform. Ultimately, DataNexus is a platform with 
the goal of not just being another platform that stores datasets, but a platform that builds 
community where people can contribute and collaborate to make public data more accessible.

---
### References     

Alicea, B. (2026). Unit 2: Community Building [PowerPoint Slides.]. School of 
Information Sciences, University of Illinois Urbana-Champaign 

Wu, M., Psomopoulos, F., Khalsa, S. J., & de Waard, A. (2019). Data discovery 
paradigms: User requirements and recommendations for data repositories. Data Science Journal, 
18(1), 3-3. https://doi.org/10.5334/dsj-2019-003
