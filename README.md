# Internship Projects: Full-Stack Web Apps with Supabase

Four web applications I designed and built during my internship at Sukh exim & associates pvt ltd. All share a **Supabase (PostgreSQL)** backend and use vanilla **HTML, CSS and JavaScript** on the front end.

> Demo note: the live demos use sample data only. No real employee or client information is included.

## Projects

| Project | Purpose | Live Demo |
|---|---|---|
| [People Desk Pro](./people-desk.html) | HR & employee portal | [View](https://taiyabakausar96-a1ly.github.io/internship-projects/people-desk.html) |
| [Trainer Portal](./trainer-portal.html) | Training & learning hub | [View](https://taiyabakausar96-a1ly.github.io/internship-projects/trainer-portal.html) |
| [Client Compliance Tracker](./compliance-tracker.html) | Client filings & document tracking | [View](https://taiyabakausar96-a1ly.github.io/internship-projects/compliance-tracker.html) |
| [NexaCore IT Website](./nexacore-website.html) | Company website with lead capture | [View](https://taiyabakausar96-a1ly.github.io/internship-projects/nexacore-website.html) |

## 1. People Desk Pro (HR Portal)
- Employee directory, departments and designations
- Attendance and session tracking
- Leave requests, holidays, announcements and notifications
- Document storage and profile avatars
- Daily quiz for employee engagement

## 2. Trainer Portal (SUKH EXIM People & Learning Hub)
- Training log and coaching records
- SOPs and training bundles
- Shipment Journey learning view
- Skill-gap and topic tracking
- Training acknowledgment documents
- Monthly overview dashboards

## 3. Client Compliance Tracker
- Secure login with Supabase Auth
- Client management and tax return tracking
- Document upload with Supabase Storage
- History / audit log of changes
- Dashboard of filing status

## 4. NexaCore IT Website
- Responsive marketing site: services, process, why us
- Contact form that saves leads to Supabase

## Tech Stack
- **Frontend:** HTML5, CSS3, JavaScript (ES6)
- **Backend:** Supabase (PostgreSQL, Auth, Storage, REST API)
- **Hosting:** GitHub Pages

## Run Locally
1. Create a free project at [supabase.com](https://supabase.com).
2. Create the tables each app uses (see the `.from('table_name')` calls in each `index.html`).
3. Enable **Row Level Security** on every table and add policies.
4. Replace `SUPABASE_URL` and the publishable/anon key at the top of each script with your own.
5. Open `index.html` in a browser.

## Security
Only the public **anon/publishable** key is used in front-end code. Data is protected with Row Level Security. Never commit a `service_role` key.

## Author
Taiyaba Kausar | LinkedIn:www.linkedin.com/in/taiyabakausar | Email:taiyabakausar1@gmail.com
