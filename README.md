# VL ProLab: Video Lecture Production Workflow Portal

[![Next.js](https://img.shields.io/badge/Next.js-14+-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18-blue?style=for-the-badge&logo=react)](https://react.dev/)
[![Prisma](https://img.shields.io/badge/Prisma-ORM-2D3748?style=for-the-badge&logo=prisma)](https://www.prisma.io/)
[![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql)](https://www.mysql.com/)
[![Railway](https://img.shields.io/badge/Deployed_on-Railway-0B0D0E?style=for-the-badge&logo=railway)](https://railway.app/)

**Live URL:** [https://vl-pro.cucs.in]

VL ProLab is an internal workflow automation portal developed for a university's online education division. It acts as the central system bridging academic staff (professors) and media production teams (video editors), streamlining the lifecycle of video lecture production from initial scripting to final publication.

---

## Scale & Impact

*   **Users:** Supported 95+ professors, 20+ video editors, and administrative staff.
*   **Scope:** Managed content across 9 university degree programs (including M.Sc. AI, M.Sc. Data Science, and MCA).
*   **Throughput:** Orchestrated the production lifecycle of 1,730+ video lecture topics, successfully transitioning 1,220+ topics to active publication over a 2-month development cycle.

---

## My Role & Core Contributions

As an Internal Tools Development Intern on a 3-person team, my focus was on implementing core business features, managing asset compilation, and establishing development operations.

### 1. System Architecture & Portal Development
*   **Core Implementation:** Developed the Next.js and MySQL workflow automation portal to orchestrate 1,730+ content entities across 9 degree programs.
*   **File Ingestion:** Implemented the backend endpoints and frontend interfaces to handle the ingestion of lecture slide decks and reference materials from academic staff, integrating with the provided database schema.

### 2. Asset Compilation & Packaging
*   **Backend Packaging Utility:** Implemented backend packaging modules using `adm-zip` to compile multiple teacher reference documents in-memory into consolidated ZIP archives. 
*   **Workflow Optimization:** This feature eliminated the need for video editors to download fragmented files individually, streamlining their asset retrieval process.

### 3. Development Operations & Documentation
*   **Git Collaboration:** Designed and enforced strict Git branching protocols (`main` for production, `dev` for staging, and `feature` branches) to coordinate the 3-person development cycle safely.
*   **Technical Documentation:** Authored comprehensive system documentation, including API references and deployment guides, to ensure maintainability and a smooth operational handoff.

---

## System Previews

### Admin Dashboard & Operational Scale
<img width="1870" height="607" alt="image" src="https://github.com/user-attachments/assets/e13dd7f4-2bcc-4179-8296-e58313f1f420" />

### Platform Metrics & Workflow Distribution
<img width="1870" height="972" alt="image" src="https://github.com/user-attachments/assets/1fcca660-a483-4628-8849-4697b87c916a" />

### Course Efficiency Matrix
<img width="1870" height="471" alt="image" src="https://github.com/user-attachments/assets/b7bfb411-3851-4a76-b7a7-b5ea4099b887" />

---

## Technical Architecture

*   **Frontend:** React 18, Next.js 14+ (App Router), Material UI (MUI), Tailwind CSS
*   **Backend:** Node.js, Next.js API Routes (Serverless/Edge capabilities)
*   **Database & ORM:** MySQL, Prisma ORM
*   **Infrastructure:** Railway (Persistent Volume Mounts, Custom Subdomains)
*   **Key Libraries:** `bcryptjs` (auth), `adm-zip` (packaging), Node `stream/promises` (I/O)
