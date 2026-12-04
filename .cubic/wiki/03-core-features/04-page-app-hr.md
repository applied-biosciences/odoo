---
title: "Human Resources"
wiki_page_id: "page-app-hr"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [addons/hr/README.md](addons/hr/README.md)
- [addons/hr/data/hr_demo.xml](addons/hr/data/hr_demo.xml)
- [addons/hr/data/scenarios/hr_scenario.xml](addons/hr/data/scenarios/hr_scenario.xml)
- [addons/hr_recruitment/data/scenarios/hr_recruitment_scenario.xml](addons/hr_recruitment/data/scenarios/hr_recruitment_scenario.xml)
- [addons/website_hr_recruitment/models/hr_job.py](addons/website_hr_recruitment/models/hr_job.py)
- [addons/hr/models/hr_employee.py](addons/hr/models/hr_employee.py)
- [addons/hr_attendance/models/hr_attendance.py](addons/hr_attendance/models/hr_attendance.py)
- [addons/hr_skills/data/hr_resume_demo.xml](addons/hr_skills/data/hr_resume_demo.xml)
</details>

# Human Resources

The Human Resources (HR) system manages employee information, recruitment processes, skill tracking, and organizational structures. It centralizes employee data in a digital address book and automates core HR operations such as contract renewals, attendance tracking, and performance appraisals. Sources: [addons/hr/README.md:1-15](addons/hr/README.md#L1-L15), [addons/hr/__manifest__.py:5-10](addons/hr/__manifest__.py#L5-L10)

## Employee Management

The system uses the `hr.employee` model to store personal and professional data. Employees are organized into departments and categories, allowing for hierarchical reporting structures and granular access control. Sources: [addons/hr/data/hr_demo.xml:20-40](addons/hr/data/hr_demo.xml#L20-L40), [addons/hr/data/scenarios/hr_scenario.xml:135-150](addons/hr/data/scenarios/hr_scenario.xml#L135-L150)

### Organizational Hierarchy

Employees report to managers defined at both the individual level and the department level. The `parent_id` field on the employee record establishes the direct reporting line, while the `coach_id` defines mentorship relationships. Sources: [addons/hr/data/scenarios/hr_scenario.xml:151-165](addons/hr/data/scenarios/hr_scenario.xml#L151-L165), [addons/hr/data/hr_demo.xml:43-60](addons/hr/data/hr_demo.xml#L43-L60)

```mermaid
graph TD
    Admin[Admin Employee] --> Dept_Sales[Sales Dept]
    Admin --> Dept_RD[R&D Dept]
    Dept_Sales --> Manager_Sales[Sales Manager]
    Dept_RD --> Manager_RD[R&D Manager]
    Manager_Sales --> Employee_1[Sales Consultant]
    Manager_RD --> Employee_2[Developer]
    Employee_2 -.-> Coach_Admin[Coach: Admin]
```

The diagram above shows the reporting structure where departments have assigned managers and employees report to these managers or specific coaches. Sources: [addons/hr/data/hr_demo.xml:614-635](addons/hr/data/hr_demo.xml#L614-L635), [addons/hr/data/scenarios/hr_scenario.xml:135-185](addons/hr/data/scenarios/hr_scenario.xml#L135-L185)

### Employee Data Components

| Component | Description |
| :--- | :--- |
| **hr.employee** | The central record for employee personal and work details. |
| **hr.department** | Organizational units (e.g., Sales, R&D) with hierarchical parents. |
| **hr.job** | Definitions of job positions including descriptions and requirements. |
| **hr.employee.category** | Tags used to group employees (e.g., "Trainer", "High Potential"). |
| **hr.work.location** | Physical or remote office locations for employees. |
Sources: [addons/hr/data/hr_demo.xml:43-155](addons/hr/data/hr_demo.xml#L43-L155), [addons/hr/data/scenarios/hr_scenario.xml:5-75](addons/hr/data/scenarios/hr_scenario.xml#L5-L75)

## Recruitment and Job Management

The recruitment system tracks job openings and candidate applications. The `hr.job` model defines the requirements for a role, while the `hr.applicant` model manages the lifecycle of a candidate through various recruitment stages. Sources: [addons/hr_recruitment/data/scenarios/hr_recruitment_scenario.xml:35-70](addons/hr_recruitment/data/scenarios/hr_recruitment_scenario.xml#L35-L70), [addons/website_hr_recruitment/models/hr_job.py:12-25](addons/website_hr_recruitment/models/hr_job.py#L12-L25)

### Job Publication and SEO

Job positions can be published to the company website. The `HrJob` class inherits from `website.published.multi.mixin` and `website.seo.metadata` to handle online visibility and search engine optimization. Sources: [addons/website_hr_recruitment/models/hr_job.py:12-20](addons/website_hr_recruitment/models/hr_job.py#L12-L20)

- **website_published**: A boolean field determining if the job is visible on the site.
- **website_description**: An HTML field containing the public-facing job description.
- **full_url**: A computed field that generates the job's URL using the website slug.
Sources: [addons/website_hr_recruitment/models/hr_job.py:48-65](addons/website_hr_recruitment/models/hr_job.py#L48-L65)

### Recruitment Workflow

Applicants progress through stages defined in the `hr.applicant` model. Tracking includes salary expectations, priorities, and recruitment sources (mediums). Sources: [addons/hr_recruitment/data/scenarios/hr_recruitment_scenario.xml:75-115](addons/hr_recruitment/data/scenarios/hr_recruitment_scenario.xml#L75-L115)

```mermaid
flowchart TD
    New[New Application] --> Qual[Qualification]
    Qual --> FirstInt[First Interview]
    FirstInt --> SecondInt[Second Interview]
    SecondInt --> Proposal[Contract Proposal]
    Proposal --> Signed[Contract Signed]
    Qual -- Refused --> Archive[Refused/Archived]
```

The flow diagram illustrates the standard progression of a candidate from initial application to a signed contract. Sources: [addons/hr_recruitment/data/scenarios/hr_recruitment_scenario.xml:230-295](addons/hr_recruitment/data/scenarios/hr_recruitment_scenario.xml#L230-L295)

## Skills and Resumes

The `hr_skills` module enables tracking of employee competencies and professional history. This data is stored using `hr.resume.line` for chronological events and `hr.skill` for specific capabilities. Sources: [addons/hr_skills/__manifest__.py:10-20](addons/hr_skills/__manifest__.py#L10-L20), [addons/hr_skills/data/hr_resume_demo.xml:5-15](addons/hr_skills/data/hr_resume_demo.xml#L5-L15)

### Resume Components

Resume lines are categorized by `line_type_id`, such as "Experience", "Education", or "Side Projects". Each line records a start date, end date, and a detailed description of the activity. Sources: [addons/hr_skills/data/hr_resume_demo.xml:25-60](addons/hr_skills/data/hr_resume_demo.xml#L25-L60)

```python
# Example of creating a versioned employee record with wage tracking
# Sources: [addons/hr/data/hr_demo.xml:312-320]
def create_version(self, vals):
    return self.env['hr.employee'].create({
        'date_version': vals.get('date_version'),
        'wage': vals.get('wage'),
        'contract_date_start': vals.get('contract_date_start')
    })
```

## Work Scheduling and Resource Allocation

HR utilizes resource calendars to define working hours. Calendars specify `hours_per_day` and `attendance_ids` to track availability. Sources: [addons/hr/data/hr_demo.xml:26-41](addons/hr/data/hr_demo.xml#L26-L41)

| Parameter | Type | Description |
| :--- | :--- | :--- |
| **hours_per_day** | float | Average work hours per day. |
| **full_time_required_hours** | float | Threshold for full-time status. |
| **attendance_ids** | one2many | Specific time slots for each day of the week. |
Sources: [addons/hr/data/hr_demo.xml:27-35](addons/hr/data/hr_demo.xml#L27-L35)

## Security and Access Rights

The HR module defines specific groups to control data visibility:
- **hr.group_hr_user**: Regular HR officers who manage day-to-day employee operations.
- **hr.group_hr_manager**: Managers with full access to sensitive data and configuration.
Sources: [addons/hr/data/hr_demo.xml:4-10](addons/hr/data/hr_demo.xml#L4-L10)

Summary: The Human Resources system provides a robust framework for managing the employee lifecycle, from recruitment and skills development to organizational hierarchy and work scheduling. It ensures data security through tiered access levels while providing public-facing recruitment tools integrated with the company website.
