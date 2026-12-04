---
title: "Human Resources"
wiki_page_id: "pg-human-resources"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/hr/README.md](addons/hr/README.md)
- [addons/hr/__manifest__.py](addons/hr/__manifest__.py)
- [addons/hr/data/hr_demo.xml](addons/hr/data/hr_demo.xml)
- [addons/hr_skills/__manifest__.py](addons/hr_skills/__manifest__.py)
- [addons/hr_holidays/__manifest__.py](addons/hr_holidays/__manifest__.py)
- [addons/hr_recruitment/data/scenarios/hr_recruitment_scenario.xml](addons/hr_recruitment/data/scenarios/hr_recruitment_scenario.xml)
- [addons/hr_skills/data/hr_resume_demo.xml](addons/hr_skills/data/hr_resume_demo.xml)
</details>

# Human Resources

The Human Resources (HR) system centralizes employee information and manages organizational assets through a suite of integrated applications. It streamlines operations including recruitment, employee lifecycle management, skill tracking, time off, and periodic appraisals.

Sources: [addons/hr/README.md:1-10](addons/hr/README.md#L1-L10), [addons/hr/__manifest__.py:5-10](addons/hr/__manifest__.py#L5-L10)

## Employee Management

The core HR module manages the company address book and restricted employee records. It tracks contract dates and provides alerts for renewals. Managers oversee public and private data, including work locations, resource calendars, and department hierarchies.

Sources: [addons/hr/README.md:12-17](addons/hr/README.md#L12-L17), [addons/hr/data/hr_demo.xml:13-30](addons/hr/data/hr_demo.xml#L13-L30)

### Employee Data Model

The following table details key fields used in the `hr.employee` model as defined in demo data.

| Field | Description | Type |
| --- | --- | --- |
| `name` | Legal name of the employee | String |
| `user_id` | Linked system user account | Reference (`res.users`) |
| `department_id` | Assigned organizational unit | Reference (`hr.department`) |
| `job_id` | Official job position | Reference (`hr.job`) |
| `parent_id` | Direct manager for hierarchy | Reference (`hr.employee`) |
| `resource_calendar_id` | Working hours and schedule | Reference (`resource.calendar`) |
| `wage` | Monetary compensation | Float |
| `employee_type_id` | Nature of employment (Employee, Interim) | Reference (`hr.employee.type`) |

Sources: [addons/hr/data/hr_demo.xml:134-210](addons/hr/data/hr_demo.xml#L134-L210), [addons/hr/data/hr_demo.xml:354-370](addons/hr/data/hr_demo.xml#L354-L370)

### Organizational Hierarchy
The system represents departments in a tree structure where each department can have a parent department and a designated manager.

```mermaid
graph TD
    MGT[Management] --> ADM[Administration]
    MGT --> SLS[Sales]
    MGT --> RD[Research & Development]
    RD --> LTP[Long Term Projects]
    ADM --> EMP_A[Admin Employee]
    SLS --> EMP_B[Sales Employee]
```

The diagram shows the departmental nesting and employee assignment flow.
Sources: [addons/hr/data/hr_demo.xml:51-78](addons/hr/data/hr_demo.xml#L51-L78)

## Recruitment Process

Recruitment streamlines the indexing of resumes and tracking of applicants through a kanban interface. The system automates communications using email templates and organizes candidates into stages such as Qualification, First Interview, and Contract Proposal.

Sources: [addons/hr/README.md:20-27](addons/hr/README.md#L20-L27), [addons/hr_recruitment/data/scenarios/hr_recruitment_scenario.xml:71-97](addons/hr_recruitment/data/scenarios/hr_recruitment_scenario.xml#L71-L97)

### Applicant Lifecycle Flow

Applicants progress through stages defined in the recruitment scenario.

```mermaid
flowchart TD
    NEW[New] --> QUAL[Qualification]
    QUAL --> INT1[First Interview]
    INT1 --> INT2[Second Interview]
    INT2 --> PROP[Contract Proposal]
    PROP --> SIGN[Contract Signed]
    QUAL -.-> REF[Refused]
```

This flowchart illustrates the standard transition path for a job applicant.
Sources: [addons/hr_recruitment/data/scenarios/hr_recruitment_scenario.xml:186-250](addons/hr_recruitment/data/scenarios/hr_recruitment_scenario.xml#L186-L250)

## Skills and Resume Management

The Skills Management module introduces tracking for employee knowledge, education, and professional experience. It allows for the generation of employee CVs and maintains a history of skill levels.

Sources: [addons/hr_skills/__manifest__.py:12-15](addons/hr_skills/__manifest__.py#L12-L15), [addons/hr_skills/data/hr_resume_demo.xml:1-50](addons/hr_skills/data/hr_resume_demo.xml#L1-L50)

### Skill Data Structure

The `hr.resume.line` model tracks specific events in an employee's history.

*  **Education**: Tracks degrees and certifications (e.g., Master in Electrical Engineering).
*  **Experience**: Records job positions and responsibilities (e.g., Development team leader).
*  **Side Projects**: Documents additional contributions (e.g., Map Generator).

Sources: [addons/hr_skills/data/hr_resume_demo.xml:6-66](addons/hr_skills/data/hr_resume_demo.xml#L6-L66)

## Time Off and Attendance

The Time Off application manages vacation days, sick leave, and allocations. Employees submit requests that managers approve or reject. The system synchronizes these requests with the employee's agenda and calculates available balances based on accrual rules.

Sources: [addons/hr/README.md:38-43](addons/hr/README.md#L38-L43), [addons/hr_holidays/__manifest__.py:12-25](addons/hr_holidays/__manifest__.py#L12-L25)

### Attendance Tracking Process

```mermaid
sequenceDiagram
    participant E as Employee
    participant M as Manager
    participant S as System
    E->>S: Request Time Off
    S->>M: Notify Approval Required
    M->>S: Validate Request
    S-->>E: Update Balance & Agenda
```

This sequence diagram shows the interaction between the employee, manager, and system during leave validation.
Sources: [addons/hr_holidays/__manifest__.py:12-25](addons/hr_holidays/__manifest__.py#L12-L25)

## Summary

The Odoo Human Resources suite centralizes people management by integrating core employee records with specialized modules for recruitment, skills, and time off. It utilizes a hierarchical department structure and a staged recruitment workflow to automate administrative tasks and facilitate organizational growth.

Sources: [addons/hr/README.md:1-10](addons/hr/README.md#L1-L10), [addons/hr/__manifest__.py:1-20](addons/hr/__manifest__.py#L1-L20)
