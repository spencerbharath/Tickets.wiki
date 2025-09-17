# Working Hours, Days & Holidays
This module allows administrators to configure the organization’s operational calendar by defining working days, daily working hours, and holidays.
The configuration ensures that ticket SLAs are calculated only within business working hours and excludes weekends, non-working days, and holidays.

## Days of the Week
* The system should display Sunday → Saturday.
* Each day should have a toggle (checkbox/switch) to mark it as a working day or non-working day.

## Working Hours
* For each working day, the admin should be able to set:
> * Start Time (dropdown, e.g., 9:00 AM).
> * End Time (dropdown, e.g., 5:00 PM).
* Dropdowns should support 30-minute intervals (configurable).

## Holidays
* System should allow holiday configuration in a calendar format.
* Features:
> * Add Holiday (date picker + title).
> * Remove Holiday.
> * View Holiday list (grid or calendar).
* Holidays override working days/hours for SLA calculations.

# Categories & Subcategories

Categories and Subcategories define how tickets are classified and routed to the correct team or agent.
They form the foundation of ticket routing, prioritization, and SLA management.

```mermaid
flowchart TD;
    A[Category] --> B[Subcategory]
    B --> C[Priority]
    C --> D[SLA]
```
## Categories
**Hierarchy Position:** Top-level domain of support.
* Represent broad domains of support (e.g., IT, HR, Finance).
* Categories should have Active and In Active Status .
* Categories can be made Active Only if it has at least one Sub Category , Priority levels and SLA . Until then Category will be in Drat Status

## Subcategories
**Hierarchy Position:** Belongs to a Category.
* Represent specific issue types under a category (e.g., IT → Laptop, IT → Salesforce).
* Each subcategory has priority levels (P1, P2, P3).
* Each priority level links to an SLA configuration.

## Priority
**Hierarchy Position:** Belongs to a Subcategory.
* Priority is used to determine severity and resolution urgency.
> * Example: IT → Laptop → P1,P2,P3.

## SLA
**Hierarchy Position:** Belongs to a Priority Level under a Subcategory.
* The agreed response and resolution timeframe for each Priority level
* Response Time (e.g., respond within 2 hours).
* Resolution Time (e.g., resolve within 8 hours).

# Module: Ticket Statuses

## Purpose  
Ticket statuses represent the **state of progress** for each ticket. They define ownership, next actions, and escalation visibility.  

⚠️ **Important Rule**: SLA countdown continues in *all statuses* — it never pauses.  

---

# Available Statuses  

## 1. Open  
- **Definition**: Initial state before the first agent response.  
- **Rules**:  
  - Set automatically when a ticket is created.  
  - SLA response and resolution timers are running.  


## 2. Closed  
- **Definition**: Ticket has been completed and marked as closed by agent or system.  
- **Rules**:  
  - Can be reopened (→ Reopened).  
  - If ticket stays **Closed for 48 hours**, system auto-transitions it to **Resolved**.  


## 3. Resolved  
- **Definition**: Ticket is finalized and archived — no further changes allowed.  
- **Rules**:  
  - Automatically reached after **48 hours in Closed status**.  
  - **Cannot** be reopened.  


## 4. Waiting on User Response  
- **Definition**: Ticket is waiting for user input.  
- **Rules**:  
  - Triggered when **Agent adds a comment** requiring user reply.  
  - SLA countdown continues.  


## 5. Waiting for Agent Response  
- **Definition**: Ticket is waiting for agent action after user responds.  
- **Rules**:  
  - Triggered when **User adds a comment**.  
  - SLA countdown continues.  


## 6. Reopened  
- **Definition**: A previously Closed ticket is reactivated by the user.  
- **Rules**:  
  - Allowed only for **Closed** tickets (not Resolved).  
  - SLA countdown continues (based on the original SLA).  

## State Diagram (Mermaid)

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Closed: Agent Closes Ticket
    Closed --> Resolved: Auto after 48 hrs
    Closed --> Reopened: User Reopens
    Reopened --> Closed: Agent Closes Again

    Open --> WaitingOnUser: Agent Comment
    WaitingOnUser --> WaitingOnAgent: User Comment
    WaitingOnAgent --> WaitingOnUser: Agent Comment

    note right of Closed
        Can be reopened within 48 hrs
        Becomes Resolved after 48 hrs
    end note

    note right of Resolved
        Final state, cannot be reopened
    end note

# Labels

Labels provide a lightweight classification system for tickets and knowledge base articles. They allow agents and admins to group, filter, and search tickets & KB more effectively.

* Admin (or authorized users) can create a Label.
* Each label must have:
> * Name
> * Color

# Knowledge Base (KB)

The Knowledge Base (KB) provides self-service support for users and agents. Articles help reduce ticket volume by providing pre-written solutions and assist AI in suggesting relevant content during ticket creation.

The system must support Markdown (MD) format for easy authoring and formatting of articles.

## 1. Article Format

Content stored and rendered in Markdown (.md).

Supports headings, code blocks, links, images, and lists.

## 2. Article Status

Draft → Work in progress, not visible to agents or users.

Active → Published and visible based on access scope.

Inactive → Retired article, hidden from use but retained for reference/audit.

## 3. Access Scope (Visibility)

When an article is set to Active, it must specify the visibility:

Internal → Visible only to agents.

External → Visible only to end-users.

Internal & External → Visible to both agents and end-users.

## 4. Mapping to Subcategories

Each article can be linked to one or more Subcategories.

Ensures that during ticket creation, AI can suggest relevant KB articles based on ticket subcategory.

## 5. Label Support

Each KB article can have multiple Labels (e.g., Urgent, Policy, How-To).

Labels improve search and filtering.

