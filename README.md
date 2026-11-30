# 🎓 Smart Placement Management System

A Flask-based web application and REST API for coordinating student placement activities across students, recruiters, and placement officers.

## 🛑 Problem:

Colleges struggle to manage student profiles, resume verification, company drives, interview rounds, placement statistics, and recruiter feedback. Most colleges still depend on Excel sheets, WhatsApp groups, and emails. This makes it harder to maintain a consistent view of a student's placement progress.

## 💡 Solution:

Smart Placement Management System provides a shared web application (plus a documented JSON REST API) with role-oriented portals where:

* 🧑‍🎓 **Students** can maintain profile information, upload profile photos/resumes/certifications, browse job drives, apply, review application/interview information.
* 🏢 **Recruiters** can manage job drives, check candidate eligibility, review applicant profiles/documents, schedule interview rounds, provide feedback, and update round/application results.
* 💼 **Placement officers** can manage company profiles, publish job drives to eligible or additional students, verify resumes with remarks, track interviews, view analytics, and generate ReportLab PDF reports..

## 🔄 Request flow

1. 🌐 A client requests a web route, an API endpoint, or the interactive Swagger UI.
2. 🔀 Flask dispatches the request to the corresponding view function.
3. 🔒 Protected views validate JWT authentication using `Flask-JWT-Extended` along with role checks.
4. 🗄️ View functions query or update SQLAlchemy models.
5. 🖥️ The application renders a Jinja template (or custom `400`/`401`/`403`/`404`/`500` error page), redirects the browser, serves a downloadable file, returns a ReportLab PDF, or returns a JSON response for `/api/*` endpoints.
6. ✉️ Some workflows call the notification module, which sends email through Brevo.

## ✨ Features

### 🔐 Authentication:
* Student, recruiter, and placement-officer login pages.
* User registration with duplicate-email and password-confirmation checks.
* Passwords stored using Werkzeug password hashing.
* `Flask-JWT-Extended` authentication using HTTP-only access and refresh cookies (`set_access_cookies`, `set_refresh_cookies`) with `POST /logout` cookie clearing.
* CSRF protection on cookie-authenticated forms (`JWT_COOKIE_CSRF_PROTECT`, `JWT_CSRF_CHECK_FORM`, and global `csrf_token` template injection).
* Password-reset email flow using a time-limited signed token (one-hour maximum age).
* Custom HTTP error pages (`400.html`, `401.html`, `403.html`, `404.html`, `500.html`).

### 🧑‍🎓 Student workflows:
* **Dashboard (`/Student_Dashboard`):** Profile completion percentage, resume verification status, active applications count, upcoming interviews count, selections count, and quick-view tables for upcoming interviews, recent applications, and new job drives.
* **Profile (`/Student_Profile`):** View and update personal, academic, and professional link details with duplicate validation for mobile number, university roll number, LinkedIn, GitHub, Portfolio Website, LeetCode, and HackerRank.
* **Document & Photo Uploads:** Upload profile photo (`JPG`/`JPEG`/`PNG`, max 5 MB), resume (`PDF`, < 5 MB; re-uploading sets status to `Reuploaded`), and multiple certifications (`PDF`, < 5 MB), with dedicated download routes (`/Student_Profile?Download=download_resume`, `/student/certification/download`).
* **Job Drives (`/Student_Job_Drive`):** Automatic `Active`/`Expired` status updates based on deadlines, filter by `Active`/`Expired`, search by company or role, view full job descriptions in a modal, apply (requires `Verified` resume), or opt out of eligible drives.
* **My Applications (`/Student_Application`, `/Student_Application_Details`):** Status count cards (`Total`, `Shortlisted`, `Interview Scheduled`, `Selected`, `Rejected`), status filtering, company search, pagination (5 per page), and detailed application/interview-round tracking.
* **My Interviews (`/Student_interview`):** Separate paginated tables (5 per page) for Today's, Upcoming, and Past interviews with independent company search, meeting links, results, and feedback modals.

### 🏢 Recruiter workflows:
* **Dashboard (`/Recruiter_Dashboard`):** Open job drives count, total applicants, shortlisted count, selected count, per-drive stage breakdown table, and Today's Interviews list.
* **Job Drives (`/Job_drive`, `/Job_drive/add`, `/Job_drive/edit`, `/Job_drive/delete`):** Create, edit, soft-close (`status = 'Closed'`), search (company/title/location), and filter (`Active`/`Expired`) job drives with automatic deadline expiration and future-deadline validation.
* **Applicant Management (`/Recruiter_Application`, `/Schedule_Interview`, `/Student_Profile_Recruiter`):** Search drives, view job descriptions, inspect applicants with automatic `Eligible`/`Not Eligible` checks, view full candidate profiles (including resume/certification downloads and interview progress), shortlist candidates, schedule interview rounds, and mark candidates `Selected` or `Rejected`.
* **Interview Management (`/Recruiter_Interview`):** Paginated Today's and Upcoming interview tables with search, meeting links, Add/View feedback modals, and `Pass` (`Cleared`) / `Reject` (`Rejected`) round result actions.

