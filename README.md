<h1 align="center">EduTrack Uganda</h1>

<h3 align="center">
Multi-Tenant Education Management SaaS Platform
</h3>

<p align="center">
Digital Education Management for Schools and Education Authorities
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Architecture-Multi_Tenant-2563EB?style=for-the-badge" alt="Multi-tenant architecture" />
  <img src="https://img.shields.io/badge/Platform-SaaS-16A34A?style=for-the-badge" alt="SaaS platform" />
  <img src="https://img.shields.io/badge/Market-Education-0891B2?style=for-the-badge" alt="Education" />
  <img src="https://img.shields.io/badge/Source-Proprietary-334155?style=for-the-badge" alt="Proprietary software" />
</p>

---

## Project Overview

EduTrack Uganda is a multi-tenant education management software platform designed to help educational institutions manage academic, administrative and financial operations through a centralized digital system.

The platform is designed for schools, district education offices and national education administrators, with role-specific workspaces and institutional data isolation.

**Developer:** James the Programmer

**Project type:** Full-Stack SaaS Application

**Target market:** Education and institutional management

---

## The Problem

Educational institutions often face challenges associated with:

- Paper-based learner records.
- Manual attendance registers.
- Fragmented academic records.
- Time-consuming report card preparation.
- Manual school fees tracking.
- Limited institutional reporting.
- Inconsistent administrative workflows.
- Difficulty consolidating education information.

EduTrack Uganda addresses these challenges through integrated digital management tools.

---

## Core Platform Modules

| Module | Capabilities |
|---|---|
| Institution Management | School registration, verification and administration |
| Learner Management | Registration, learner profiles and academic history |
| Teacher Management | Teacher accounts and teaching assignments |
| Attendance Management | Daily attendance registers, summaries and reports |
| Academic Management | Academic years, terms, subjects and assessments |
| Grading Management | Configurable institutional grading systems |
| Report Cards | Academic results and downloadable PDF reports |
| School Fees | Fee management and payment records |
| Subscription Management | SaaS plans, trials and subscription administration |
| Payment Management | Payment integration and verification workflows |
| District Administration | District-scoped institutional oversight |
| Platform Administration | Centralized system management |

---

## Supported Institution Types

The platform is designed to accommodate:

- Nursery and early childhood institutions.
- Primary schools.
- Secondary schools.
- Technical and vocational institutions.
- Tertiary and higher education institutions.

Institution-specific academic workflows are an important part of the platform's ongoing development.

---

## User Roles and Access Control

| Role | Responsibilities |
|---|---|
| System Administrator | Platform-wide administration |
| National Education Administrator | National-level education oversight |
| District Education Officer | District-scoped institutional management |
| School Administrator | Institution-level administration |
| Teacher | Assigned academic and attendance workflows |

Access permissions are enforced through server-side authorization and institutional scoping.

---

## System Architecture

```mermaid
flowchart TD
    A[Platform Users] --> B[Role-Specific Workspaces]
    B --> C[Next.js Application]
    C --> D[REST API Layer]
    D --> E[Authentication and Authorization]
    E --> F[Tenant Access Controls]
    F --> G[Business Logic]
    G --> H[Prisma ORM]
    H --> I[(PostgreSQL Database)]
    G --> J[Reporting and PDF Generation]
    G --> K[Payment Integration]
```

The architecture separates application interfaces, authorization, business logic and database operations.

---

## Technology Stack

### Frontend

![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0891B2?style=for-the-badge&logo=tailwindcss&logoColor=white)

### Backend and Database

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)

### DevOps and Infrastructure

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-15803D?style=for-the-badge&logo=supabase&logoColor=white)

---

## Application Security

Security engineering practices include:

- JWT-based authentication.
- Secure HTTP-only session cookies.
- Password hashing.
- Server-side role-based authorization.
- Institutional data isolation.
- API input validation.
- Restricted administrative operations.
- Subscription-based operational access.
- Controlled database migrations.
- Encrypted database backups.

Security controls are subject to ongoing testing and improvement.

---

## SaaS Business Architecture

EduTrack Uganda incorporates subscription management capabilities, including:

- Configurable subscription plans.
- Institution-level subscriptions.
- Trial periods.
- Subscription activation.
- Payment verification.
- Subscription cancellation workflows.
- Administrative subscription oversight.

The payment architecture is designed to support digital payment integrations and manual verification workflows.

---

## Software Engineering Practices

Development and release practices include:

- TypeScript type validation.
- Prisma schema validation.
- Automated unit testing.
- API authorization testing.
- Database migration validation.
- Git-based version control.
- GitHub Actions workflows.
- Encrypted database backups.
- Database restoration verification.
- Controlled production migration workflows.

---

## Engineering Challenges

### Multi-Tenant Architecture

Designing a centralized platform while maintaining institutional data boundaries.

### Authorization

Implementing different permissions for platform administrators, education officers, school administrators and teachers.

### Academic Workflows

Supporting configurable assessments, grading systems, academic periods and report generation.

### Financial Management

Managing subscription billing, school fees and payment verification workflows.

### Database Reliability

Maintaining database integrity through controlled migrations, backups and restoration verification.

---

## Project Screenshots

Verified screenshots using demonstration data will be published here.

Planned demonstrations include:

- Public landing page.
- School administration dashboard.
- Learner management.
- Teacher workspace.
- Attendance register.
- Academic assessment management.
- PDF report cards.
- School fees management.
- Platform administration.

---

## Live Demonstration

Public demonstration links will be added after verification.

---

## Development Status

EduTrack Uganda is an actively maintained software project.

This repository provides public project documentation and a professional engineering showcase.

It does not contain the proprietary application source code or production data.

---

## Intellectual Property and Privacy

EduTrack Uganda is proprietary software.

This public repository does not include:

- Private application source code.
- Database credentials.
- API secrets.
- Production database backups.
- Confidential institutional information.
- Personal learner records.

---

## Developer

**James the Programmer**

Full-Stack Software Developer & SaaS Builder

- GitHub: [mutijam88](https://github.com/mutijam88)
- Email: [james@salihosting.com](mailto:james@salihosting.com)
- Location: Uganda
- Availability: International and remote opportunities

---

<p align="center">
  <strong>EduTrack Uganda</strong>
</p>

<p align="center">
  Developed by James the Programmer
</p>

<p align="center">
  Building Software. Solving Problems.
</p>
