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

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-099c2fcc-7fff-99c1-a444-7769aa428c01"><p dir="ltr" style="line-height:1.38;background-color:#191a1b;margin-top:0pt;margin-bottom:2pt;padding:-1pt 0pt 0pt 0pt;"></p><div dir="ltr" style="margin-left:0pt;" align="left">
Feature | HTTP Method | API Resource
-- | -- | --
Register account | POST | /api/users/
Login | POST | /api/auth/login/
Logout | DELETE | /api/auth/logout/
List resume projects | GET | /api/users/{uid}/projects/
Create resume project | POST | /api/users/{uid}/projects/
Edit resume project | PUT | /api/users/{uid}/projects/{pid}/
Delete resume project | DELETE | /api/users/{uid}/projects/{pid}/
List work experiences | GET | /api/users/{uid}/projects/{pid}/experiences/
Add work experience | POST | /api/users/{uid}/projects/{pid}/experiences/
Edit work experience | PUT | /api/users/{uid}/projects/{pid}/experiences/{eid}/
Delete work experience | DELETE | /api/users/{uid}/projects/{pid}/experiences/{eid}/
View verification requests | GET | .../experiences/{eid}/verification-requests/
Request verification | POST | .../experiences/{eid}/verification-requests/
List share links | GET | /api/users/{uid}/projects/{pid}/shares/
Create share link | POST | /api/users/{uid}/projects/{pid}/shares/
Delete share link | DELETE | /api/users/{uid}/projects/{pid}/shares/{sid}/
View public resume | GET | /api/shares/{token}/

</div></b>
Use Case Diagram
┌─────────────────────────────────────────────────────────────────────┐
│                        RefOnRecord Client                           │
│                                                                     │
│  ┌──────────────┐    ┌─────────────────────────────────────────┐   │
│  │              │───▶│ Register Account                        │   │
│  │              │───▶│ Login / Logout                          │   │
│  │              │    └─────────────────────────────────────────┘   │
│  │              │                                                   │
│  │              │    ┌─────────────────────────────────────────┐   │
│  │              │───▶│ Create Resume Project                   │   │
│  │  Resume      │───▶│ Edit Resume Project                     │   │
│  │  Owner       │───▶│ Delete Resume Project                   │   │
│  │  (logged in) │    └─────────────────────────────────────────┘   │
│  │              │                                                   │
│  │              │    ┌─────────────────────────────────────────┐   │
│  │              │───▶│ Add Work Experience                     │   │
│  │              │───▶│ Edit Work Experience                    │   │
│  │              │───▶│ Delete Work Experience                  │   │
│  │              │───▶│ Request Employment Verification         │   │
│  │              │───▶│ View Verification Status & Comments     │   │
│  │              │    └─────────────────────────────────────────┘   │
│  │              │                                                   │
│  │              │    ┌─────────────────────────────────────────┐   │
│  │              │───▶│ Create Share Link                       │   │
│  │              │───▶│ Copy Share URL to Clipboard             │   │
│  └──────────────┘───▶│ Delete Share Link                       │   │
│                       └─────────────────────────────────────────┘   │
│                                                                     │
│  ┌──────────────┐    ┌─────────────────────────────────────────┐   │
│  │  Recruiter   │───▶│ View Public Resume (via share token)    │   │
│  │  (public)    │───▶│ Print Resume                            │   │
│  └──────────────┘    └─────────────────────────────────────────┘   │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘


Use Case Descriptions
UC1 — Register Account
A new user fills in email, username, and password. The client calls POST /api/users/. On success a toast notification confirms registration and the login tab is shown.
UC2 — Login / Logout
The user authenticates with email and password via POST /api/auth/login/. The returned JWT is stored in localStorage and attached to all subsequent requests. Logout calls DELETE /api/auth/logout/ to invalidate the token server-side.
UC3 — Manage Resume Projects
After login the user sees a dashboard of project cards (GET /api/users/{uid}/projects/). They can create a new project (POST), open one to edit its details (PUT), or delete it (DELETE). A confirmation dialog prevents accidental deletion.
UC4 — Manage Work Experiences
Inside a project the user switches to the Experiences tab. They can add (POST), edit (PUT), and delete (DELETE) work history entries. Each card shows the current verification status badge. The list auto-refreshes every 30 seconds when there are pending verifications.
UC5 — Request Employment Verification
On any experience card the user clicks "Verifications" to open a modal showing all verification requests for that experience. They fill in the verifier's name, position, and email and submit (POST .../verification-requests/). The API emails the verifier a one-click confirm/reject link.
UC6 — View Verification Status
The same verifications modal lists all requests with their current status (pending / verified / rejected), the verifier's response timestamp, and any comment they left.
UC7 — Share Resume
In the Share Links tab the user creates a shareable link (POST .../shares/). The generated URL (index.html#share/{token}) is copied to clipboard automatically. They can also view the public resume directly from the share card or delete the link.
UC8 — View Public Resume (Recruiter)
Anyone with the share URL opens it in a browser. The client detects the #share/{token} hash, calls GET /api/shares/{token}/ without authentication, and renders the full resume with verification badges. A Print button triggers browser print using print-optimised CSS.

You can paste this directly into the GitHub wiki page for DL5 — API Consumption.

</bloquote>

</details>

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

:pencil2: *Add your diagrams here*

---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---

:pencil2: *Add your diagrams here*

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

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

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

:pencil2: *Write your description here*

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
|||| 
|||| 
|||| 
|||| 
|||| 