# VL ProLab: Video Lecture Production Workflow Portal

[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-blue?style=for-the-badge&logo=react)](https://react.dev/)
[![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?style=for-the-badge&logo=prisma)](https://www.prisma.io/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql)](https://www.mysql.com/)
[![Railway](https://img.shields.io/badge/Deployed_on-Railway-0B0D0E?style=for-the-badge&logo=railway)](https://railway.app/)

**Live URL:** [https://vl-pro.christuniversity.in](https://vl-pro.christuniversity.in)

VL ProLab is an internal portal for Christ University's online education division. Academic staff (teachers and teaching assistants) and the video production team (editors) use it to move each video lecture topic from planning, through script and material submission, editing and review, to publication.

---

## Scale & Impact

*Figures are from the live admin dashboard (see screenshots below).*

*   **Users:** **160** users, including **138** teachers and **21** video editors, plus teaching assistants and admins.
*   **Scope:** **4** schools / departments (*School of Commerce, Finance and Accountancy*, *School of Management*, *School of Science*, *School of Social Sciences*) and **9** programs (`BCOM`, `BBA`, `MCOM`, `BCA`, `MCA`, `MAI`, `MDS`, `MAECO`, `MAENG`).
*   **Throughput:** **3,961** lecture topics tracked, **3,073** published, **39** pending review.

---

## Key Platform Capabilities

*   **Institutional Hierarchy:** Schools → Programs → Courses → Units → Topics, with create, edit and delete at each level, cascading School / Programme filters, and a per-course breakdown of units and topics.
*   **Role-Based Access:** Five roles (`Admin`, `Teacher`, `Teaching Assistant`, `Editor`, `Publisher`), each carrying permission flags (edit courses, manage system, upload, approve, publish). Admins manage a searchable user directory and assign courses to staff.
*   **Production Workflow:** Each topic moves through eight statuses: `Planned` → `Scripted` → `Editing` → `Post-Editing` → `Ready for Video Prep` → `Under Review` → `Approved` → `Published`.
    *   A teacher's first material upload moves a topic from `Planned` to `Scripted`.
    *   Approving the materials moves it to `Editing` for the assigned editor.
    *   Editors submit the video link and move the topic forward.
    *   Teacher feedback sends it back to `Post-Editing`, with review notes for the editor.
    *   Uploads lock once a topic is past `Scripted`, so materials can't change under an editor.
*   **Teacher Material Upload & Packaging:** Teachers submit a slide deck, a course document, and any number of reference files. The reference files are zipped on upload, so editors download each topic as three files with standard names (see [Asset Packaging](#2-multi-file-material-upload--packaging)).
*   **Platform Metrics:** Filterable by program. Shows totals (topics, users, published, pending), a **Creation vs Publishing** timeline, a **Content Status Overview** (statuses grouped into Draft / Review / Live), a **Course Efficiency Matrix** (published count vs. review backlog per course), and a **Distribution Overview** (by program, or by course when a program is selected).

---

## My Role & Contributions

I was a development intern on a 3-person core team. My contributions:

### 1. Foundation: Roles, Navigation & Data Model
*   **Role-Based Workflows:** Built the first role-based flows for teachers and admins: the login route and page, admin pages for creating schools, programs and courses with their API routes, and the navigation APIs and pages for browsing Schools → Programs → Courses → Units.
*   **Unit Creation:** Built the teacher-facing "create unit" feature (page and API route).
*   **Database Schema:** Wrote the initial MySQL schema, the DDL change scripts, a schema reference document, and test data.

### 2. Multi-File Material Upload & Packaging
*   **Typed Upload Interface:** Built the teacher-side drag-and-drop upload (`react-dropzone`) with separate slots for each kind of material: a slide deck (`.ppt`/`.pptx`), a course document (`.pdf`/`.doc`/`.docx`), and any number of reference files of any type. All of them go to the backend in a single `FormData` request.
*   **Upload-Time Packaging:** Connected the upload to the backend packaging step. When the files arrive, the reference files are bundled into one ZIP in memory with `adm-zip`. The ZIP is saved next to the slide deck and document in a per-topic folder on persistent storage.
*   **Workflow Optimization:** Editors download each topic's materials as three files with standard names (e.g. `U01V03 - Topic - Teacher.zip`) instead of collecting many loose uploads one by one.
*   **Download Naming Fixes:** Fixed and restored the file-naming logic for downloads (unit number, topic number, topic title, teacher name).

### 3. UI & Usability
*   **Toast Notifications:** Built a reusable toast component, used for feedback on teacher actions.
*   **Admin & Editor Dashboards:** Added the admin dashboard's link to the metrics page, made card sizes consistent across the admin, teacher and editor dashboards, and showed the file name and course name on the editor dashboard.
*   **Credits Page:** Built and refined the project credits page.

### 4. Development Operations & Documentation
*   **Branching Workflow:** Designed and documented the team's Git workflow: `main` for production, `dev` for staging, and short-lived `feature/*` / `fix/*` branches, with changes reaching `main` through pull requests.
*   **Technical Documentation:** Wrote the project docs: API reference, deployment guide, feature overview, tech-stack and setup guide, and Git workflow guide.

---

## System Previews

### Admin Dashboard & User Management
![Admin Dashboard and Users List](assets/admin-dashboard.png)

### Platform Metrics & Content Status Overview
![Platform Metrics](assets/platform-metrics.jpg)

### Course Efficiency Matrix & Program Distribution
![Course Efficiency Matrix and Distribution Overview](assets/course-efficiency-distribution.png)

### Schools / Departments
![Schools and Departments](assets/schools-departments.png)

### Academic Programs
![Academic Programs](assets/academic-programs.png)

### All Courses (Filtered by School & Programme)
![All Courses Filtered by School](assets/courses-by-school.png)
![All Courses Filtered by Programme](assets/courses-by-programme.png)

---

## Technical Architecture

*   **Frontend:** React 19, Next.js 16 (App Router), Material UI 7, Tailwind CSS 4, Framer Motion, Recharts
*   **Backend:** Next.js Route Handlers (Node.js runtime)
*   **Database & ORM:** MySQL, Prisma 6
*   **Infrastructure:** Railway (standalone Next.js build, persistent volume for uploaded files, custom subdomain)
*   **Key Libraries:** `bcryptjs` (password hashing), `adm-zip` (packaging), `react-dropzone` and Web `FormData` (uploads), Node `stream/promises` (streaming uploads to disk)

