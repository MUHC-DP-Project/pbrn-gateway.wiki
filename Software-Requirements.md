##### Table of Contents  
[1) Introduction](#introduction)  
[2) Users](#users)  
[3) Platform](#platform)  
 

<a name="introduction"/>

## 1.Introduction
#### 1.1 Purpose
The purpose of this document is to present detailed explanation of McGill University Health Centre's facility to link researchers and health care professionals. It will explain the purpose and features of the project, who are the end-users, the platform and constraints under which system will operate.
#### 1.2 Scope of Project
This software system will be Linking Researchers and Healthcare Professionals System for a Department of Family Medicine(DOFM) at McGill University. It will be used to link researchers in DOFM with the healthcare professionals in 10 university primary care clinic. This system is designed to increase research activity of healthcare professionals as well as providing researchers more opportunity for practise based project.  System will also act as a tracking tool for the researches, making it easier to keep track of the progress. System will be used to keep track of all the research going on within each primary care clinic.

More specifically, this system is designed to let researchers, healthcare professionals find easily other researchers and healthcare professionals they need for their research. Software will facilitate project progress between them easily by showing the project details and specified milestones. It will make easier for clinics to keep track of every ongoing research, allocate resources accordingly.
<a name="users"/>
## 2.User
#### 2.1 User Types
##### Researchers
They are researchers working at Department of Family Medicine(DOFM). They need practise-relevant information for their research thus in need of data collection working together with healthcare professionals in care clinics. They will use this system to find the professional or any other researcher interested in the research.
##### Healthcare Professionals
They are doctors, nurses, physicians etc. working in university primary care clinics. They work with patients on daily bases but also some of them are doing research. They will use the system to get help from researchers or other healthcare professionals for their research. They will also be helping researchers for their evidence-based research.
##### Residents
They are people whom completed medical school and pursuing on a specialty program. They are doing researches in primary care clinics but they need to have healthcare professional or researchers assigned to pursue with their research.
##### Clinic Manager
Person in charge of the clinic. Researches has to get approved by clinic manager in order to pursue. Clinic Manager will interact with the system to keep track of all the researches going on.
##### Administrator
Person in charge of every research posted is according to rules. Administrator can view all the researches and able to edit, delete them.
<a name="platform"/>
## 3.Platform and Tools
It will be a web application. Mostly used by users on their Laptop or Pc.

Backend
* Node Js 12.9.0
* Express
* Typescript
* TsLint

Travis CI

FrontEnd
* React JS

Testing
* Cucumber
* MochaJS
* Nightwatchjs
* Postman

## 4.Requirements
#### 4.1 Functional Requirements
#### 4.2 Non-Functional Requirements
## 5.Constraints
* All Residents should have researcher or healthcare professional attached for their research.
* Research should be approved by Clinic Manager in order to continue with next milestone.

