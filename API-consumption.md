# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you must include an auxiliary service that interacts with your API (and possibly the client). 

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 30 points)</strong>
</summary>

<bloquote>
You can get a maximum of 30 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
:pencil2: *The RefOnRecord Web Client is a browser-based single-page application (SPA) that provides a complete graphical interface for the RefOnRecord Resume Verifier REST API.
Goal: Job seekers need a way to build structured, verifiable resumes where former colleagues or managers can independently confirm past work experiences. A verified resume is significantly more trustworthy to recruiters than a self-written one. The client makes this process accessible to any user with a browser*

---

### Functional requirements




---

# Use Case Descriptions

## UC1 — Register Account
A new user fills in email, username, and password.  
The client calls `POST /api/users/`.  
On success, a toast notification confirms registration and the login tab is shown.


## UC2 — Login / Logout
The user logs in using email and password via `POST /api/auth/login/`.  
The returned JWT is stored in `localStorage` and attached to all subsequent requests.  

Logout calls `DELETE /api/auth/logout/` to invalidate the token server-side.


## UC3 — Manage Resume Projects
After login, the user sees a dashboard of project cards (`GET /api/users/{uid}/projects/`).  

They can:
- Create a new project (`POST`)
- Edit an existing project (`PUT`)
- Delete a project (`DELETE`)  

A confirmation dialog prevents accidental deletion.


## UC4 — Manage Work Experiences
Inside a project, the user navigates to the **Experiences** tab.  

They can:
- Add (`POST`)
- Edit (`PUT`)
- Delete (`DELETE`) work experience entries  

Each entry shows a verification status badge.  
The list auto-refreshes every 30 seconds if there are pending verifications.


## UC5 — Request Employment Verification
On an experience card, the user opens the **Verifications** modal.  

They:
- Enter verifier name, position, and email  
- Submit via `POST /verification-requests/`  

The API sends the verifier an email with a one-click confirm/reject link.


## UC6 — View Verification Status
The verification modal displays:
- Status (pending / verified / rejected)
- Response timestamp
- Optional verifier comments


## UC7 — Share Resume
In the **Share Links** tab, the user can:
- Create a share link (`POST /shares/`)
- Automatically copy the generated URL (`index.html#share/{token}`)  
- View or delete existing links  


## UC8 — View Public Resume (Recruiter)
Anyone with the share link can:
- Open the resume in a browser  
- The client detects `#share/{token}`  
- Calls `GET /api/shares/{token}/` (no authentication required)  

The resume is rendered with verification badges.  
A **Print** button uses print-optimized CSS for exporting.

---


:pencil2: *Draw your diagram here including a discussion of use cases*

---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---
<img width="1360" height="1156" alt="vfbdfbfdg" src="https://github.com/user-attachments/assets/bf2f9c8b-0ce4-49d0-b13b-c6543902b6cf" />

 
---

### Screen workflow

<img width="1920" height="1080" alt="Switchable Tabs Sign Up and Login" src="https://github.com/user-attachments/assets/d77d3612-7381-4779-938c-ac3fd9ce47c0" />


## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *

<img width="1094" height="631" alt="Screenshot 2026-04-27 at 22 04 40" src="https://github.com/user-attachments/assets/88d29974-f524-479c-8cec-005bca51629c" />
<img width="1414" height="626" alt="Screenshot 2026-04-27 at 22 06 16" src="https://github.com/user-attachments/assets/857a46ff-8d53-49b9-a9bd-fe598e096ae1" />
<img width="1414" height="674" alt="Screenshot 2026-04-27 at 22 08 14" src="https://github.com/user-attachments/assets/9e57adc7-ea21-4b4f-9e2b-99f48ab98034" />
<img width="1414" height="674" alt="Screenshot 2026-04-27 at 22 08 29" src="https://github.com/user-attachments/assets/4031adac-54be-4b1f-86af-123b6d88a38f" />

<img width="1414" height="674" alt="Screenshot 2026-04-27 at 22 08 40" src="https://github.com/user-attachments/assets/289490a6-6e6d-4fa0-9fac-01851291bd5f" />

---




# Auxiliary Service


## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 

</bloquote>

</details>

---

:pencil2: *The **Verification Reminder Service** (`reminder_service/service.py`) is an
autonomous microservice that runs as a separate process alongside the main
RefOnRecord API. It has no user interface and is never called by the client
directly.

**Goals**

1. **Reminder emails** — periodically polls the main API for verification
   requests that have been `pending` for more than a configurable number of
   days (default: 7). For each unseen request it sends a reminder email to
   the verifier via the Maileroo transactional email API and records that
   the reminder was sent in a local SQLite database so the verifier receives
   at most one reminder per request.

2. **Token expiry** — on the same schedule it queries the API for pending
   requests whose token has passed its expiry date and automatically
   PATCHes their status to `expired`, freeing the resume owner to re-send
   a fresh verification request.

**Interaction with the API**

The service authenticates to the main API using a pre-shared M2M key
(`X-API-Key` header). It uses two existing API endpoints:

