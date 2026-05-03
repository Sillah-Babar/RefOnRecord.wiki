# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>

</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection
## Sillah Babar
DL 1
My main contribution was writing the API overview and the client use-case descriptions. The hardest part was framing the system as an API-first design rather than describing the UI first. I had to consciously shift my thinking from "what does the app do" to "what resources does the API expose and why." Looking at the Checkr API for the Related Work section also shaped how I thought about our own design. Checkr uses webhooks to notify clients when a verification completes, whereas we chose a polling approach where the client periodically asks the API for status updates. At the time I did not think deeply about this trade-off, but in hindsight webhooks would have been more efficient  our client polls every 30 seconds regardless of whether anything has changed, which means most of those requests return the same data. A webhook would only fire when the verifier actually responds. This is something I would reconsider if we were building the system for real production use.
I also underestimated how important the "imaginary architecture" framing was. Writing about the email service and the frontend as separate components forced me to think about what the API should own versus what belongs elsewhere. For example, I initially assumed the API should format and send the verification email itself, but once I described an email microservice as a separate component it became obvious that the API should only store the verification request and let another service handle delivery. That separation made the API simpler and is the reason the reminder service we built in DL5 could be added without changing any of the core API code.

DL 2
I wrote the SQLAlchemy models and the SQL schema. The most valuable thing I learned here was setting ON DELETE behaviour explicitly on every foreign key. At first I assumed SQLite would handle it, but SQLite silently ignores foreign key constraints unless PRAGMA foreign_keys = ON is set. I also learned that the ORM model and the migration must agree  when I added a nullable column to a model without a default, the existing rows in the dev database broke the app. I would structure the populate_database script to be idempotent from the beginning next time, rather than adding that as an afterthought.

Dl 3
I implemented the majority of the API: URL converters, JWT authentication, all CRUD resources for users, projects, experiences and shares, JSON schema validation, caching, and HATEOAS link serialisation. The caching work was more subtle than I expected. I initially cached GET responses without thinking about cache invalidation, so editing a project would leave stale data in the cache. Fixing this taught me that cache invalidation is not optional; every write endpoint must explicitly clear the relevant cached keys. I am glad we used Flask-Caching after meeting suggestions because it made the invalidation explicit and testable.
Running PyLint was also more useful than I expected. It caught an import ordering bug (load_dotenv() was placed between stdlib and third-party imports) that would have been easy to miss in review. Reaching 10.00/10 required understanding the reason behind each warning, not just suppressing them.
DL4 
My main contribution for this deadline was the full deployment of the API to the Azure VM. This was my first time setting up a production Linux server from scratch and it involved more moving parts than I expected.
The biggest lesson was understanding why the development server cannot be used in production. Flask's built-in server is single-threaded, which means it can only handle one request at a time. If two users hit the API simultaneously, the second one waits until the first finishes. Gunicorn solves this by running multiple worker processes in our deployment, 3 workers so concurrent requests are handled in parallel. I had read this in the course material but it did not fully click until I saw the difference in practice when testing with two browser tabs open at the same time.
Nginx was also something I had to learn from scratch. The key insight is the separation of responsibilities: Nginx serves static files (the Swagger UI HTML and the openapi.yaml spec) directly from disk without involving the Flask application at all, and only forwards requests that start with /api/ to Gunicorn. This means documentation browsing never consumes an application worker process.
Supervisor was straightforward once I understood what problem it solves: if Gunicorn crashes (due to an out-of-memory error, an unhandled exception in a worker, etc.), Supervisor automatically restarts it without any human intervention. Without this, a crash at 3am would mean the API is down until someone notices. I configured both the main API process and the reminder service as Supervisor programs so both restart automatically.
The hardest debugging session was when the API returned 502 Bad Gateway through Nginx but worked fine when accessed directly on port 5000. The cause was that Gunicorn was bound to 127.0.0.1 (localhost only) but I had written the Nginx proxy_pass pointing to the wrong socket path. Reading the Nginx error log (/var/log/nginx/error.log) directly on the VM was what finally pointed me to the problem, before that I was checking the wrong logs entirely.
If I did this again I would set up the deployment environment in the first week of the project rather than the last. Several hours were spent fixing issues that only appeared on the server (file permissions on the instance folder, the DATABASE_URL pointing to a path that did not exist on the VM). All of these would have been caught much earlier if the server had been running from the start.

