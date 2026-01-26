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

[Diagram](https://unioulu-my.sharepoint.com/:i:/g/personal/sbabar25_student_oulu_fi/IQClaA0qb1jGSIOCc4zm3JLRAcCGa-mI1qvmxLGMm6P-Q6M?e=e3XPbx)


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

:pencil2: *
# Resume Verifier API Clients and Services

## Client 1: Resume Builder Web Application (Human-Usable Client)

**Functionality Provided:**  
A single-page application (SPA) that provides an intuitive drag-and-drop interface for job seekers to create, customize, and share professional resumes with built-in verification workflows.

**How It Uses the Web API:**  
The web application is a comprehensive client that utilizes nearly all API endpoints:

**User Management:**  
When a new user arrives, the app calls `POST /api/auth/register` with email, username, and password to create an account. Returning users authenticate via `POST /api/auth/login`, which returns a JWT token stored in the browser's memory (not localStorage for security). The app includes this token in the Authorization header of all subsequent requests.

**Resume Project Management:**  
After login, the app fetches all user's resumes by calling `GET /api/users/{userId}/projects`, displaying them as cards on a dashboard. When creating a new resume, it calls `POST /api/projects` with the project name and template style. Users can update resume details (LinkedIn URL, phone number, current company) via `PUT /api/projects/{projectId}` and delete unwanted resumes with `DELETE /api/projects/{projectId}`.

**Experience Management:**  
Within a resume editor, users add work experiences by calling `POST /api/projects/{projectId}/experiences` with company name, position, dates, and description. The app displays all experiences for a project by calling `GET /api/projects/{projectId}/experiences`. Users can edit experiences via `PUT /api/experiences/{experienceId}` or remove them with `DELETE /api/experiences/{experienceId}`.

**Verification Workflow:**  
When a user wants to verify an experience, they click a "Request Verification" button which opens a modal to enter verifier details (name, position, email). The app then calls `POST /api/experiences/{experienceId}/verification-requests` with this data. The API creates a verification request and triggers the email service (separate microservice) to send the verification email. The app periodically polls `GET /api/experiences/{experienceId}/verification-requests` to check if the verifier has responded and updates the UI to show verified/rejected status with any comments.

**Resume Sharing:**  
Users can share their resume by clicking a "Share" button, which calls `POST /api/projects/{projectId}/shares` with optional recipient email and custom message. The API returns a share token, and the app displays a shareable link like `https://resumeverifier.com/view/{shareToken}`. If the user provided an email, the API coordinates with the email service to send the link directly.

**Public Resume Viewing:**  
When someone opens a share link, the app calls `GET /api/shares/{shareToken}` to retrieve the complete resume data (project details, all experiences with verification status, verifier comments). The API increments the view count automatically. The app renders this as a read-only, professionally formatted resume page.

**Example User Flow:**  
User registers → `POST /api/auth/register`  
Creates "Software Engineer Resume" → `POST /api/projects`  
Adds experience at "Google" → `POST /api/projects/123/experiences`  
Requests verification from manager → `POST /api/experiences/456/verification-requests`  
Shares with recruiter → `POST /api/projects/123/shares` → receives link  
Recruiter opens link → `GET /api/shares/abc123token`

---

## Service 2: Background Verification Reminder Service (Machine-to-Machine Service)

**Functionality Provided:**  
An automated microservice that monitors pending verification requests and sends reminder emails to verifiers who haven't responded within a specified timeframe (e.g., 7 days), increasing verification completion rates.

**How It Uses the Web API:**  
This service operates independently without human interaction:

**Scheduled Polling:**  
Every 15 min, a cron job triggers the service to call `GET /api/verification-requests?status=pending&olderThan=7days` to retrieve all verification requests that are still pending and were sent more than 7 days ago.

**Filtering Unreminded Requests:**  
The service maintains its own database of which requests have already received reminder emails. It cross-references the API results against this database to identify requests that haven't been reminded yet.

**Fetching Complete Request Details:**  
For each unreminded request, the service calls `GET /api/verification-requests/{requestId}` to retrieve complete details including the verifier's email, name, the verification token, and the associated experience details.

**Fetching Context Information:**  
To provide context in the reminder email, the service calls `GET /api/experiences/{experienceId}` to get the company name and position title, and `GET /api/projects/{projectId}` to get the resume owner's name.

**Sending Reminder Email:**  
Using the gathered information, the service composes a reminder email with a message like:  
*"You received a verification request 7 days ago from [User Name] regarding their role as [Position] at [Company]. Please take a moment to verify: [link with token]"*.  
The service sends this through its own email infrastructure (SendGrid, SES, etc.).

**Recording Reminder Sent:**  
After successfully sending the reminder, the service records this in its own database to avoid sending duplicate reminders.

**Additional Functionality:**  
The service also handles expiration management: It queries `GET /api/verification-requests?status=pending&expired=true` to find requests where the token has expired (typically after 30 days). It then calls `PATCH /api/verification-requests/{requestId}` with `{status: "expired"}` to update the status, allowing users to send fresh verification requests if needed.

**Value Provided:**  
This service increases verification completion rates by 30-40% (typical in email reminder systems), improves user satisfaction by automating follow-ups, and maintains data hygiene by marking expired requests. It demonstrates how the API enables automated workflow management without requiring modifications to the core API logic.

---

## Service 3: PDF Generation and Export Service (Machine-to-Machine Service)

**Functionality Provided:**  
A dedicated microservice that transforms resume data from the Resume Verifier API into professionally formatted, downloadable PDF documents. The service supports multiple template formats (Classic, Modern, Minimal) and handles the complex task of document generation, typography, layout optimization, and verification badge rendering.

**How It Uses the Web API:**  
This service acts as a document rendering engine that consumes resume data and produces print-ready PDFs:

**Receiving Export Requests:**  
The service exposes its own endpoint (e.g., `POST /pdf-service/generate`) that accepts requests containing a resume project ID and desired template format. These requests typically originate from the main web application when users click "Download as PDF" or "Export Resume".

**Authentication and Authorization:**  
When receiving an export request, the service includes the user's authentication token (received from the web app) and calls `GET /api/projects/{projectId}` with the Authorization header. This ensures that only the resume owner or someone with a valid share token can generate PDFs of a resume, maintaining access control.

**Fetching Complete Resume Data:**  
The service makes multiple API calls to gather all necessary data:  
`GET /api/projects/{projectId}` - Retrieves basic project information (name, contact details, LinkedIn URL, education details, employment status)  
`GET /api/projects/{projectId}/experiences` - Fetches all work experiences with their verification status  
For each verified experience, calls `GET /api/experiences/{experienceId}/verification-requests?status=verified` to retrieve verifier details (name, position, comment) for inclusion in the PDF

*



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



:pencil2: *# Similar API: Checkr API (Employment Verification Service)

**URL:** [https://docs.checkr.com/](https://docs.checkr.com/)

**Functionality Provided:**  
Checkr is a background check platform that provides APIs for employment verification, identity verification, and criminal background checks. The Checkr API allows clients to programmatically create verification requests, retrieve verification reports, and manage candidate consent workflows.

**Key features of the Checkr API include:**  
- Candidate Management: Create and manage candidate profiles with personal information  
- Background Check Requests: Initiate various types of background checks (employment verification, education verification, criminal records, motor vehicle records)  
- Report Retrieval: Fetch completed verification reports with detailed findings  
- Webhook Notifications: Receive real-time updates when verification status changes  
- Document Upload: Allow candidates to upload supporting documents (W2s, pay stubs)  

**The API uses RESTful endpoints like:**  
- `POST /v1/candidates` - Create a new candidate  
- `POST /v1/invitations` - Send verification request to a candidate  
- `GET /v1/reports/{id}` - Retrieve a completed verification report  
- `POST /v1/screenings` - Initiate a background screening  

**API Classification:**  
The Checkr API is a CRUD-style RESTful API with some hypermedia elements.

**Justification:**  
- **RESTful Resource Design:** The API exposes clear resources (candidates, reports, screenings, invitations) accessible via standard HTTP methods (GET, POST, PATCH, DELETE)  
- **CRUD Operations:** Most endpoints follow standard Create-Read-Update-Delete patterns (e.g., creating candidates, retrieving reports, updating candidate information)  
- **JSON Representations:** All resources are represented as JSON objects with consistent structure  
- **Stateless Operations:** Each request contains all necessary information (authenticated via API key in headers)  
- **Limited Hypermedia:** While primarily CRUD-focused, some responses include URLs to related resources (e.g., a candidate response includes a URL to their reports), showing some HATEOAS influence, but it doesn't fully embrace hypermedia-driven workflows  
- **Not Pure RPC:** Unlike RPC APIs, Checkr uses resource-oriented URLs (`/candidates`, `/reports`) rather than action-oriented endpoints (`/createCandidate`, `/fetchReport`)  

**The API is not "pure REST" or "hypermedia-driven" because:**  
- It doesn't provide comprehensive link relations for state transitions  
- Clients need prior knowledge of URL structures rather than discovering them through links  
- Documentation is required to understand available operations rather than the API being self-descriptive  

---

## Example Client Using This API: Greenhouse (Applicant Tracking System)

Greenhouse is a popular recruiting platform that integrates with Checkr's API to streamline background checks during the hiring process.

**How Greenhouse Uses the Checkr API:**  
- **Automated Check Initiation:** When a candidate reaches the "Offer Extended" stage in Greenhouse, the platform automatically calls `POST /v1/candidates` to create a candidate profile in Checkr, then calls `POST /v1/invitations` to send a background check request to the candidate's email.  
- **Status Monitoring:** Greenhouse registers a webhook URL with Checkr (via `POST /v1/webhooks`) to receive real-time updates. When Checkr completes a background check, it sends a webhook notification to Greenhouse, which automatically updates the candidate's status in the recruiting pipeline.  
- **Report Viewing:** Recruiters can view background check results directly within the Greenhouse interface. When they click "View Background Check", Greenhouse calls `GET /v1/reports/{reportId}` and displays the results in a formatted panel without requiring the recruiter to log into Checkr separately.  
- **Compliance Management:** Greenhouse uses `GET /v1/screenings/{id}` to retrieve screening metadata and ensure compliance with FCRA (Fair Credit Reporting Act) requirements, automatically storing consent forms and adverse action notices.  

**Value to Greenhouse Users:**  
This integration eliminates manual data entry, reduces time-to-hire by 3-5 days, ensures compliance with background check regulations, and provides hiring managers with a unified dashboard for all candidate information.
*

---


## Resources allocation
# Task Breakdown

| Task                           | Student        | Estimated Time |
|--------------------------------|----------------|----------------|
| API Overview & Description      | Sillah Babar   | 3 hours        |
| Main Concepts & Diagram         | Faisal Khan    | 4 hours        |
| API Uses - Client Description   | Sillah Babar   | 3 hours        |
| API Uses - Service Description  | Faisal Khan    | 2 hours        |
| Related Work Research           | Fajr Naveed    | 4 hours        |
| Review & Final Editing          | All team members | 2 hours      |

**Total Estimated Time:** 18 hours
