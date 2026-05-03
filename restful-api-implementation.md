# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 20 points)</strong>
</summary>

<bloquote>
You can get a maximum of 20 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*
| Resource Name                         | Resource URL                                                     | Resource Description                                                      | Supported Methods      | Implemented |
|----------------------------------------|------------------------------------------------------------------|---------------------------------------------------------------------------|------------------------|------------|
| User Collection                       | /api/users/                                                      | Register a new user account                                               | POST                   | yes        |
| User Resource                         | /api/users/<user_id>/                                            | Manage a user profile                                                     | GET, PUT, DELETE       | yes        |
| Login                                 | /api/auth/login/                                                 | Authenticate and issue a bearer token                                     | POST                   | yes        |
| Logout                                | /api/auth/logout/                                                | Invalidate the current session token                                      | DELETE                 | yes        |
| User Project Collection               | /api/users/<user_id>/projects/                                   | List or create resume projects for a user                                 | GET, POST              | yes        |
| Project Resource                      | /api/projects/<project_id>/                                      | Retrieve, update, or delete a resume project                              | GET, PUT, DELETE       | yes        |
| Project Experience Collection         | /api/projects/<project_id>/experiences/                          | List or add work experiences to a project                                 | GET, POST              | yes        |
| Experience Resource                   | /api/experiences/<experience_id>/                                | Retrieve, update, or delete a work experience                             | GET, PUT, DELETE       | yes        |
| Experience Verification Collection    | /api/experiences/<experience_id>/verification-requests/          | List or create verification requests for an experience                    | GET, POST              | yes        |
| Verification Request Resource         | /api/verification-requests/<request_id>/                         | Retrieve a single verification request                                    | GET                    | yes        |
| Verification Respond (API)            | /api/verification-requests/<request_id>/respond/                 | Submit a verification decision via API                                    | POST                   | yes        |
| Verify by Token (email link)          | /api/verify/<token>                                              | Handle verifier clicks from email — returns HTML confirmation             | GET                    | yes        |
| Project Share Collection              | /api/projects/<project_id>/shares/                               | List or create share links for a project                                  | GET, POST              | yes        |
| Public Share Resource                 | /api/shares/<share_token>/                                       | Public access to a shared resume via token                                | GET                    | yes        |
| Share Delete Resource                 | /api/shares/<share_id>/                                          | Delete a share link                                                       | DELETE                 | yes        |

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

:pencil2: *
Uniform interface
Each resource has its own clear URL and uses standard HTTP methods like GET, POST, PUT, and DELETE. All responses are returned in JSON format and include HATEOAS links to related resources.

Stateless
The server does not store session information. Every request must include a Bearer <token> in the header. The token is checked on every request and it expires after 7 days.

Client–server separation
The API does not depend on any specific client. Web apps, command line tools, and email verification links all use the same HTTP interface.

Cacheable
GET requests for projects, experiences, and share links are cached on the server for 300 seconds using Flask-Caching (SimpleCache). When data is updated or deleted, the related cache is cleared.

Layered system
The app uses the application factory pattern, blueprints, and URL converters. This creates a structured request flow that is separate from the database and email system.

HATEOAS
All returned objects include @controls links such as self, owner, and related collections. This allows clients to navigate the API without hardcoding URLs.
*

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: *
Custom Werkzeug URL converters are created in resumeverifier/converters.py and registered in the app factory.

Each converter is based on a shared _IntModelConverter class. It takes an integer from the URL, looks up the matching record in the database, and automatically returns a 404 error if it does not exist.

This means the view function receives the full model object instead of just an ID number.

| Converter Name                  | URL Parameter             | Model Returned        | Description                                                                 |
|---------------------------------|--------------------------|----------------------|-----------------------------------------------------------------------------|
| UserConverter                    | <user:user>             | User                 | Looks up a User by ID from the URL and returns 404 if not found             |
| ProjectConverter                 | <project:project>       | ResumeProject        | Looks up a ResumeProject by ID from the URL and returns 404 if not found    |
| ExperienceConverter              | <experience:experience> | Experience           | Looks up an Experience by ID from the URL and returns 404 if not found      |
| VerificationRequestConverter     | <vr:vr>                 | VerificationRequest  | Looks up a VerificationRequest by ID from the URL and returns 404 if not found |
| ShareLinkConverter               | <share:share>           | ShareLink            | Looks up a ShareLink by token from the URL and returns 404 if not found     |

**Benefit:**  
Removes the need to repeatedly write `db.get_or_404()` in every view and ensures 404 errors are always handled consistently.
*

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: *
All request bodies are validated using the jsonschema library. The schemas are defined as constants in resumeverifier/constants.py.

There are ten schemas that cover all endpoints where data can be created or updated.

