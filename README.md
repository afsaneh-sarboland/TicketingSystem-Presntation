# IT Ticketing System

**An internal Django application for tracking IT requests and identifying recurring infrastructure problems.**

[Workflow](#ticket-management-workflow) · [Dashboard](#management-dashboard) · [Reports](#analytics-and-reporting) · [Screenshots](#screenshots) · [Mobile](#mobile-interface)

## Project overview

I developed and deployed this system for an internal IT support team. Employees use it to follow their requests, support agents manage their workload, and managers review service patterns. The live system has recorded **approximately 500 tickets**.

> This repository is a product showcase. All names, messages and figures in the screenshots are sample data. The interface is shown in its original Persian.

## Business problem

Employees used to contact IT by phone. When an agent was unavailable, the caller sometimes had to wait for a callback. For the team, a series of separate calls made it difficult to see when several people were reporting the same issue.

## Solution

Employees can submit a request directly and check its status. The support team can categorize, prioritize and assign each ticket. The same application turns those records into management reports.

## Key features

| Role | What they can do |
| --- | --- |
| Employee | Describe a problem, attach a screenshot and follow the conversation. |
| Support agent | Review the category and priority, manage assignments and update ticket status. |
| Manager | Review workload, agent performance, response trends and recurring issues. |

## Technology stack

**Application** · Python and Django<br>
**Database** · PostgreSQL<br>
**Deployment and services** · Linux, Gunicorn and Redis

## Ticket management workflow

```mermaid
flowchart TD
    A[Employee submits a ticket] --> B[Categorize the request]
    B --> C[Set priority]
    C --> D[Assign a support agent]
    D --> E[Agent updates the ticket status]
    E --> F[Employee checks progress]
```

## Management dashboard

I implemented the dashboard and analytical reports within Django. Managers can compare open requests with the ticket volume over time and see how work is distributed across agents.

![Persian management dashboard showing open tickets, a ticket trend line, agent workload and frequent issues](screenshots/dashboard-checkmark.png)

*Dashboard overview with sample support activity for the selected period.*

## Analytics and reporting

| Management question | Report to review |
| --- | --- |
| Where is demand coming from? | Ticket counts by user and department |
| Which problems keep coming back? | Recurring categories and frequently reported infrastructure issues |
| How is the team responding? | Response rate trends and individual agent performance |

![Persian IT performance report with summary cards, ranked issue categories and recent events](screenshots/report-checkmark.png)

*The report groups frequent requests so the team can decide which issues warrant investigation.*

## Business impact

Employees can check progress without waiting for a return call. The IT team has used recurring issue reports to troubleshoot equipment and improve network infrastructure.

## Screenshots

<details>
<summary>Submit a request for a network outage</summary>

![Persian ticket form showing a network outage, suggested category, priority and attachment field](screenshots/new-ticket-checkmark.png)

*The employee describes the outage and reviews the suggested category before submitting.*

</details>

<details>
<summary>Follow a conversation with a support agent</summary>

![Persian ticket thread with messages, assigned agent, priority and current status](screenshots/conversation-checkmark.png)

*The ticket keeps the conversation and assignment details together.*

</details>

<details>
<summary>Sign in to the application</summary>

![Persian sign-in screen with empty username and password fields](screenshots/login-checkmark.png)

*Employees enter the system through the Persian sign-in page.*

</details>

## Mobile interface

<p align="center">
  <img src="screenshots/mobile-ticket.png" width="32%" alt="Mobile ticket form with category, priority and description fields in Persian">
  <img src="screenshots/mobile-dashboard.png" width="40%" alt="Mobile dashboard with ticket totals and a trend chart in Persian">
</p>

*Left to right — submitting a request and reviewing support activity on a phone.*

## Project availability

The application is deployed for internal use. Its source code, production data and deployment configuration are private. This public repository contains documentation and sample screenshots only.