### 💼 Placement-officer workflows:
* **Dashboard (`/Placement_officer_dashboard`):** Current-year placement percentage, unverified resumes count, today's interview count, active posted job drives count, Active Job Drives summary, and New Job Drives awaiting posting.
* **Companies (`/Companies_info`, `/Company/add`, `/Company/edit`, `/Company/delete`):** Paginated (10 per page) company directory with search (company name, industry, HR name), side-by-side details panel, add/edit/delete operations, duplicate email/phone validation, and company logo upload (`JPG`/`JPEG`/`PNG`, < 5 MB).
* **Job Drive Publishing & Tracking (`/Placement_officer_Recruiter_Job_drive`, `/Post_Job_Drive`, `/Placement_officer_Job_drive`):** Review unposted drives (`Active`/`Expired` + search), select eligible or additional students (including re-recommending previously opted-out students), publish drives (`posted = 'Y'`), edit posted drives, and track all applicants (`Applied`, `Recommended`, `Opted out`) along with their profiles and interview progress.
* **Interviews (`/Placement_Officer_Interview`):** Today's, Upcoming, and Past interview tables with independent search, pagination (5 per page), and feedback modals.
* **Students (`/students`):** Paginated student directory (5 per page) with name search and multi-filter (`Resume status`, `Graduation year`, `Branch`), full student details view, resume verification/rejection, resume remarks (`resume_remark`), manual `Placed` status marking, and application history.
* **Analytics (`/Analytics`):** Graduation-year filter, KPI cards (Total/Placed/Unplaced students, Placement Percentage, Highest/Average Package), and interactive **Chart.js** charts (Company Participation, Branch-wise Placements, Resume Verification Status, Overall Application Pipeline).
* **Reports (`/Reports`):** Generates downloadable/inline-previewed **ReportLab** PDF reports with filters for **Student Report** (branch, year, resume status, placement status), **Company Report** (company, industry, year), and **Placement Report** (company, branch, year).


### 🔌 REST API & Swagger Documentation
* **`api.py` (`api_bp`, prefix `/api`):** Exposes JSON endpoints for authentication (`POST /api/login`) and Student, Recruiter, and Placement Officer workflows (`/api/student/*`, `/api/recruiter/*`, `/api/Job_drive/*`, `/api/Placement_officer_*`, `/api/students`, `/api/Companies_info`, `/api/Company/*`, `/api/Post_Job_Drive`).
* **Swagger UI (`/swagger/` & `/apispec.json`):** Powered by `Flasgger` and OpenAPI YAML specs under `swagger/`, supporting Bearer JWT authorization testing directly in the browser.

### 📢 Notifications:
The notifications.py module integrates with Brevo's transactional email client. 

* 📩 **To students**, it sends notification for registration, resume review, new placement opportunities, application status changes(shortlisted,Interview round cleared, selected, rejected) and interview events (scheduled, selected, rejected). 
* 📩 **To placement officer**, it sends notification when New job drive created by recruiter, Student applies for a job, Student opts out of a job drive, Student shortlisted, Student selected, Student rejected, Interview scheduled, Interview round cleared, Interview round rejected, Resume reuploaded.
* 📩 **To recruiter**, it sends notification when New applicants apply for job drives.

## 🛠️ Technology Stack

| 💻 Technology / Package | 🎯 Purpose |
|---|---|
| 🐍 **Python** | Main programming language (uses standard-library modules including `zoneinfo`, `datetime`, `io`, `os`). |
| 🌐 **Flask** | Web framework for routes, request handling, blueprints, redirects, flash messages, error handlers, and responses. |
| 🧩 **Flask-JWT-Extended** | Creates and validates access/refresh JWTs in HTTP-only cookies (with CSRF protection & auto-refresh) and Bearer headers. |
| 📖 **Flasgger** | Serves interactive Swagger UI (`/swagger/`) and OpenAPI specs (`/apispec.json`) from `swagger/*.yml`. |
| 🗄️ **Flask-SQLAlchemy** | Connects Flask to SQLAlchemy models, pagination, and database sessions. |
| 🔗 **SQLAlchemy** | ORM and query layer for users, students, companies, job drives, applications, and interview rounds. |
| 🐘 **psycopg2-binary** | PostgreSQL driver when the configured `SQLALCHEMY_DATABASE_URI` uses PostgreSQL. |
| 🛡️ **Werkzeug** | Password hashing and verification, secure filename handling, and WSGI utilities. |
| 🎨 **Jinja2** | Server-side HTML templating for dynamic pages and error templates in `templates/`. |
| 🧾 **HTML, CSS and JavaScript** | User interface built with HTML templates, CSS, and vanilla JavaScript. |
| 📊 **Chart.js** | Client-side charting library (loaded via CDN) for Placement Officer analytics bar and doughnut charts. |
| 💠 **Bootstrap Icons** | Icon library (loaded via CDN) used in the Placement Officer analytics dashboard. |
| 🔤 **Font Awesome** | Icon font and CSS assets included under `fonts/font-awesome-4.7.0/`. |
| 🔣 **Material Design Iconic Font** | Additional icon font and CSS assets under `fonts/iconic/` and `static/`. |
| 🔠 **Poppins** | Typography assets included in the repository (`css/main.css`). |
| ⚙️ **python-dotenv** | Loads environment variables (`SECRET_KEY`, `SQLALCHEMY_DATABASE_URI`, `JWT_SECRET_KEY`, `JWT_COOKIE_SECURE`, `BREVO_API_KEY`) from `.env`. |
| 🔑 **itsdangerous** | Generates and verifies signed, time-limited tokens for password resets. |
| 📄 **ReportLab** | Generates formatted PDF reports (Student, Company, and Placement reports) for placement officers. |
| 📧 **Brevo Python SDK (`brevo-python`)** | Sends transactional email notifications and password-reset emails via Brevo. |
| 🚀 **Gunicorn** | WSGI HTTP server dependency for production deployment. |
| 🧪 **pytest** | Automated testing framework configured via `pytest.ini` and `conftest.py`. |