DL 5
One thing that surprised me was how much the auxiliary service behaved like a real production microservice even at this small scale. It has its own database (reminders.db) completely separate from the main API's database, its own authentication scheme (X-Service-Key instead of JWT), and its own OpenAPI specification. The two services never share a database connection or import each other's code the only way they communicate is over HTTP using the M2M API key. This forced me to think about what happens when the main API is temporarily down: the reminder service just logs the error and waits for the next scheduled run rather than crashing. That kind of fault tolerance is something I would not have thought about if the reminder logic had just been a function inside the main API.
Design the auxiliary service as a service from the start, not a script. The original reminder logic was a simple Python script with a BlockingScheduler, it ran, did its job, and blocked the terminal. Converting it into a Flask REST API later meant rewriting the scheduler type (BlockingScheduler to BackgroundScheduler), reorganising all the imports to satisfy Pylint, and adding threading locks that were never needed in a single-threaded script. None of this was difficult in isolation, but each change introduced a new problem to debug. If I had started with the mindset that this was a service, something that runs permanently, exposes endpoints, and needs to be observable the architecture would have been right from the first line of code.


## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---


**Webhook notifications instead of polling**
The client currently polls the API every 30 seconds to check whether a 
verification request has been approved or rejected. This is wasteful — most 
of those requests return unchanged data. A proper improvement would be to 
add a webhook system where the API sends a POST request to a registered 
callback URL when a verification status changes. The client could then update 
the UI instantly rather than waiting for the next poll cycle.

**Token refresh**
Currently when a JWT expires the user is silently logged out and has to sign 
in again. A refresh token system would let the client obtain a new access 
token in the background without interrupting the user's session.

**Rate limiting**
The API has no rate limiting on any endpoint. The verification email endpoint 
in particular could be abused to send large volumes of emails. Adding 
per-user rate limits on POST endpoints that trigger emails would be a 
necessary step before any real production use.

**Premium tier features**
The database schema already has a tier column on the User model but the 
application never uses it. A natural extension would be to enforce limits 
based on tier for example, free users can have at most three resume 
projects, premium users have unlimited projects and access to analytics on 
share link views.


---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---

**Set up deployment in week one, not week five.**
Almost every deployment problem we hit wrong database path, missing 
environment variables, Nginx proxy misconfiguration, would have been caught 
immediately if the server had been running from the start. Instead, we 
discovered all of them under deadline pressure.

**Design services as services from the start.**
Converting the reminder script into a REST API late in the project caused 
avoidable refactoring. Starting with Flask and BackgroundScheduler would 
have taken the same time initially and saved hours of rework later.

**Testability forces better design.**
Writing tests for the reminder service forced us to make the database path 
injectable via a module-level variable. That small change which we would 
not have made without tests is what made 42 tests run cleanly against a 
temporary database. Good design and testability consistently pushed in the 
same direction throughout the project.

**Read error logs, not just the terminal.**
Several hours of debugging were wasted looking at the wrong output. The 
actual errors were in `/var/log/nginx/error.log` and Supervisor's log files 
on the VM. Checking the right log immediately would have cut debugging time 
significantly.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

**Most difficult parts**

The deployment was the hardest part overall, not because any single step was 
complex but because the number of moving parts, Nginx, Gunicorn, Supervisor, 
environment variables, file permissions, SQLite paths meant that a mistake 
in any one of them produced a generic 502 error with no obvious cause.

