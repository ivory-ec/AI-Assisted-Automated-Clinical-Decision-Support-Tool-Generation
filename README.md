# AI-Assisted-Automated-Clinical-Decision-Support-Tool-Generation

## Introduction

Quality healthcare is fundamental to societal well-being and economic development. However, healthcare systems worldwide face increasing operational pressures, including rising patient demands, resource constraints, and administrative workloads [1]. The integration of automated technologies into clinical practice offers an opportunity to alleviate these pressures by reducing repetitive administrative tasks, streamlining workflows and providing clinicians with additional analytical support for informed decision-making. One such technology is Clinical Decision Support (CDS) Tools, which provide clinicians with evidence-based information and recommendations at the point of care [2]. These systems operate by referencing clinical guidelines and individual patient data, typically obtained from Electronic Health Records (EHRs), to support clinical decision-making [2]. Clinical guidelines are systematically developed, evidence-based recommendations that outline best practices for the prevention, diagnosis, and management of specific health conditions [3]. By integrating these recommendations with patient-specific information, CDS tools help clinicians make more consistent, informed, and appropriate clinical decisions.

## Aim

To develop an AI-assisted web application that automates the generation of Clinical Decision Support (CDS) tools using a software framework that supports the creation and execution of visual, data-driven plans.  The application will utilise LLM-based approaches to extract and interpret clinical information from existing guidelines, generate structured plans, and suggest appropriate predictive models or clinical risk scores based on available data and clinical context. The system will incorporate human review and support the execution of generated plans using synthetic patient data.

### Objectives

* To achieve the aim outlined above, the following objectives have been identified:


    - Conduct a literature review of existing Clinical Decision Support Tools, frameworks and technologies to identify current capabilities, limitations and opportunities for improvement.


    - Investigate a software framework to understand its architecture, functionality, and data driven plan structure, establishing how it can support the automated generation of CDS tools.


    - Research and evaluate LLM-based information extraction techniques to determine suitable approaches for extracting clinical knowledge, decision criteria, and recommendations from unstructured clinical guidelines.


    - Select clinical guidelines and manually construct corresponding data driven plans to establish reference implementations and understand how clinical knowledge can be represented within the framework.


    - Design and implement an AI-based pipeline capable of processing clinical guidelines and extracting relevant clinical information, conditions, and decision logic.


    - Develop a model catalogue containing simulated entities, including data sources, algorithms, predictive models, and clinical risk scores.


    - Implement an AI-assisted mechanism for suggesting appropriate predictive models, and risk scores based on the extracted clinical information and available data.


    - Generate structured, data driven plans using the extracted clinical logic and selected catalogue components with support from the researched software framework.


    - Develop a secure web-based user interface that allows healthcare professionals to upload clinical guidelines, review extracted information and inspect generated CDS tools before execution.


## Technical Specifications

### Frontend Technologies


- React - a JavaScript library used to develop the application's user interface and reusable components, allowing users to interact with the application's functionality.


- Typescript - used alongside React to improve code reliability and identify potential errors during development.


- TailwindCSS - A CSS framework used to style the application and create a consistent, responsive user interface.


### Backend Technologies


- Python + FastAPI - Python will be used to implement the application's backend functionality, including document processing, AI integration, and plan generation. FastAPI will provide the API endpoints that facilitate communication between the frontend and backend.


- LLM API - An external Large Language Model (LLM) API will be integrated to extract and interpret clinical information from uploaded guidelines, identify decision logic, and generate structured plan definitions.


- EASUL - The Embeddable AI and State-based Understandable Logic Toolkit will be integrated to support the construction, visualisation and execution of structured, data-driven plans.


### Database Layer:


- PostgreSQL - A relational database management system used to store application data, including user accounts, clinical guideline metadata, generated plans, catalogue components, and synthetic patient records.


- SQL Alchemy - A Python Object Relational Mapper (ORM) used to facilitate communication between the backend application and PostgreSQL, allowing database operations to be performed using Python objects.



