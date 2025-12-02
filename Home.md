![Skills Manager](https://github.com/devobagmbh/skillsmanager/raw/main/skillsManager/static/skillsManager/skillsManagerLogo.png)

Welcome to the Skills Manager user documentation!

This Wiki contains all the information you need to use the features of Skills Manager in your organization.

# What is Skills Manager?

Skills Manager was created as a management tool for agencies that sell consultants with a certain skill set to their customers for general work of specific projects.

To have a better understanding of the different skills available in the agency, Skills Manager is used to store the different profiles of the consultants, their skills and certificates they acquired.

Additionally, Skills Manager can store the assignments to different customers and projects.

For sales persons, Skills Manager offers a skill-based search to find the best consultant for a given set of skill requirements and through its CV exporter, Skills Manager can export PDF reports of the consultant profiles, designed to fit the default layout of the agency and ready to be sent to potential customers.

# Features

* Management of profiles for consultants
* Management of skills
  * Dependent Skills
  * Level of expertise per skill and profile
  * Level of preference per skill and profile
* Management of certificates from different vendors
  * Assigment to profiles with time frame
  * Support for hosting a certificate file per profile and certificate
* Management of customers and projects
  * Assignment of profiles to projects with the relevant skills used during the project
  * Customer and project logs
* Skill search to find the best consultant for a requirement
* CV to PDF exporter based on Jinja HTML templates
* Log in locally or using Azure EntraID

# How can Skills Manager be used?

Skills Manager is a simple web app based on [Django](https://djangoproject.com) and [Iommi](https://iommi.rocks) that is served either on an ASGI or WSGI server or using a container engine. A Helm chart to deploy Skills Manager on Kubernetes is also provided.

For more details about hosting Skills Manager, please refer to the [technical documentation](https://github.com/devobagmbh/skillsmanager/blob/main/README.md).

# Getting started

To use Skills Manager, visit its Web URL as provided by your tech team (e.g. https://skills.company.com). You will be asked to log in to be able to work on Skills Manager.

Afterwards, find the following menu items:

<img width="272" height="456" alt="Menu items" src="https://github.com/user-attachments/assets/e3c25acd-3fbb-4b65-9046-b57cc0acf859" />

* Home - Home page
* [CV - CV exporter](./CV‐Exporter)
* [Search - Skill search](./SkillSearch)
* [Profiles - Profile management with Skill, Certificate, and project assignment](./Profiles)
* [Skills - Skills management](./Skills)
* [Certificates - Certificates management](./Certificates)
* [Projects - Customer and Project management](./Projects)
* [Templates - Template management for the CV exporter](./Templates)

Additionally, you will find logout and change password, depending on your authentication configuration.

Click on the topics here or on the sidebar to learn more about them.