The Werkzeug auto-reloader bug was the most frustrating problem to diagnose.
The reminder service appeared to work correctly in isolation but was sending
duplicate emails in practice. There was no error message, no crash, and no
obvious indication that anything was wrong the only symptom was that
verifiers received two emails instead of one. The root cause turned out to
be that Werkzeug imports the module twice when the reloader is active,
starting two independent schedulers that both ran on the same interval.
Finding this required understanding how Werkzeug works internally rather
than just reading the application logs, which was a level of debugging I
had not done before.


**Easiest parts**

The verification resource implementation was straightforward once the 
database relationships were in place. The logic of creating a verification 
request, sending an email via Maileroo, and updating the status when the 
verifier responded followed a clear linear flow that mapped directly to the 
API endpoints without any ambiguity.

The Maileroo integration was also simpler than expected. The HTTP API only 
requires a POST request with the email fields and an API key in the header — 
there is no complex authentication flow or SDK to learn. Once the credentials 
were configured in the .env file the emails were working within an hour.

Writing the OpenAPI specification was tedious but not difficult. The patterns 
for documenting request bodies, response schemas, and error codes are 
repetitive once you understand the structure, and the Swagger Editor gave 
immediate visual feedback when something was wrong.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---
The deadline structure worked well because each deadline built directly on
the previous one. Nothing felt disconnected and by the end the whole system
made sense as a single coherent thing rather than five separate assignments.

Requiring a real test suite with coverage targets was the most useful
requirement. Writing tests forced us to think about edge cases we would have
completely missed otherwise.

---


## Faisal Khan 

DL 1
My main contribution in DL1 was writing the Related Work section,
focusing on the Checkr API as a reference system for our own design.
Checking the Checkr documentation helped me understand how a real
professional verification API works in practice  their use of webhooks,
their status endpoint design, and their email notification flow gave
me a concrete model to compare against what we were building.

I also wrote the system architecture overview, describing the email
service and the frontend as separate imaginary components before a single
line of code existed. That framing  thinking about the system as a set of
independently deployable services  was useful even at the design stage.
It forced me to ask what data the API should own versus what belongs in
another service, which is exactly the question that made the reminder
service in DL5 easy to add later.

Reviewing Sillah's client use-case descriptions was also part of my
contribution. I suggested restructuring them around API resources rather
than UI flows, which changed the order and emphasis of the section. The
changes were editorial in nature but they improved the clarity of how the
system was presented.

DL 2
In DL2 I reviewed the SQL schema and SQLAlchemy models, focusing on
whether the database structure would support the queries the API needed
to run efficiently. I noticed a missing index on the shares.token column
and flagged it before it became a performance problem. I also reviewed
the populate_database script and added seed data with realistic Finnish
names and organisations, which made the API responses look authentic
during demos.

The most useful thing I learned was that SQLite silently ignores foreign
key constraints unless PRAGMA foreign_keys = ON is set. This was not obvious
from the documentation and would have caused a serious bug in production
if it had only been discovered after deployment.

DL 3
For DL3 I focused on preparing for DL4 rather than writing application
code. I documented the planned server architecture as a rough diagram
showing Nginx, Gunicorn, and the Flask app as distinct layers, so that
when DL4 started there was a clear target to work toward.

I also reviewed Sillah's DL3 implementation carefully and wrote a code
review summary flagging the caching strategy. Specifically, I asked whether
cache invalidation was handled on write operations, which led directly to
the explicit invalidation logic that was added. The review process was a
genuine contribution  asking the right question produced a real improvement
even though I was not the one writing the code.

Running PyLint on the DL3 code taught me something useful too. PyLint
caught an import ordering bug that I had been scrolling past without
noticing. The lesson was that automated quality checks catch things that
humans miss under deadline pressure, and dismissing Pylint as optional
would have been a mistake.

DL 4
For DL4 I handled the Azure VM initial setup  creating the virtual
machine, configuring the user account, installing system packages, and
opening ports 80 and 443 on the firewall. This was my first time using
the Azure portal from scratch and I had to work through several steps
that were not obvious: choosing the right VM size, setting up SSH key
authentication, and understanding how Azure's network security groups
differ from a standard firewall config.

