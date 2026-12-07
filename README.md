# VL ProLab: Video Lecture Production Workflow Portal

[![Next.js](https://img.shields.io/badge/Next.js-16-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-blue?style=for-the-badge&logo=react)](https://react.dev/)
[![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?style=for-the-badge&logo=prisma)](https://www.prisma.io/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql)](https://www.mysql.com/)
[![Railway](https://img.shields.io/badge/Deployed_on-Railway-0B0D0E?style=for-the-badge&logo=railway)](https://railway.app/)

**Live URL:** [https://vl-pro.christuniversity.in](https://vl-pro.christuniversity.in)

VL ProLab is an internal workflow automation portal developed for Christ University's online education division. It acts as the central system bridging academic staff (professors and teaching assistants) and media production teams (video editors), streamlining the lifecycle of video lecture production from initial planning and scripting to final publication.

---

## Scale & Impact

*   **Users:** **160** active users — supporting **138** teachers (professors), **21** video editors, as well as teaching assistants and administrative staff.
*   **Scope:** Organized across **4** academic schools/departments (*School of Commerce, Finance and Accountancy*, *School of Management*, *School of Science*, and *School of Social Sciences*) and **9** degree programs (`BCOM`, `BBA`, `MCOM`, `BCA`, `MCA`, `M.Sc. AI`, `M.Sc. Data Science`, `MA Economics`, and `MA English`).
*   **Throughput:** Orchestrated the production lifecycle of **3,961** video lecture topics, successfully transitioning **3,073** topics to published status across continuous production cycles (with **39** pending review).

---

## Key Platform Capabilities

*   **Institutional Hierarchy Management:** Full CRUD management across **Schools / Departments → Academic Programs → Courses → Units & Topics**, with cascading School and Programme filters and per-course Unit/Topic breakdowns.
*   **User & Course Assignment:** Searchable and filterable user directory supporting role-based access (`teacher`, `editor`, `teaching assistant`) and streamlined course-to-faculty assignment.
*   **10-Stage Production Lifecycle:** End-to-end topic tracking across `Planned`, `Draft`, `Scripted`, `Editing`, `Post Editing`, `Review`, `Under Review`, `Approved`, `Published`, and `Live`.
*   **Platform Analytics & Efficiency Matrix:** Program-filterable executive metrics featuring **Creation vs. Publishing** volume trends, **Content Status Overview**, a **Course Efficiency Matrix** (mapping course volume against pending reviews), and a **Program Distribution Overview**.

---

## My Role & Core Contributions

As an Internal Tools Development Intern on a 3-person team, my focus was on implementing core business features, managing asset compilation, and establishing development operations.

### 1. System Architecture & Portal Development
*   **Core Implementation:** Developed the Next.js and MySQL workflow automation portal that scaled to orchestrate **3,960+** content entities across **9** degree programs and **4** academic schools.
*   **File Ingestion:** Implemented the backend endpoints and frontend interfaces to handle the ingestion of lecture slide decks and reference materials from academic staff, integrating with the provided database schema.

### 2. Asset Compilation & Packaging
*   **Backend Packaging Utility:** Implemented backend packaging modules using `adm-zip` to compile multiple teacher reference documents in-memory into consolidated ZIP archives.
*   **Workflow Optimization:** This feature eliminated the need for video editors to download fragmented files individually, streamlining their asset retrieval process.

### 3. Development Operations & Documentation
*   **Git Collaboration:** Designed and enforced strict Git branching protocols (`main` for production, `dev` for staging, and `feature` branches) to coordinate the 3-person development cycle safely.
*   **Technical Documentation:** Authored comprehensive system documentation, including API references and deployment guides, to ensure maintainability and a smooth operational handoff.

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
*   **Backend:** Node.js, Next.js API Routes (Serverless/Edge capabilities)
*   **Database & ORM:** MySQL, Prisma 6
*   **Infrastructure:** Railway (Persistent Volume Mounts, Custom Subdomains)
*   **Key Libraries:** `bcryptjs` (auth), `adm-zip` (packaging), `react-dropzone` and `formidable` (uploads), Node `stream/promises` (I/O)
