# EduConnect – Education for Everyone

CSE 3100 Project Proposal, Department of CSE, Ahsanullah University of Science and Technology

## Team Members

| Student ID | Name | Email | Role |
| ----- | ----- | ----- | ----- |
| 00724105101014 | Sadia Islam Irina | irina.sadia@gmail.com | Front-end Developer |
| 00724105101020 | Mushfiqur Rahman Rishad | musfiqurrahaman291@gmail.com | Database |
| 00724105101022 | MD. Mushfiqur Rahman Mahin | mahin2069@gmail.com | Lead / Back-end Developer |

## Team Roles

| Role | Responsibilities |
| ----- | ----- |
| Front-end Developer – Sadia Islam Irina | Build the user interface with React.js, Tailwind CSS, and shadcn/ui; Ensure a responsive, accessible design; Integrate the front-end with back-end APIs and Recharts analytics |
| Lead / Back-end Developer – MD. Mushfiqur Rahman Mahin | Set up the Laravel REST API and PostgreSQL database; Handle JWT auth, RBAC, volunteer verification, notifications, and transactional logic; Deploy and manage back-end configuration |
| Database – Mushfiqur Rahman Rishad | Design and maintain the normalized PostgreSQL schema and ERD; Manage issues, milestones, and scrum tracking; Assist with front-end and back-end integration as needed |

## Project Overview

| Item | Description |
| ----- | ----- |
| Project Title | EduConnect – Education for Everyone |
| Objective | Connect verified university student volunteers with underprivileged school and college learners for free academic tutoring, subject-categorized study resources, and tracked volunteer teaching hours |
| Target Audience | University student volunteers, underprivileged school and college learners, and platform administrators |
| Project Category | Education Technology & Social Impact (Aligned with UN SDG 4, SDG 10, and SDG 17) |

## Project Features

| Feature | What it does |
| ----- | ----- |
| JWT Authentication & RBAC | Secure registration, bcrypt password hashing, and role-based access control for Volunteers, Learners, and Admins |
| Volunteer & Learner Profiles | Volunteers store university, department, student ID card, verification status, and total hours; learners store institution, grade level, and area |
| Admin Verification & Oversight | Admins verify volunteer student ID cards, manage academic subjects, and monitor platform metrics |
| Subjects & Availability | Volunteers map themselves to subjects with proficiency levels and set recurring weekly availability slots |
| Tutoring Session Scheduling | Learners request online (Google Meet) or offline sessions; volunteers accept, conduct, and update session status with automatic hour tracking |
| Study Resource Sharing | Volunteers upload subject-categorized study materials with titles and cloud file URLs for learners |
| Session Feedback System | Learners submit a numerical rating and comments for each completed tutoring session |
| Notifications | Session updates and alerts handled through the Laravel back-end |

## CRUD Operations

| Data | Create | Read | Update | Delete |
| ----- | ----- | ----- | ----- | ----- |
| Users & Profiles | Register account | View profile | Edit profile / verify volunteer | Deactivate account |
| Subjects | Add subject | Browse catalog | Edit subject / academic level | Remove subject |
| Availability Slots | Add weekly slot | View schedule | Edit time slot | Delete slot |
| Tutoring Sessions | Request session | View sessions | Accept / complete / update status | Cancel session |
| Study Resources | Upload material | Browse by subject | Edit title / link | Remove resource |
| Session Feedback | Submit feedback | View ratings | Edit comment | Remove feedback |

## API Endpoints

| Endpoint (approximate) | Purpose |
| ----- | ----- |
| POST /api/auth/register, /api/auth/login, /api/auth/logout | User registration and JWT sign-in/sign-out |
| GET, PUT /api/volunteers/{id}; PATCH /api/admin/volunteers/{id}/verify | Volunteer profiles and admin verification |
| GET, PUT /api/learners/{id} | Learner profile management |
| GET, POST /api/subjects; PUT, DELETE /api/subjects/{id} | Subject catalog management |
| GET, POST /api/availability; PUT, DELETE /api/availability/{id} | Volunteer weekly availability slots |
| GET, POST /api/sessions; PATCH, DELETE /api/sessions/{id} | Tutoring session requests, scheduling, and status updates |
| GET, POST /api/resources; PUT, DELETE /api/resources/{id} | Study material uploads and browsing |
| GET, POST /api/sessions/{id}/feedback | Post-session learner ratings and comments |
| GET /api/admin/analytics | Platform metrics (users, sessions, resources, total hours) |

## Tech Stack

| Layer | Choice |
| ----- | ----- |
| Back-end | Laravel (PHP) REST API |
| Front-end | React.js with Vite, Tailwind CSS, shadcn/ui, and Recharts |
| Rendering Method | Client-Side Rendering (CSR) |
| Database | PostgreSQL with Eloquent ORM |
| Authentication | JWT with role-based access control (RBAC) and bcrypt password hashing |
| Storage & Integrations | Cloud storage (study resources), Google Meet (online tutoring sessions) |
| Tools | Git and GitHub, VS Code |

## UI Design

| Screen | Main contents |
| ----- | ----- |
| Login & Register | Email, password, role selection (Volunteer/Learner), role-based redirect |
| Volunteer Dashboard | Verification status, subjects, weekly availability, upcoming sessions, total hours |
| Learner Dashboard | Browse verified volunteers by subject/availability, request sessions, access resources |
| Tutoring Sessions | Online/offline mode, schedule details, status tracking, post-session feedback form |
| Study Resources | Subject-filtered material list, upload form (for volunteers), download links |
| Admin Dashboard | Pending volunteer ID verifications, subject management, Recharts platform analytics |
| Design link (Figma) | [add Figma link] |

## Milestones

| Milestone | Features to implement |
| ----- | ----- |
| 1. Foundation (Weeks 1–3) | Requirement analysis, ERD design, PostgreSQL schema and migrations, Laravel/React setup, JWT auth, and user role profiles |
| 2. Core Operations (Weeks 4–6) | Admin volunteer verification, subjects and availability slots, tutoring session requests/scheduling, study resource uploads, and session feedback |
| 3. Insights and Release (Weeks 7–8) | Volunteer hour tracking, notifications, admin analytics dashboard, testing, debugging, and deployment |