I also set up the SSL certificate using Certbot. The process was mostly
straightforward but initially the domain was not yet pointing to the VM,
so certificate validation kept failing. The error message was not helpful
and it took time to realise that the issue was DNS propagation, not a
configuration error. Once the DNS records were correct, Certbot ran
cleanly and I documented the exact sequence so it would be repeatable.

Configuring Nginx was where most of my debugging time went. I initially
wrote the location blocks too broadly, which caused Nginx to return 404
for some API paths instead of forwarding them to Gunicorn. The key
learning was that Nginx only serves what you explicitly configure  it
does not fall through to the upstream application when a path is not
matched. Separating /api/ requests from static file requests required
two clearly distinguished location blocks and careful attention to the
proxy_pass socket path, which Sillah had already written correctly in
the Gunicorn configuration.

One mistake I would not repeat: setting up the .env file on the VM after
the first deployment instead of before. Several restarts were needed
because changes to environment variables were only picked up when
Gunicorn was fully restarted. Having the environment correct from the
start would have saved hours.

DL 5
For DL5 I worked on the reminder service OpenAPI specification, filling
in the paths, parameters, and response schemas for the service endpoints.
The Swagger Editor was helpful for catching typos in field names and missing
required properties before they caused runtime errors during testing.

I also reviewed the test suite and added edge case tests around what
happens when the main API returns an unexpected HTTP status to the
reminder service. Those tests confirmed that the retry logic behaved
correctly under error conditions. Without those tests the error path
would have been completely unverified.

The most valuable insight from DL5 was understanding how two services can
communicate reliably over HTTP without sharing any code or a database
connection. Seeing the reminder service treat a failed call to the main
API as a non-fatal event was a concrete example of fault-tolerant design
that I would not have thought to implement without writing the tests
first.



## Future Work

**Webhook notifications instead of polling**
The client currently polls the API every 30 seconds to check verification
status. A webhook system would eliminate most of those requests and notify
the client instantly when a status changes. This is a natural extension
of the existing notification infrastructure.

**Token refresh**
When a JWT expires the user is silently logged out. A refresh token
mechanism would allow the client to obtain a new access token in the
background without interrupting the session. This is a straightforward
addition given that the authentication infrastructure is already in place.

**Rate limiting**
The API has no rate limiting on POST endpoints. The email verification
endpoint could be abused to send large volumes of emails. Per-user limits
on endpoints that trigger external actions would be a necessary step
before any real production use.


## Lessons Learnt 


**Write tests before you refactor.**
Without tests forcing us to make the database path injectable, the
reminder service refactoring would have been messier. The tests were
not a constraint — they were what kept the design clean.

**Use UTC everywhere in schedulers.**
A naive datetime object and a server in the wrong time zone produced
a scheduler firing at the wrong time. Everything UTC internally,
convert to local time only at the display layer.

**Check the right log immediately.**
The application console was useless for the 502 errors. The actual
cause was in /var/log/nginx/error.log on the VM. Always check
server-side logs first.

**Azure and DNS need time before Certbot.**
The SSL certificate could not validate because the domain was not yet
pointing to the VM. DNS propagation is not instant and needs to be
accounted for in the deadline plan.

**Code review is a real contribution.**
Asking the right question during review — does cache invalidation
happen on writes? — produced a fix that the author had not considered.
Reviewing code builds architecture understanding even when you are
not writing it yourself.




## Comments about the project

**Most difficult parts**

Getting Nginx to correctly proxy to Gunicorn was harder than expected.
When things went wrong, the surface error was always a generic 502 Bad
Gateway, but the actual cause could be any one of several independent
problems: a wrong socket path, Gunicorn not running, a misconfigured
location block, or an application crash on startup. Distinguishing
between these required reading the Nginx error log on the VM, which
Sillah had already set up correctly, but I had not been checking it.