- `GET /api/verification-requests/?status=pending&older_than=N` — fetch
  requests that need a reminder
- `PATCH /api/verification-requests/{id}/` — mark a request as expired

**REST API of the service itself**

The service also exposes its own small Flask REST API on port 5001 so
operators can inspect scheduler state and trigger jobs manually without
restarting the process. All `/api/*` endpoints require an
`X-Service-Key` header. The Swagger UI for this API is served from
`reminder_service/docs/`.
*

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

:pencil2: *Put your diagram here*
```
  ┌───────────────────────────────────────────────────────────────┐
  │                  Resume Owner's Browser                       │
  │              (client/index.html  +  app.js)                   │
  └──────────────────────┬────────────────────────────────────────┘
                         │  HTTP  ·  Authorization: Bearer <JWT>
                         │  GET / POST / PATCH / DELETE /api/…
                         ▼
  ┌───────────────────────────────────────────────────────────────┐
  │           RefOnRecord Main API  (port 5000)                   │
  │           resumeverifier — Flask + SQLAlchemy                 │
  │                                                               │
  │   /api/users/            /api/projects/                       │
  │   /api/experiences/      /api/verification-requests/          │
  │   /api/shares/           /api/verify/<token>  (verifier link) │
  └───────────────┬──────────────────────┬────────────────────────┘
                  │                      │
    HTTP · X-API-Key                     │ HTTP · X-API-Key
    GET  pending VRs                     │ PATCH status=expired
                  │                      │
                  ▼                      ▼
  ┌───────────────────────────────────────────────────────────────┐
  │        Reminder Service  (port 5001)                          │
  │        reminder_service/service.py                            │
  │                                                               │
  │  APScheduler (BackgroundScheduler)                            │
  │  ├─ send_reminders()   every POLL_INTERVAL seconds            │
  │  │    GET /api/verification-requests/?status=pending          │
  │  │                    &older_than=REMINDER_DAYS               │
  │  │    → skip if already in reminders.db                       │
  │  │    → send email via Maileroo HTTP API                      │
  │  │    → record request_id in reminders.db                     │
  │  │                                                            │
  │  └─ expire_stale()     every POLL_INTERVAL seconds            │
  │       GET /api/verification-requests/?status=pending          │
  │                       &expired=true                           │
  │       PATCH /api/verification-requests/{id}/                  │
  │             {"status": "expired"}                             │
  │                                                               │
  │  Flask REST API (port 5001)  ·  X-Service-Key auth            │
  │   GET  /health                  — liveness probe              │
  │   GET  /api/status              — scheduler state + stats     │
  │   GET  /api/reminders           — sent-reminder log           │
  │   POST /api/jobs/reminders/run  — trigger job manually        │
  │   POST /api/jobs/expiry/run     — trigger job manually        │
  │                                                               │
  │  Local SQLite  (reminders.db)                                 │
  │  ┌──────────────────────────────┐                             │
  │  │ sent_reminders               │                             │
  │  │  request_id  │  reminded_at  │                             │
  │  └──────────────────────────────┘                             │
  └──────────────────────┬────────────────────────────────────────┘
                         │  HTTPS · X-API-Key: SENDING_API_KEY
                         │  POST https://smtp.maileroo.com/send
                         ▼
  ┌───────────────────────────────────────────────────────────────┐
  │              Maileroo  (external email provider)              │
  └──────────────────────┬────────────────────────────────────────┘
                         │  reminder email
                         ▼
                   Verifier's inbox
                   (link → /api/verify/<token>?action=verified|rejected)
```

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Auxilary service| Sillah Babar| 8 hr| 
|Wireframing |Fajr Naveed| 6 hr| 
|Deployment client| Faisal Khan|1 hr| 
|Client|Faisal Khan|3 hr| 
|Documentation|all| 3 hr| 

## Reflections
## Sillah Babar
One thing that surprised me was how much the auxiliary service behaved like
a real production microservice even at this small scale. It has its own
database (reminders.db) completely separate from the main API's database,
its own authentication scheme (X-Service-Key instead of JWT), and its own
OpenAPI specification. The two services never share a database connection or
import each other's code the only way they communicate is over HTTP using
the M2M API key. This forced me to think about what happens when the main
API is temporarily down: the reminder service just logs the error and waits
for the next scheduled run rather than crashing. That kind of fault tolerance
is something I would not have thought about if the reminder logic had just
been a function inside the main API.

### What I would do differently

   Design the auxiliary service as a service from the start, not a script.
   The original reminder logic was a simple Python script with a 
   BlockingScheduler — it ran, did its job, and blocked the terminal. 
   Converting it into a Flask REST API later meant rewriting the scheduler 
   type (BlockingScheduler to BackgroundScheduler), reorganising all the 
   imports to satisfy Pylint, and adding threading locks that were never 
   needed in a single-threaded script. None of this was difficult in 
   isolation, but each change introduced a new problem to debug. If I had 
   started with the mindset that this was a service, something that runs 
   permanently, exposes endpoints, and needs to be observable  the 
   architecture would have been right from the first line of code.
