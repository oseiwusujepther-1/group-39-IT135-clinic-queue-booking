# Clinic Queue Booking System

## Project Proposal

| Document information | Details |
|---|---|
| **Project** | Clinic Queue Booking System |
| **Course** | IT135 — Software Engineering |
| **Team** | Group 39 |
| **Prepared by** | Group 39 project team |
| **Repository** | [GROUP-39-IT135-CLINIC-QUEUE-BOOKING](https://github.com/oseiwusujepther-1/GROUP-39-IT135-CLINIC-QUEUE-BOOKING) |
| **Submission date** | November 2026 |
| **Document status** | Initial project proposal |

---

## 1. Executive Summary

The Clinic Queue Booking System is a proposed web-based application that enables patients to create accounts, view clinic availability, book appointments, reschedule or cancel bookings, and monitor their place in a digital queue. Authorized clinic staff will manage schedules, appointments, patient queues, and operational reports through a secure staff interface.

The project addresses the inefficiency of paper-based records, telephone scheduling, and unmanaged physical waiting lines. By providing clear appointment information and real-time queue status, the system will reduce avoidable congestion, missed appointments, and administrative workload while improving the patient experience.

The initial solution will use PHP, MySQL or MariaDB, HTML, CSS, and JavaScript in a local or hosted LAMP/XAMPP environment. The system will also support optional integration with the Arkesel SMS gateway for confirmations, reminders, and queue notifications. Clinical decision-making remains outside the scope of this project.

---

## 2. Background and Problem Statement

Many clinics continue to manage appointments and queues through telephone calls, paper registers, or informal waiting lists. These methods present several operational challenges:

- Patients cannot easily determine whether a suitable appointment time is available.
- Reception staff must manually confirm appointments and update waiting lists.
- Double bookings and conflicting appointments may occur.
- Patients may not know their current queue position or estimated waiting time.
- Missed appointments and cancellations are difficult to track promptly.
- Clinic managers lack reliable data for evaluating waiting times and service demand.
- Sensitive patient information may be handled inconsistently across paper records and informal processes.

A centralized digital system can improve transparency and coordination by applying consistent booking rules, restricting information by user role, and maintaining one current source of appointment and queue data.

---

## 3. Project Aim

To develop a secure, responsive, and maintainable clinic appointment and queue-management system that supports patient self-service and efficient staff operations.

---

## 4. Project Objectives

The project will:

1. Allow patients to register, authenticate, and maintain the profile information needed for appointments.
2. Display appointment availability according to schedules maintained by authorized clinic staff.
3. Enable patients to book, review, reschedule, and cancel appointments.
4. Prevent double booking and maintain consistent appointment and queue records.
5. Provide patients and staff with current queue information.
6. Give authorized staff tools to manage clinic schedules, appointments, queue status, and daily reports.
7. Send optional SMS confirmations and reminders through Arkesel.
8. Apply role-based access control and protect private patient information.
9. Produce a tested, documented implementation suitable for demonstration in a local clinic environment.

---

## 5. Scope

### 5.1 Patient functions

- Account registration and secure authentication
- Profile viewing and updates
- Viewing available appointment dates and time slots
- Booking an available appointment
- Viewing appointment details and status
- Rescheduling or cancelling an eligible appointment
- Viewing queue position and queue status
- Receiving optional SMS confirmations, reminders, and queue updates

### 5.2 Staff functions

- Secure staff authentication and role-based authorization
- Creating and updating clinic schedules
- Viewing and managing patient appointments
- Checking patients into the daily queue
- Viewing and updating current queue status
- Calling or completing queue entries
- Recording cancellations and no-shows
- Reviewing basic daily appointment and queue reports

### 5.3 Administrative and technical functions

- Password hashing and server-side input validation
- Secure database storage and relationships
- Transactional booking and queue updates
- Validation and error feedback
- Notification and delivery-status logging
- Responsive desktop and mobile interfaces
- Automated tests for booking and queue behavior
- Setup, usage, and technical documentation

### 5.4 Exclusions

The initial release does not include:

- Online payments
- Telemedicine or video consultations
- Multi-clinic or multi-location support
- Medical record storage or clinical history management
- Automated clinical triage or medical advice
- Integration with a hospital information system
- Native Android or iOS applications
- Public production hosting or 24-hour technical support

---

## 6. Stakeholders

| Stakeholder | Interest and contribution |
|---|---|
| Patients | Convenient booking, clear appointment information, queue visibility, and status notifications |
| Reception staff | Efficient schedule and appointment management |
| Nurses and clinicians | An organized view of patients awaiting consultation |
| Clinic administrators | Better operational records and improved resource planning |
| Group 39 | Development, testing, documentation, integration, and project delivery |
| Arkesel | External SMS gateway for optional notifications |

---

## 7. Proposed Solution

The proposed solution is a role-based web application with separate patient and staff workflows.

### 7.1 Patient workflow

1. The patient creates an account and signs in.
2. The patient selects a clinic service and views available time slots.
3. The system validates the selected slot and confirms the booking.
4. The patient may review, reschedule, or cancel the booking where permitted.
5. On the appointment date, eligible patients check in and join the digital queue.
6. The patient monitors the current queue status.
7. SMS notifications are sent if the provider is configured.

### 7.2 Staff workflow

1. Authorized staff sign in through the staff interface.
2. Staff maintain clinic schedules and appointment availability.
3. Staff review appointments and check patients into the queue.
4. Staff update queue status as patients are called or served.
5. Staff record cancelled appointments or no-shows.
6. Staff view basic daily reports to assess clinic activity.

### 7.3 System architecture

The application will use a conventional three-tier architecture:

- **Presentation layer:** Responsive HTML, CSS, and JavaScript.
- **Application layer:** PHP controllers, authentication, validation, and queue services.
- **Data layer:** A relational MySQL or MariaDB database.

Shared database access and helper functions will reduce duplication and support consistent validation and error handling. Database transactions and constraints will protect against conflicting appointments and inconsistent queue updates.

---

## 8. Key Features

| Feature | Benefit |
|---|---|
| Secure accounts | Protects patient information and restricts staff actions |
| Appointment scheduling | Gives patients a clear view of available times |
| Conflict prevention | Prevents the same appointment slot from being booked repeatedly |
| Rescheduling and cancellation | Allows appointments to be managed without repeated calls |
| Digital queue | Provides clearer waiting information and an orderly calling process |
| Staff controls | Centralizes schedule, appointment, and queue administration |
| SMS integration | Supports confirmations and patient reminders |
| Operational reports | Provides basic records for follow-up and clinic planning |
| Responsive interface | Supports common desktop and mobile browsers |

---

## 9. Requirements Summary

### 9.1 Functional requirements

- A patient must authenticate before accessing private appointment information.
- The system must display availability maintained by authorized staff.
- A patient must be able to book an available slot.
- The system must prevent conflicting active bookings.
- A patient must be able to view, cancel, or reschedule an eligible appointment.
- Staff must be able to manage schedules and appointments.
- Staff must be able to update queue status.
- Patients and staff must receive clear success or failure feedback.
- SMS notifications must be optional and must not prevent core booking operations from functioning.

### 9.2 Non-functional requirements

- Passwords will be stored using PHP password hashing.
- Staff functions will require authentication and appropriate authorization.
- Patients will only access their own private booking information.
- The interface will be responsive and usable with desktop and mobile browsers.
- Database writes affecting appointments or queues will use appropriate constraints and transactions.
- Input will be validated on the server and errors will not expose credentials or implementation details.
- The system will include automated tests for key booking and queue rules.
- The codebase and setup instructions will support independent development and team review.

---

## 10. Development Method

The team will use **Agile Scrum** with three-week sprints.

### 10.1 Scrum activities

- Maintain a prioritized product backlog.
- Define a sprint goal and select a realistic set of backlog items.
- Develop features in separate branches.
- Review and integrate changes through pull requests.
- Hold brief regular check-ins.
- Demonstrate the completed increment at each sprint review.
- Conduct retrospectives and improve the next sprint.

### 10.2 Initial delivery sequence

| Increment | Principal output |
|---|---|
| Sprint 1 | Database setup, authentication, and basic patient and staff workflows |
| Sprint 2 | Appointment availability, booking rules, rescheduling, and queue check-in |
| Sprint 3 | Queue controls, SMS integration, reports, testing, and final documentation |

The team may adjust priorities if stakeholder feedback or integration testing identifies higher-risk work.

---

## 11. Project Team

Team roles will be assigned initially as follows and may rotate every three weeks.

| Name | GitHub username | Initial role | Responsibilities |
|---|---|---|---|
| Osei-wusu Jepther | oseiwusujepther-1 | Project manager | Planning, progress tracking, meeting coordination, and stakeholder communication |
| <--->|<---> | Lead developer | Application architecture, implementation, and integration |
|<---> |<---> | Tester | Test planning, defect reporting, regression testing, and acceptance verification |
|<--->|<---> | Documentation lead | Requirements, design, setup, test evidence, reports, and demonstration materials |

Although feature ownership is assigned, all team members share responsibility for backlog quality, code review, integration, testing, and final delivery.

---

## 12. Quality and Acceptance Criteria

The initial implementation will be accepted when:

1. A registered patient can authenticate and view private account information.
2. A patient can view availability and complete a valid appointment booking.
3. The system prevents the same active slot from being booked twice.
4. A patient can view or cancel an eligible appointment.
5. An authorized staff member can maintain clinic availability.
6. Staff can manage appointments and update queue status.
7. Queue and appointment changes preserve consistent status and produce clear feedback.
8. Core workflows are usable on desktop and common mobile browser sizes.
9. Passwords, private data, and staff functions are protected by appropriate controls.
10. Automated tests pass for the central booking and queue behaviors.
11. The repository contains current setup and usage documentation.

---

## 13. Tools and Technology

- PHP 8.1 or later
- MySQL or MariaDB
- HTML, CSS, and JavaScript
- XAMPP or an equivalent local PHP/MySQL environment
- Git and GitHub
- GitHub pull requests for code review
- Composer and PHPUnit for dependency management and testing
- Arkesel SMS gateway for optional notification integration
- Mermaid or PlantUML for supporting technical diagrams

---

## 14. Risk Management

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| SMS provider or network failure | Medium | Medium | Keep the SMS integration optional and log failures while preserving core functions |
| Conflicting team schedules | Medium | Medium | Use short asynchronous updates and maintain a visible backlog |
| Integration conflicts | Medium | High | Use feature branches, pull requests, regular integration, and shared interface decisions |
| Booking or queue inconsistency | Low | High | Use database constraints, transactions, server validation, and targeted tests |
| Unauthorized access or data exposure | Medium | High | Use authentication, role checks, password hashing, least-privilege access, and secure error handling |
| Scope expansion | Medium | High | Maintain the stated exclusions and prioritize Must requirements |
| Unvalidated stakeholder assumptions | Medium | Medium | Record decisions in elicitation notes and confirm workflows during sprint reviews |
| Insufficient testing time | Medium | High | Test core workflows continuously and reserve an integration and defect-fix period |

---

## 15. Success Measures

The project will be considered successful when it demonstrates:

- A complete patient registration and appointment workflow.
- Consistent schedule, booking, and queue records.
- Secure staff and patient access.
- Staff tools for managing appointments and queues.
- Optional SMS notifications with a documented fallback.
- Basic reporting for operational follow-up.
- Responsive, understandable patient and staff interfaces.
- Automated tests for key booking and queue rules.
- Current requirements, design, process, test, risk, and demonstration documentation.

---

## 16. Sustainability and Future Enhancements

After successful delivery of the initial system, future releases may consider:

- Online payment integration
- Telemedicine consultations
- Multi-clinic support
- Integration with an established hospital information system
- Calendar synchronization
- More detailed utilization and waiting-time analytics
- In-app push notifications
- Accessibility and internationalization improvements

These enhancements must not delay delivery of the initial clinic booking and queue-management scope.

---

## 17. Conclusion

The Clinic Queue Booking System provides a practical response to avoidable appointment and queue-management problems in clinics. The proposed system combines patient self-service, staff operational control, secure data management, and optional SMS communication in a small, maintainable implementation.

Using Agile Scrum and clearly assigned responsibilities, Group 39 will deliver the project incrementally, test core workflows, integrate team contributions, and document each major deliverable. The system has a realistic initial scope and can provide a strong foundation for future clinic-focused enhancements.