The Certbot DNS wait was frustrating in a different way. The SSL
certificate could not be issued because the domain was not yet pointing
to the VM, but there was no clear way to confirm DNS propagation had
completed except by running Certbot and waiting for it to fail. This
was a process management problem more than a code problem, and it cost
time under deadline pressure.


**Easiest parts**

The Maileroo email integration was the smoothest part of the whole project.
The API is clean, the documentation is clear, and once the API key was
in the .env file the emails were working within an hour. No SDK to learn,
no complex authentication flow  just a POST request with the right
headers and body.

The share link token design was straightforward because the requirements
were clear: a URL-safe token tied to a specific project and verifier that
could not be guessed. Python's secrets module and a UUID4 generator were
all that was needed, and it worked reliably from the first test.

Writing the OpenAPI specification for the reminder service was tedious
but not difficult. The patterns for documenting request bodies, response
schemas, and error codes are repetitive once you understand the structure,
and the Swagger Editor gave immediate visual feedback when something
was wrong, which made the final specification much cleaner than early
drafts.



## Comments about the course

The incremental deadline structure worked well. By DL4 the system felt
familiar even when I was working on a part of the codebase I had not
written myself, because I had been following the other team members'
progress throughout the term. Reading their code during reviews built a
mental model of the architecture without me needing to write every line.

Requiring a test suite with coverage targets was the most useful
constraint in the course. Writing tests forces you to ask what should
happen when X goes wrong  questions that are easy to skip when you are
focused on making the happy path work. Those questions caught real bugs.

The one thing I would change is introducing deployment tooling earlier.
A short lecture or lab on Nginx, Gunicorn, and Certbot in week two or
three would have made DL4 much less stressful. The learning curve was
steep under deadline pressure because those tools were completely new
to me when DL4 started.

---

## Fajr Naveed


DL 1
My contribution in DL1 was writing the Introduction section and part
of the system overview. I focused on explaining what the system does
for the end user the employer who needs a resume verified and the
verifier who completes the check — rather than diving into the
technical design immediately. This helped set the context for the
entire report.

I also reviewed the imaginary architecture diagram that Faisal had
started and suggested adding a clear data flow arrow showing how a
verification request moves from the client through the API to the
verifier and back. That visual detail was picked up in the final
version and made the architecture section easier to follow.

DL 2
In DL2 I helped review the SQL schema and flagged a potential issue
with how the ON DELETE cascade was handled on the projects table.
The foreign key from projects to users was correctly configured, but
the cascade direction needed a discussion about whether deleting a
user should also delete their projects or archive them. We chose
archive, which meant adding an is_deleted flag and updating several
queries to filter it out.

Writing the populate_database script also taught me something about
idempotency. The first version of the script failed if run twice
because it tried to insert duplicate users. Adding ON CONFLICT handling
made it safe to run multiple times, and I wish I had thought about
that from the beginning rather than fixing it after the first failure.

DL 3
For DL3 I focused on the OpenAPI specification, writing the schemas
for all request bodies and response formats. This was tedious work
but it forced me to think carefully about what each endpoint should
actually return a required field that was missing from the schema
would have caused a bug in the client. The Swagger Editor was helpful
for catching these inconsistencies early.

I also reviewed the JSON schema validation logic that Sillah had
added and suggested that the error messages should be more specific.
Instead of returning a generic "validation error," the API now
returns the exact field that failed and why, which makes debugging
much faster on the client side.

DL 4
I did not work directly on the DL4 deployment, but I was involved in
testing it once it was running. I ran through all the endpoints using
Swagger UI and documented any that returned unexpected status codes
or malformed error responses. That testing found an issue with the
404 response format that was different from the standard error schema
used elsewhere, which was then fixed before the deadline.

I also helped write the final push to the GitHub repo and made sure
the README was updated to reflect the live URL of the deployed API.

