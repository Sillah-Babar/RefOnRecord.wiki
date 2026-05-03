``# Database Design and Implementation

*Ivan Sanchez Milara edited this page on Jan 24, 2023 · 27 revisions*

## Important information for Deadline 2

‼️ **This chapter should be completed by Deadline 2** (see course information at Lovelace)

📑 **Chapter summary**  
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
* The database table structure.
* The data models (ORM)
* Data models access methods (if needed)
* Populating the database using the models you have created

In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.

### SECTION GOALS:
1. Understand database basics
2. Understand how to use ORM to create database schema and populate a database
3. Setup and configure database
4. Implement database backend

### ✔️ Chapter evaluation (max 5 points)
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.

---

## Database Design and Implementation

### Database Design

📑 **Content that must be included in the section**  
Describe your database. The documentation must include:
* A name and a short description of each database model. Describe in one or two sentences what the model represents.
* An enumeration of the attributes (columns) of each model. Each attribute must include:
   * Its type and restrictions (values that can take)
   * A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" because their meanings are obvious.
   * Characteristics of this attribute (e.g. if it is unique, if it contains default values)
* Connection with other models (primary keys and foreign keys)
* Other keys

You can use the table skeleton provided below.

For this section you can use a visual tool to generate a diagram. Be sure that the diagram contains all the information provided in the models. Some tools you can use include: [dbdesigner.net](https://dbdesigner.net/), [Lucidchart ER Diagram Tool](https://www.lucidchart.com/pages/tour/ER_diagram_tool), [dbdiffo.com](https://dbdiffo.com/)

---

## Resume Verifier API - Database Design

This section describes the complete database structure for the Resume Verifier API. The database manages user accounts, resume projects, work experiences, verification workflows, secure sharing, and authentication sessions.

---

### Table 1: User

**Description:** Represents a registered user account in the system. Users can own multiple resume projects and manage their authentication through sessions. Each user has either a "normal" or "premium" tier account.

#### Attributes

| Name | Type | Restrictions | Description | Characteristics | Links |
|------|------|--------------|-------------|-----------------|-------|
| user_id | INTEGER | NOT NULL | Unique identifier for each user | PRIMARY KEY, Auto-increment | Referenced by Resume_Project.user_id, Session.user_id |
| email | VARCHAR(255) | NOT NULL | User's email address for login and notifications | UNIQUE, Must be valid email format | - |
| username | VARCHAR(100) | NOT NULL | Unique username chosen by the user | UNIQUE, Must be alphanumeric | - |
| password_hash | VARCHAR(255) | NOT NULL | Hashed password | Never store plain text | - |
| phone_number | VARCHAR(20) | NULLABLE | Contact phone number | Optional field | - |
| tier | VARCHAR(20) | NOT NULL, CHECK(tier IN ('normal', 'premium')) | Account subscription tier | DEFAULT 'normal' | - |
| created_at | TIMESTAMP | NOT NULL | Account creation timestamp | DEFAULT CURRENT_TIMESTAMP | - |

**Indexes:**
- Index on `email` (for login queries)
- Index on `username` (for login queries)

---

### Table 2: Resume_Project

**Description:** Represents a complete resume instance owned by a user. Each project contains contact information, current employment status, and education details. Users can create multiple projects for different purposes (e.g., one for software engineering roles, another for management positions).

#### Attributes

| Name | Type | Restrictions | Description | Characteristics | Links |
|------|------|--------------|-------------|-----------------|-------|
| project_id | INTEGER | NOT NULL | Unique identifier for each resume project | PRIMARY KEY, Auto-increment | Referenced by Experience.project_id, Share_Link.project_id |
| user_id | INTEGER | NOT NULL | Owner of this resume project | CASCADE DELETE | FOREIGN KEY → User(user_id) |
| project_name | VARCHAR(200) | NOT NULL | Descriptive name for the resume | e.g., "Software Engineering Resume" | - |
| phone_number | VARCHAR(20) | NULLABLE | Contact phone number displayed on resume | Can differ from user's phone | - |
| linkedin_url | VARCHAR(500) | NULLABLE | LinkedIn profile URL | Must be valid URL format | - |
| github_url | VARCHAR(500) | NULLABLE | GitHub profile URL | Must be valid URL format | - |
| personal_website | VARCHAR(500) | NULLABLE | Personal or portfolio website URL | Must be valid URL format | - |
| current_company | VARCHAR(200) | NULLABLE | Name of current employer | NULL if unemployed | - |
| is_employed | BOOLEAN | NOT NULL | Current employment status | DEFAULT FALSE | - |
| education_details | TEXT | NULLABLE | Education history stored as JSON array | Valid JSON format with degree, institution, year, GPA | - |
| created_at | TIMESTAMP | NOT NULL | Project creation timestamp | DEFAULT CURRENT_TIMESTAMP | - |
| updated_at | TIMESTAMP | NOT NULL | Last modification timestamp | AUTO UPDATE on changes | - |

**Indexes:**
- Index on `user_id` (for fetching all projects of a user)

**Example education_details JSON:**
```json
[
  {
    "degree": "Bachelor of Science",
    "field": "Computer Science",
    "institution": "MIT",
    "graduation_year": 2018,
    "gpa": 3.8
  }
]
```

---

### Table 3: Experience

**Description:** Represents a single work history entry within a resume project. Each experience includes job details and a verification status that tracks whether the employment has been confirmed by a former colleague or supervisor. Verification status automatically updates when verification requests are responded to.

#### Attributes

| Name | Type | Restrictions | Description | Characteristics | Links |
|------|------|--------------|-------------|-----------------|-------|
| experience_id | INTEGER | NOT NULL | Unique identifier for each work experience | PRIMARY KEY, Auto-increment | Referenced by Verification_Request.experience_id |
| project_id | INTEGER | NOT NULL | Parent resume project containing this experience | CASCADE DELETE | FOREIGN KEY → Resume_Project(project_id) |
| company_name | VARCHAR(200) | NOT NULL | Name of the employer/company | - | - |
| position_title | VARCHAR(200) | NOT NULL | Job title or position held | e.g., "Senior Software Engineer" | - |
| start_date | DATE | NOT NULL | Employment start date | Must be valid date | - |
| end_date | DATE | NULLABLE, CHECK(end_date IS NULL OR end_date >= start_date) | Employment end date | NULL indicates current position | - |
| description | TEXT | NOT NULL | Job responsibilities, achievements, and duties | Can be several paragraphs | - |
| verification_status | VARCHAR(20) | NOT NULL, CHECK(verification_status IN ('not_requested', 'pending', 'verified', 'rejected')) | Current verification status of this experience | DEFAULT 'not_requested', Updates automatically | - |
| created_at | TIMESTAMP | NOT NULL | Record creation timestamp | DEFAULT CURRENT_TIMESTAMP | - |
| updated_at | TIMESTAMP | NOT NULL | Last modification timestamp | AUTO UPDATE on changes | - |

**Indexes:**
- Index on `project_id` (for fetching all experiences in a project)
- Index on `verification_status` (for filtering by status)

---

### Table 4: Verification_Request

**Description:** Represents a verification request sent to a former colleague or supervisor to authenticate a work experience. Contains a unique cryptographic token used in the verification email link. When a verifier responds, their decision (verified/rejected) and optional comment are stored. Requests expire after 30 days if not responded to.

#### Attributes

| Name | Type | Restrictions | Description | Characteristics | Links |
|------|------|--------------|-------------|-----------------|-------|
| request_id | INTEGER | NOT NULL | Unique identifier for each verification request | PRIMARY KEY, Auto-increment | - |
| experience_id | INTEGER | NOT NULL | Work experience being verified | CASCADE DELETE | FOREIGN KEY → Experience(experience_id) |
| verifier_name | VARCHAR(200) | NOT NULL | Full name of the person who will verify | - | - |
| verifier_position | VARCHAR(200) | NOT NULL | Verifier's job title or position | e.g., "Engineering Manager" | - |
| verifier_email | VARCHAR(255) | NOT NULL | Email address to send verification request to | Must be valid email format | - |
| verification_token | VARCHAR(255) | NOT NULL | Cryptographically secure unique token for verification link | UNIQUE, Generated using secrets module | - |
| status | VARCHAR(20) | NOT NULL, CHECK(status IN ('pending', 'verified', 'rejected', 'expired')) | Current status of this verification request | DEFAULT 'pending' | - |
| verifier_comment | TEXT | NULLABLE | Optional comment or explanation from verifier | NULL until verifier responds | - |
| requested_at | TIMESTAMP | NOT NULL | When the verification request was created | DEFAULT CURRENT_TIMESTAMP | - |
| responded_at | TIMESTAMP | NULLABLE | When the verifier responded | NULL for pending requests | - |
| expires_at | TIMESTAMP | NOT NULL | Token expiration date | DEFAULT 30 days from requested_at | - |

**Indexes:**
- Index on `experience_id` (for fetching all verification requests for an experience)
- Index on `verification_token` (for fast token lookup during verification)
- Index on `status` (for filtering pending/verified requests)
- Index on `expires_at` (for finding expired requests)

**Business Logic:** When status changes to 'verified' or 'rejected', the parent Experience.verification_status must be updated accordingly.

---

### Table 5: Share_Link

**Description:** Represents a secure, shareable access token that allows external users (recruiters, hiring managers) to view a resume project without requiring authentication.

#### Attributes

| Name | Type | Restrictions | Description | Characteristics | Links |
|------|------|--------------|-------------|-----------------|-------|
| share_id | INTEGER | NOT NULL | Unique identifier for each share link | PRIMARY KEY, Auto-increment | - |
| project_id | INTEGER | NOT NULL | Resume project being shared | CASCADE DELETE | FOREIGN KEY → Resume_Project(project_id) |
| share_token | VARCHAR(255) | NOT NULL | Unique token for the share URL | UNIQUE, Cryptographically secure | - |
| recipient_email | VARCHAR(255) | NULLABLE | Optional email of intended recipient | Used for tracking, not enforcement | - |
| access_type | VARCHAR(20) | NOT NULL, CHECK(access_type IN ('view', 'edit')) | Permission level granted by this link | DEFAULT 'view', Edit requires premium | - |
| email_subject | VARCHAR(500) | NULLABLE | Custom email subject if sent via API | Optional, used when API sends email | - |
| email_message | TEXT | NULLABLE | Custom email message if sent via API | Optional, user-provided message | - |
| view_count | INTEGER | NOT NULL | Number of times this link has been accessed | DEFAULT 0, Auto-increments on access | - |
| created_at | TIMESTAMP | NOT NULL | Share link creation timestamp | DEFAULT CURRENT_TIMESTAMP | - |
| expires_at | TIMESTAMP | NULLABLE | Optional expiration date for the link | NULL means no expiration | - |

**Indexes:**
- Index on `project_id` (for fetching all share links for a project)
- Index on `share_token` (for fast token lookup when someone accesses the link)

**Business Logic:** Edit access type requires the resume owner to have a premium account (enforced at application level).

---

### Table 6: Session

**Description:** Represents an active authentication session for a user. Stores JWT or similar authentication tokens with expiration. Users can have multiple active sessions simultaneously (e.g., logged in on phone and laptop). Expired sessions should be periodically cleaned up.

#### Attributes

| Name | Type | Restrictions | Description | Characteristics | Links |
|------|------|--------------|-------------|-----------------|-------|
| session_id | INTEGER | NOT NULL | Unique identifier for each session | PRIMARY KEY, Auto-increment | - |
| user_id | INTEGER | NOT NULL | User who owns this session | CASCADE DELETE | FOREIGN KEY → User(user_id) |
| token | VARCHAR(500) | NOT NULL | Authentication token (JWT or similar) | UNIQUE, Cryptographically secure | - |
| created_at | TIMESTAMP | NOT NULL | Session creation timestamp | DEFAULT CURRENT_TIMESTAMP | - |
| expires_at | TIMESTAMP | NOT NULL | Session expiration timestamp | DEFAULT 7 days from created_at | - |

**Indexes:**
- Index on `user_id` (for fetching all sessions for a user)
- Index on `token` (for authentication lookup)
- Index on `expires_at` (for cleanup of expired sessions)

---

### Table 7: Template

**Description:** Represents a resume template stored in S3. Each template has a unique name and S3 path where the template file is stored. This table allows the system to manage multiple resume template designs that can be used for rendering resumes in different visual styles.

#### Attributes

| Name | Type | Restrictions | Description | Characteristics | Links |
|------|------|--------------|-------------|-----------------|-------|
| template_id | INTEGER | NOT NULL | Unique identifier for each template | PRIMARY KEY, Auto-increment | - |
| template_name | VARCHAR(200) | NOT NULL | Descriptive name of the template | e.g., "Classic Resume", "Modern Resume" | - |
| s3_path | VARCHAR(500) | NOT NULL | S3 bucket path to the template file | UNIQUE, Format: s3://bucket-name/path/to/template.html | - |
| created_at | TIMESTAMP | NOT NULL | When the template was added to the system | DEFAULT CURRENT_TIMESTAMP | - |

**Indexes:**
- Index on `template_name` (for searching templates by name)
- Index on `s3_path` (for fast path lookup)

**Business Logic:**
- Each template must have a unique S3 path
- Template files are stored externally in S3, not in the database
- This table stores metadata only, not the actual template content

**Note:** The Template table is standalone and does not have foreign key relationships with other tables. It serves as a reference catalog of available templates that can be queried when the system needs to retrieve template files from S3 for resume rendering.

---

## Database Relationships Diagram

✏️ **ERD Diagram showing all table relationships:**

<img width="3000" height="1804" alt="Blank diagram" src="https://github.com/user-attachments/assets/acfc99d1-318c-4359-a6b1-716278d64b3b" />


---

## Relationships Summary

### 1. User ↔ Resume_Project (One-to-Many)
- **Cardinality:** One User can own multiple Resume Projects
- **Foreign Key:** Resume_Project.user_id → User.user_id
- **Delete Behavior:** CASCADE - When a user is deleted, all their resume projects are automatically deleted

### 2. Resume_Project ↔ Experience (One-to-Many)
- **Cardinality:** One Resume Project contains multiple Experiences
- **Foreign Key:** Experience.project_id → Resume_Project.project_id
- **Delete Behavior:** CASCADE - When a resume project is deleted, all its work experiences are automatically deleted

### 3. Experience ↔ Verification_Request (One-to-Many)
- **Cardinality:** One Experience can have multiple Verification Requests (sent to different verifiers)
- **Foreign Key:** Verification_Request.experience_id → Experience.experience_id
- **Delete Behavior:** CASCADE - When an experience is deleted, all its verification requests are automatically deleted

### 4. Resume_Project ↔ Share_Link (One-to-Many)
- **Cardinality:** One Resume Project can have multiple Share Links (for different recipients or with different expiration dates)
- **Foreign Key:** Share_Link.project_id → Resume_Project.project_id
- **Delete Behavior:** CASCADE - When a resume project is deleted, all its share links are automatically deleted

### 5. User ↔ Session (One-to-Many)
- **Cardinality:** One User can have multiple active Sessions (e.g., logged in on multiple devices)
- **Foreign Key:** Session.user_id → User.user_id
- **Delete Behavior:** CASCADE - When a user is deleted, all their sessions are automatically deleted

### 6. Template (Standalone)
- **No foreign key relationships** - standalone reference table for template metadata

## Database Constraints

### Check Constraints

1. **User.tier:** Must be either 'normal' or 'premium'
2. **Experience.verification_status:** Must be 'not_requested', 'pending', 'verified', or 'rejected'
3. **Experience.end_date:** Must be NULL or greater than or equal to start_date
4. **Verification_Request.status:** Must be 'pending', 'verified', 'rejected', or 'expired'
5. **Share_Link.access_type:** Must be 'view' or 'edit'

### Unique Constraints

1. **User.email:** Each email address must be unique (for authentication)
2. **User.username:** Each username must be unique (for authentication)
3. **Verification_Request.verification_token:** Each verification token must be unique (for security)
4. **Share_Link.share_token:** Each share token must be unique (for security)
5. **Session.token:** Each session token must be unique (for authentication)
6. **Template.s3_path:** Each S3 path must be unique

### NOT NULL Constraints

All primary keys and foreign keys are NOT NULL. Most essential fields are also NOT NULL to ensure data integrity.

### Default Values

- User.tier: 'normal'
- User.created_at: CURRENT_TIMESTAMP
- Resume_Project.is_employed: FALSE
- Resume_Project.created_at: CURRENT_TIMESTAMP
- Resume_Project.updated_at: CURRENT_TIMESTAMP
- Experience.verification_status: 'not_requested'
- Experience.created_at: CURRENT_TIMESTAMP
- Experience.updated_at: CURRENT_TIMESTAMP
- Verification_Request.status: 'pending'
- Verification_Request.requested_at: CURRENT_TIMESTAMP
- Verification_Request.expires_at: CURRENT_TIMESTAMP + 30 days
- Share_Link.access_type: 'view'
- Share_Link.view_count: 0
- Share_Link.created_at: CURRENT_TIMESTAMP
- Session.created_at: CURRENT_TIMESTAMP
- Session.expires_at: CURRENT_TIMESTAMP + 7 days
- Template.created_at: CURRENT_TIMESTAMP

---

## Indexes for Performance Optimization

To ensure fast query performance, the following indexes are implemented:

### User Table
- Index on `email` (for login queries)
- Index on `username` (for login queries)

### Resume_Project Table
- Index on `user_id` (for fetching all projects of a user)

### Experience Table
- Index on `project_id` (for fetching all experiences in a project)
- Index on `verification_status` (for filtering by verification status)

### Verification_Request Table
- Index on `experience_id` (for fetching all verification requests for an experience)
- Index on `verification_token` (for fast token lookup during verification)
- Index on `status` (for filtering pending/verified requests)
- Index on `expires_at` (for finding expired requests for cleanup)

### Share_Link Table
- Index on `project_id` (for fetching all share links for a project)
- Index on `share_token` (for fast token lookup when accessing shared resumes)

### Session Table
- Index on `user_id` (for fetching all sessions for a user)
- Index on `token` (for authentication token lookup)
- Index on `expires_at` (for cleanup of expired sessions)

### Template Table
- Index on `template_name` (for searching templates by name)
- Index on `s3_path` (for fast path lookup)

---

## Database Technology

**Primary Database:** SQLite 3.x (for development)  
**Recommended for Production:** PostgreSQL 14+ or MySQL 8+

The database implementation uses SQLAlchemy ORM, which provides database-agnostic models that can work with SQLite, PostgreSQL, MySQL, and other SQL databases without code changes.

---

## Database Implementation

💻 **TODO: SOFTWARE TO DELIVER IN THIS SECTION**

The code repository must contain:

1. **The ORM models and functions** - `models.py` file with all SQLAlchemy models
2. **A .sql dump** (or similar data structure) of a database or the .db file (if you are using SQLite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.
3. **The scripts used to generate your database** (if any) - `setup_database.py` and `populate_database.py`
4. **A README.md file** containing:
   * All dependencies (external libraries) and how to install them
   * Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized
   * Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained
   * Instructions on how to setup and populate the database
5. **If you are using Python** a `requirements.txt` with the dependencies

✏️ *You do not need to write anything in this section, just complete the implementation.*

---

## Resources Allocation

| Task | Student | Estimated Time |
|------|---------|----------------|
| ERD Diagram Design | Fajr Naveed | 4 hours |
| SQL Schema Creation| Sillah Babar | 3 hours |
| ORM Models Implementation (models.py) | Sillah Babar  | 4 hours |
| Database Population Script (populate_database.py) | Faisal Khan | 6 hours |
| README Documentation | Sillah Babar/Faisal Khan | 2 hours |
| Review & Testing | All team members | 3 hours |
| **Total** | | **22 hours** |

## Reflections
## Sillah

I wrote the SQLAlchemy models and the SQL schema. The most valuable thing I
learned here was setting ON DELETE behaviour explicitly on every foreign key.
At first I assumed SQLite would handle it, but SQLite silently ignores foreign
key constraints unless PRAGMA foreign_keys = ON is set. I also learned that
the ORM model and the migration must agree — when I added a nullable column
to a model without a default, the existing rows in the dev database broke the
app. I would structure the populate_database script to be idempotent from the
beginning next time, rather than adding that as an afterthought.

