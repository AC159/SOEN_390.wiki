# Sprint 1 Deliverables

## User Stories Backlog

## Release Plan

## Software Architecture Document

### Domain Model Analysis

### Use Case Analysis

![Use Case Diagram](https://github.com/AC159/SOEN_390/blob/master/img/UseCaseDiagram.png)

## Risk Assessment & Risk Management Plan

### Version History

Table 1: Version history of the Risk Management Plan of CoviCare
| Version # | Implemented By | Reason |
|------|-----------------|------------|
| 1.0  | Anastassy Cap & Zain Khan | Initial Risk Management Plan for Sprint 1 |

### INTRODUCTION
**PURPOSE OF THE RISK MANAGEMENT PLAN**

Risks represent an outcome together with an associated probability that could impact the project positively or negatively. The risk management plan will emphasize on the negative risks for the CoviCare application since they have the ability to make a project arrive to completion or make the project fail at release and thus wasting budget and resources.

The purpose of a risk management plan is to clearly state and analyze the potential risks associated with the CoviCare application. This document will state the steps performed to identify, analyze and manage risks. The project team and the product owner will be able to refer to this document to be updated on the strategies used to mitigate all risk scenarios. 

### RISK MANAGEMENT PROCEDURE
**PROCESS**

The project team will brainstorm at the beginning of each sprint to analyze and determine the potential risks that might affect the current sprint. Long-term risks at the product level will need to be identified at the beginning of the project and further refined as the team arrives closer to the end of the project. Other risks that are related to the development process of the CoviCare application will need to be continually updated throughout the project lifecycle. These include technological, economic, personnel and requirements risks.

The product owner will ensure that risks are managed and kept into account throughout the development of the project so as to minimize their negative impact on the overall product and the development process. The following sections will dive deeper into the identification, analysis and mitigation of the risks in this project.

**RISK IDENTIFICATION**

Risk identification will involve all the development team and the product owner and risks will be identified by category such as economic, environmental, legal, social and technical risks. These risks will be compiled in a table in the following section and assigned a probability and an outcome. Furthermore, a list of corresponding mitigation strategies will be defined to reduce the probability and impact of the identified risks.


**RISK ANALYSIS**

All risks identified as part of the project need to be qualitatively ranked in order to determine their priority. This will allow the team to focus on key risks and discard low-probability risks.
Qualitative Risk Analysis

Here is a breakdown of how probabilities will be assigned to risks in the project. Their corresponding impacts will also be defined in a qualitative manner.

**Probability**

* High – Greater than 70% probability of occurrence
* Medium – Between 30% and 70% probability of occurrence
* Low – Below 30% probability of occurrence

**Impact**

* High – High impact on the project cost, schedule or performance
* Medium – Medium impact on the project cost, schedule or performance
* Low – Low impact on the project cost, schedule or performance

| Probability\Impact | Low  | Medium | High |
|--------------------|------|--------|------|
| **Low**  | low  | low  | medium  |
| **Medium** | low  |  medium |  high |
| **High** |  medium |  high |  high |

**RISK RESPONSE PLANNING**

A mitigation strategy will be developed for medium and high probability risks in the project. The development and maintenance of these risks will be attributed to corresponding team members whose portion of the project the risk will impact the most. This will ensure that risks are taken seriously and are actively monitored as the project progresses.
Here is the list of possible mitigation strategies that can be taken for major risks:

* Avoidance: eliminate the cause of the risk
* Mitigation: Identify ways to reduce the probability of the risk
* Acceptance: Accept the risk
* Transfer: make someone else responsible for the risk

**RISK MONITORING, CONTROLLING, AND REPORTING**

The risk management plan will be updated throughout the project lifecycle. At the beginning of each sprint, the list of risks will be analyzed and re-prioritized if need be. A session with the project team will be scheduled in order to determine the key risk factors for the coming sprint and a list of corresponding mitigation strategies will be developed to keep the probability of the risks and their impact on the project as low as possible.

### RISKS AND MITIGATION STRATEGIES

This section presents the list of risks that were identified to the current sprint and their corresponding mitigation strategies.

Table 1: List of risks together with their qualitative probability and their corresponding impact on the project.

| Risk  | Description  | Probability  | Impact on project  |
|---|---|---|---|
| 1. High Market competition  | Less users will use the application as users are not likely to change from one application to the other  |  High | High  |
| 2. Low application testing |Time constraints will not allow for in-depth testing of the application with test coverage (unit testing/integration testing) | Medium-high |Low-Medium  |
| 3. Quality of delivered product  | Client satisfaction will be lower and perhaps less users will use the application  |  Medium | Medium  |
| 4. Badly designed user interface  | Users will have trouble finding their way on the website and there will be a lower customer satisfaction  | Low  | Medium  |
| 5. Application performance shortfalls  | Unavailability of the system, low customer satisfaction.  | Low  |  Medium |
| 6. Leaking of sensitive patient info  | Uproar by user base, less trust in CoviCare, users would look to alternatives  | Low  | High  |
|7. Browser incompatibility | The application might not look good on different web browsers |Medium | Medium |

In order to diminish the risk associated with the CoviCare application, a set of mitigation strategies need to be developed to increase the project’s viability. Risks with high probabilities were dealt with first and risks with low/medium probabilities were avoided for the current sprint.

Table 2: Mitigation strategies for risks listed in table 1

| Risk ID  | Description  | Resolved in sprint  | Strategy  |
|---|---|---|---|
| 1  | Less users will use the application as users are not likely to change from one application to the other  |   | Transfer: The risk of high market competition is a serious threat to this web application since covid tracking applications already exist from the Canadian government which provide several information concerning the virus and the state of the pandemic. A marketing campaign will need to be done in order to make potential users aware of such a product.   |
| 2 | Time constraints will not allow for in-depth testing of the application with test coverage (unit testing/integration testing) |  | Mitigate: Pull requests will not be merged until testing is made. Code reviews will ensure that the code is tested appropriately.  |
| 3  | Client satisfaction will be lower and perhaps less users will use the application  |   | Mitigate: A good product quality can be achieved by producing incremental delivery of the software and by extensive testing of all the modules, subsystems and components of the application.  |
| 4 | Users will have trouble finding their way on the website and there will be a lower customer satisfaction  | Sprint 1  | Following survey data on user-preferred user interfaces will be a key factor in Covicare’s user interface. Following user interface trends of successful websites will also help mitigate this risk.  |
| 5 | Unavailability of the system, low customer satisfaction.  |   |  Transfer: Having distributed servers as well as backup servers will lower the risk of the website being down. Additionally, light frameworks will be used to optimally reduce rendering times, so the customer does not have to wait long loading times. Deploy the application on services such as google cloud, heroku, etc. |
| 6 | Uproar by user base, less trust in CoviCare, users would look to alternatives  |   | Improved password authentication and multiple levels of encryption will reduce the likelihood of sensitive data being leaked and accessible to hackers.  |
| 7 | The application might not look good on different web browsers | | Accept the risk for the time being since the team needs to focus on delivering core functionalities. Incompatibility issues will be resolved later in the project lifecycle. |

## UI prototypes

## Testing Plan

## Running prototype
