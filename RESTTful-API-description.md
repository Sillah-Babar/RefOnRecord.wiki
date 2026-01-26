# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: *# Resume Verifier Web API

The **Resume Verifier Web API** offers functionality to create, manage, and verify professional resumes through a third-party authentication system. The API enables users to build structured resumes where work experiences can be independently verified by former colleagues or supervisors via secure email-based verification workflows.

The main functionality exposed includes:  
- User registration and authentication  
- Resume project management (CRUD operations)  
- Work experience management with verification requests  
- Secure resume sharing through token-based links  

This API exists as a core component of a larger professional credentialing ecosystem. In this architecture:  

- **Email Service:** A separate microservice consumes verification requests from the API and handles actual email delivery to verifiers using providers like SendGrid or Amazon SES  
- **PDF Generation Service:** Converts resume data (fetched from the API) into professionally formatted PDF documents in various templates  
- **Frontend Web Application:** A React/Vue SPA that provides the user interface for resume creation, consuming all CRUD endpoints  
- **Chrome Extension:** Integrates with LinkedIn profiles, cross-referencing work experiences against verified data in the API  

The Resume Verifier API is responsible solely for maintaining the integrity of resume data, managing verification state, and providing secure access control through share tokens. Other components in the ecosystem rely on this API as the single source of truth for verified professional credentials.
*

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: *# Resume Verifier API - Core Concepts

The Resume Verifier API is built around five main concepts:

**User:** Represents a registered account holder in the system. Each user has unique credentials (email, username, password), contact information (phone number), and account metadata (tier level: normal or premium, creation date). A user can own multiple resume projects and manages their own authentication sessions. Users are the primary actors who create and control access to their professional information.

**Resume Project:** A complete resume instance owned by a user. Each project has a unique name, follows a specific template style (classic, modern, minimal), and contains both static information (phone number, social media links like LinkedIn, GitHub, personal website) and dynamic sections. Dynamic information includes current employment status (employed/unemployed, current company) and education details stored as structured JSON. A user can create multiple resume projects (e.g., one for software engineering roles, another for project management). Each resume project may contain zero or more work experiences.

**Experience:** Represents a single work history entry within a resume project. Each experience records the position title, employment duration (start date and end date, where end date is null for current positions), and a description of responsibilities. Critically, each experience has a verification status that can be: not_requested (default), pending (verification email sent but not responded), verified (confirmed by verifier), or rejected (denied by verifier). An experience may have zero or more verification requests associated with it.

**Verification Request:** A pending or completed request to authenticate a work experience. When created, it contains the verifier's information (name, position title, and work email address), a unique cryptographic verification token (used in the email link), the request timestamp, and expiration date for the token. Once a verifier responds, the request captures their decision (verified/rejected), optional comment explaining their decision, and response timestamp. Each verification request is linked to exactly one experience. The verification token ensures that only the intended verifier can respond to the request, providing security against fraudulent verifications.

**Share Link:** A secure, shareable access token that grants external users (recruiters, hiring managers) ability to view a resume project without requiring authentication. Each share link is associated with one resume project and contains a unique share token, optional recipient email address (for tracking), access type (view-only or edit permissions for premium users), and optional expiration date. Share links may also include custom email subject and message content if the resume owner chooses to send it directly via the API. The API tracks view count for analytics purposes.

**Session:** Manages user authentication state. Each session is tied to a user account and contains an authentication token (JWT or similar), creation and expiration timestamps. Sessions enable stateless authentication across multiple client requests.

**Relationships:**  
One User can own zero or more Resume Projects (1:N)  
One Resume Project contains zero or more Experiences (1:N)  
One Experience can have zero or more Verification Requests (1:N)  
One Resume Project can have zero or more Share Links (1:N)  
One User can have zero or more active Sessions (1:N)

---

## Diagram

![Resume Verifier API - Core Concepts](![alt](https://unioulu-my.sharepoint.com/:i:/g/personal/sbabar25_student_oulu_fi/IQClaA0qb1jGSIOCc4zm3JLRAcCGa-mI1qvmxLGMm6P-Q6M?e=BAld6w))

*

---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: *Write your text here*



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: *Write your text here*

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 