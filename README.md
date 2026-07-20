# Cascade Ridge College
### Organization Profile & Foundation Document

> This document serves as the foundational reference for the Cascade Ridge homelab project. Cascade Ridge is a fictional organization created to give real-world context to the network architecture, security policy, and documentation practices demonstrated in this repository. Every technical decision in this project is designed to trace back to a business need described here.

---

## 1. Overview

**Cascade Ridge College** is a small, residential, public four-year college specializing in environmental science, ecology, and sustainability studies. It is part of the **Willow Fork State University System**, a small public system serving a semi-rural/exurban region — a mix of small towns, forest, and farmland within reach of a mid-size city.

Cascade Ridge combines a traditional residential undergraduate experience with a strong applied-research identity, anchored by an on-campus research greenhouse complex and a remote field station situated within a protected watershed.

| | |
|---|---|
| **Type** | Public four-year residential college (environmental science focus) |
| **Governance** | Board of Trustees; part of the Willow Fork State University System |
| **Enrollment** | ~1,400 students (undergraduate, residential-majority) |
| **Staff/Faculty** | ~180 (faculty, administrative, research, and operations staff) |
| **Site(s)** | Main residential campus + remote field research station (~1 hour from campus) |
| **Founded** | ~35 years ago, as a specialized environmental sciences college within the system |

---

## 2. Mission, Vision & Values

**Mission**
Cascade Ridge College prepares students for lives of scientific rigor and civic stewardship by combining a rigorous liberal arts foundation with hands-on environmental research — training scientists, policymakers, and citizens equipped to understand and address the environmental challenges of their time.

**Vision**
A community of scholars — students, faculty, and researchers — whose work moves fluidly between the classroom, the lab, and the field, producing graduates who lead with both scientific rigor and genuine care for the land and communities they study.

**Values**

- **Stewardship** — We take responsibility for our impact, on land, in research, and in community.
- **Curiosity** — Original inquiry and real fieldwork are core to how we teach, not an addition to it.
- **Rigor** — Environmental and interdisciplinary study is held to the same rigorous standard as any traditional science program.
- **Belonging** — Every student, regardless of background, has a place in this college's academic and residential community.
- **Transparency** — With students, families, funders, and the university system, in how we operate and how we handle their data and trust.

---

## 3. University System Backstory

Cascade Ridge College is chartered within the **Willow Fork State University System**, a small public university system formed in the early 2000s through the consolidation of several smaller regional colleges seeking to share administrative resources, financial aid processing, and IT infrastructure. This consolidation history is treated as canon for the project: it explains inherited inconsistencies (legacy naming conventions, ad hoc network segments, uneven documentation across campuses) that a modern IT effort would reasonably need to standardize.

Cascade Ridge was established as the system's dedicated environmental sciences campus, built around a donated tract of land that included what is now the college's remote field research station. It operates with substantial academic and operational autonomy — its own budget, admissions, and IT decision-making — but still reports to the system office for compliance, financial aid administration, and shared services.

**System ↔ Campus relationship (for later WAN/VPN work):**

- The system office handles central financial aid processing, system-wide HR/payroll, and sets baseline security and data-handling policy across all system campuses.
- Cascade Ridge manages its own local network and IT operations but must meet system-wide minimum standards and report upward.
- Cascade Ridge's own remote field research station is treated as a satellite site of the *campus itself* — a natural, well-justified case for site-to-site connectivity (a remote facility with limited connectivity, sensitive research data, and IoT sensor equipment reporting back to the main campus).

---

## 4. Organizational Structure

**Executive Leadership**
- President — overall institutional leadership; reports to the Willow Fork State University System Board of Trustees
- Provost / VP of Academic Affairs — oversees all academic departments and faculty
- VP of Student Affairs — residence life, student services, campus safety
- VP of Finance & Administration — budget, facilities, HR
- VP of Research — oversees the field research station and sponsored research programs

**Academic & Research**
- ~70 faculty across environmental science, ecology, biology, earth systems, environmental policy, and a general liberal arts core
- Dean of Faculty
- Registrar's Office — enrollment, records, transcripts
- Director of the Field Research Station — manages the remote site, research scheduling, and equipment
- Research Computing/Data Manager — supports faculty and student research data needs

**Student Affairs & Residential Life**
- Dean of Students
- Residence Life Coordinators (dorm-based staff)
- Campus Safety / Public Safety Office
- Health & Counseling Services
- Career Services

**Operations & Support**
- Facilities & Grounds (including the on-campus greenhouse complex)
- IT Department — small, centralized team supporting academic, administrative, residential, and research systems, with baseline policy set by the system office
- Dining Services (in-house or contracted)

**Governance**
- Board of Trustees (system-level)
- Faculty Senate (campus-level, academic governance)
- Student Government Association

---

## 5. Facilities

- **Main academic buildings** — classrooms, labs, library, administrative offices
- **Residential dorms** — housing the majority of the undergraduate population
- **On-campus research greenhouse complex** — supports coursework and faculty/student research
- **Student center, dining hall, and recreational facilities**
- **Remote field research station** — approximately one hour from the main campus, situated within a protected watershed; used for ecological fieldwork, long-term environmental monitoring, and student research placements. Has limited on-site staffing and connectivity, and hosts environmental sensor equipment (weather stations, water quality monitoring) that reports data back to the main campus.

---

## 6. Funding & Stakeholders

**Funding sources:**
- State appropriation via the Willow Fork State University System
- Tuition and residential fees
- Sponsored research funding (NSF, EPA, and private environmental foundations)
- Alumni giving and a modest institutional endowment

**Key stakeholders:**
- Students and families
- Faculty and research staff
- Willow Fork State University System (system office, Board of Trustees)
- Research sponsors and grant funders
- Accrediting bodies
- Local community and watershed/land-use partners near the field station

---

## 7. Compliance Drivers

These are the real-world regulatory frameworks used to justify security and access control decisions elsewhere in this project:

- **FERPA** — Family Educational Rights and Privacy Act (protection of student education records)
- **Title IX** — governs handling of related records and reporting processes
- **Clery Act** — campus safety reporting requirements for a residential institution
- **Research compliance** — Institutional Review Board (IRB) requirements for human-subjects research; biosafety protocols for lab-based research
- **Sponsored research/grant compliance** — data handling and reporting obligations tied to federal and private research funding
- **State public-institution reporting requirements** — enrollment, financial aid, and outcomes reporting to the system office and state

---

## 8. Growth Trajectory

Used to frame the phased roadmap for this project:

- **Year 1** — Single main campus; core infrastructure and residential/academic operations established.
- **Year 2** — Expansion of the on-campus research greenhouse complex and formalization of the remote field research station's connectivity and equipment.
- **Year 3** — Addition of a second remote research partnership site or expanded field station footprint, introducing a formal need for reliable multi-site connectivity between the main campus, the field station, and the system office.

---

## About This Project

This organization profile is the foundation for a homelab project designed to mirror enterprise-realistic IT and network architecture. Technical documentation — network diagrams, IPAM records, firewall policy, SOPs, runbooks, and Architecture Decision Records (ADRs) — is built to reflect the operational and compliance needs of Cascade Ridge College as described above.