| Schema Name                   | Endpoint                                                        |
|-------------------------------|-----------------------------------------------------------------|
| USER_REGISTER_SCHEMA         | POST /api/users/                                                |
| USER_UPDATE_SCHEMA           | PUT /api/users/<user_id>/                                       |
| LOGIN_SCHEMA                 | POST /api/auth/login/                                           |
| PROJECT_CREATE_SCHEMA        | POST /api/users/<user_id>/projects/                             |
| PROJECT_UPDATE_SCHEMA        | PUT /api/projects/<project_id>/                                 |
| EXPERIENCE_CREATE_SCHEMA     | POST /api/projects/<project_id>/experiences/                    |
| EXPERIENCE_UPDATE_SCHEMA     | PUT /api/experiences/<experience_id>/                           |
| VERIFICATION_CREATE_SCHEMA   | POST /api/experiences/<experience_id>/verification-requests/    |
| VERIFICATION_RESPOND_SCHEMA  | POST /api/verification-requests/<id>/respond/                   |
| SHARE_CREATE_SCHEMA          | POST /api/projects/<project_id>/shares/                         |

The schemas check things like:

Correct data types (string, integer, etc.)

Minimum and maximum lengths

Allowed values using enums

Valid email format

For update requests, the schemas require at least one field to be included ("minProperties": 1). This prevents empty update requests from being accepted.
*

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: *
| Cache Key                     | Resource                       | When It’s Cleared                                         |
|-------------------------------|--------------------------------|-----------------------------------------------------------|
| project_{project_id}           | Single project GET             | When that project is updated or deleted (PUT/DELETE)     |
| user_projects_{user_id}        | List of a user’s projects      | When any of that user’s projects are created, updated, or deleted (POST/PUT/DELETE) |
| exp_{experience_id}            | Single experience GET          | When that experience is updated or deleted (PUT/DELETE) |
| exp_list_{project_id}          | List of experiences in a project | When any experience in that project is created, updated, or deleted (POST/PUT/DELETE) |
| share_{share_token}            | Public share GET               | When the share link is deleted (DELETE)                  |
*

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: *
The API uses a stateless bearer-token system. No external authentication library is used. Here’s how it works:

Login

Endpoint: POST /api/auth/login/

You send your { email, password } in the request.

The server checks the password and returns { token, user_id, expires_at }.

Passwords are stored as SHA-256 hashes, so the actual password is never saved.

Using protected resources

Every request to a protected endpoint must include the header:

Authorization: Bearer <token>

A decorator called @require_auth checks the token:

Looks it up in the session table.

Checks that it has not expired (expires_at > now).

Sets g.current_user for the request.

Resources also check ownership: the user_id in the token must match the resource. If it doesn’t, the request gets a 403 Forbidden.

Logout

Endpoint: DELETE /api/auth/logout/

Deletes the session row from the database, so the token becomes invalid immediately.
*

---

## Resources allocation
| Task                                   | Student  | Estimated Time |
|----------------------------------------|---------|----------------|
| URL converters                          | Sillah  | 2 h            |
| Authentication (login/logout/decorator)| Sillah  | 3 h            |
| User & Project resources (CRUD)        | Sillah  | 4 h            |
| Experience & Share resources (CRUD + cache) | Sillah  | 4 h       |
| JSON schema validation & constants     | Sillah  | 2 h            |
| HATEOAS serialisation                   | Sillah  | 2 h            |
| Verification resource implementation   | Faisal  | 3 h            |
| Maileroo SMTP integration & DNS setup  | Faisal  | 2 h            |
| REST conformance review                 | Faisal  | 1 h            |
| Wiki documentation & report             | Faisal  | 3 h            |
| Test fixtures & conftest setup          | Fajr    | 2 h            |
| Auth & user test suite                  | Fajr    | 2 h            |
| Project & experience test suite        | Fajr    | 2 h            |
| Verification & share test suite        | Fajr    | 2 h            |
| Coverage & edge case tests             | Fajr    | 2 h            |

## AI Usage

| Purpose                        | Prompt                                                                                           |
|--------------------------------|-------------------------------------------------------------------------------------------------|
| Flask app factory               | "What is the application factory pattern in Flask and how do I structure it with SQLAlchemy and a blueprint?" |
| Bearer token auth decorator     | "How do I read a Bearer token from the Authorization header in Flask and check it against the database?" |
| JSON Schema validation          | "What is the best way to validate a JSON request body in Flask, and can I enforce required fields with jsonschema?" |
| URL Converters                  | "How do Werkzeug URL converters work, and can I make one that automatically fetches a database record from a URL parameter?" |
| HATEOAS serialisation           | "What does a HATEOAS response look like in a REST API, and how do I add links to my Flask responses?" |
| Maileroo SMTP email             | "How to configure record on namecheap domain?" |
| Caching with invalidation       | "How does Flask-Caching work, and how do I clear a cached response when the data changes?" |


Additionally we used it to generate diagram in readme and dummy values for our tests
## Reflections

## Reflections
## Sillah
I implemented the majority of the API: URL converters, JWT authentication,
all CRUD resources for users, projects, experiences and shares, JSON schema
validation, caching, and HATEOAS link serialisation.

The caching work was more subtle than I expected. I initially cached GET
responses without thinking about cache invalidation, so editing a project
would leave stale data in the cache. Fixing this taught me that cache
invalidation is not optional — every write endpoint must explicitly clear the
relevant cached keys. I am glad we used Flask-Caching after meeting suggestions 
because it made the invalidation explicit and testable.

Running PyLint was also more useful than I expected. It caught an import
ordering bug (load_dotenv() was placed between stdlib and third-party imports)
that would have been easy to miss in review. Reaching 10.00/10 required
understanding the reason behind each warning, not just suppressing them.