DL 5
For DL5 I worked on the reminder service documentation, making sure
the OpenAPI spec for the service endpoints matched the actual Flask
routes. I also added comments to the code explaining what each part
of the scheduler logic does, because the background scheduler pattern
was unfamiliar to me and I wanted a record of why we made certain
choices.

Reviewing the test suite was valuable. I added tests for the email
sending function that had not been covered — specifically, what happens
when the Maileroo API key is missing from the environment. The test
failed in a way that confirmed our error handling was working correctly.

## Future Work
Webhook notifications would improve the user experience significantly.
The current polling approach works but wastes resources and creates a
delay between a status change and the client knowing about it. A
webhook callback registered at the time of the verification request
would solve both problems.

A refresh token system would be a natural complement to the existing
JWT auth. The silent log-out when a token expires is disruptive and
easy to fix with a background refresh mechanism.

Rate limiting should be in place before any production use. The
email verification endpoint in particular is vulnerable to abuse
if there are no per-user limits on how many requests can be sent
in a short period.


## Lessons learnt

**Write the OpenAPI spec before the code.**
Specifying the request bodies, response formats, and error codes first
forces you to think about what each endpoint should actually do.
It is much easier to change a spec than to refactor code that was
written without a clear contract.

**Test the error paths, not just the happy path.**
The test that caught the missing Maileroo API key scenario was the
most useful one I wrote. In production, the happy path almost never
breaks — it is the error cases that cause real problems.

**Idempotent scripts save time later.**
The populate_database script failing on the second run because of
duplicate inserts was an avoidable mistake. Thinking about whether
a script can be run safely twice costs nothing upfront and prevents
frustration later.

**Production tools need practice time.**
Nginx location blocks, Gunicorn socket paths, and Certbot DNS
validation are not intuitive on first contact. The course introduced
them all at once under deadline pressure, which was harder than
necessary. Playing with these tools in a sandbox before the deadline
would have made DL4 much less stressful.

Code review builds understanding without writing code.
Reading Sillah's implementation and asking questions about error
message formats led to a specific improvement in how the API returns
validation errors. You do not need to be the author to make a useful
contribution.

## Comments about the project

**Most difficult parts**
Debugging the reminder service scheduler was the hardest part for me.
Understanding why BackgroundScheduler behaves differently from
BlockingScheduler required reading documentation that was not well
written, and the transition between the two types introduced errors
that took time to resolve.

Getting Swagger UI to load the correct spec file on the deployed
server was also frustrating. The static file configuration in Flask
needed to be set up correctly for Nginx to serve the right OpenAPI
file, and getting the path right the first time was harder than expected.


**Easiest parts**
Writing the populate_database seed data was straightforward and
rewarding. Watching the API return realistic-looking responses
with actual Finnish names and organisations made the demos feel
much more polished.

The Maileroo email integration was the easiest external service
we connected. The documentation was clear, the API was simple,
and the emails were working within an hour of getting the API key.


## Comments about the course
The test coverage requirements were the most valuable part of the
course for me. Writing tests first would have been a better approach
than adding them after, but even adding them after caught bugs that
would have been missed entirely.

The incremental deadlines kept the project moving forward without
anyone falling behind. Seeing the system grow deadline by deadline
made the final result feel achievable even when individual parts
felt complicated.

The one thing I would change is more examples of production-grade
deployment in the course material. DL4 introduced too many new tools
at once, and a step-by-step lab with screenshots would have made the
process much less intimidating.








-- 

## Resources allocation

| Task | Student | Estimated Time |
|---|---|---|
| Future Work section | Sillah Babar | 1 h |
| Lessons Learnt section | Sillah Babar, Faisal Khan, Fajr Naveed | 2 h |
| Comments about the project — difficult parts | Sillah Babar | 1 h |
| Comments about the project — easy parts | Faisal Khan | 1 h |
| Individual reflections (per deadline) | Sillah Babar, Faisal Khan, Fajr Naveed | 3 h |
| Final review & editing | Sillah Babar, Faisal Khan, Fajr Naveed | 1 h |







