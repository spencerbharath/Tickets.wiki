# Ticket Flow

## 1. User Journey

### 1.1 Login & Landing

* Users must **log in** to access the support portal.
* After login, user lands on the **My Tickets** page.

  * If no tickets exist → Show message: *“No Tickets Found”*.
  * If previous tickets exist → Show in **table format** with columns like *Ticket ID, Title, Status, Priority, Last Updated*.
  * User can **click a ticket link** to view ticket details.

---

### 1.2 Create a Ticket

* User clicks **Create New Ticket** button on *My Tickets* page.

* System prompts for:

  * **Title**
  * **Description**
  * **Category** (dropdown)
  * **Subcategory** (dropdown, filtered by Category)
  * **File attachment** (optional)

* Buttons available:

  * **Next** → Proceed to AI Suggestions.
  * **Cancel** → Return to *My Tickets* page.

---

### 1.3 AI Suggestion Screen (Before Ticket Creation)

* System uses **AI + RAG** to analyze Title & Description.

* Shows:

  * **Relevant Knowledge Base Articles**
  * **AI-Generated Summary** of possible issue/solution.

* Buttons available:

  * **Back** → Return to Ticket Creation form.
  * **Cancel** → Return to *My Tickets* page.
  * **Create Ticket** → Confirm and create ticket.

---

### 1.4 Ticket Creation & Assignment

* Once ticket is created:

  * AI analyzes and **assigns Priority (P1–P3)**.
  * Ticket is assigned to an **Agent** with mapped skills for the selected Category & Subcategory.
  * Ticket Status = **Open**.

---

## 2. Agent Journey

### 2.1 Login & Menus

* Agents log in to their own portal.
* Menus:

  * **My Assigned Tickets** → Shows tickets assigned to the agent.

    * Default filter: *Open, Waiting on User Response, Waiting for Agent Response, Reopened*.
  * **All Tickets** → Shows all tickets in the system (table format).
  * **Knowledge Base** → Search and browse KB articles.

---

### 2.2 Working with Tickets

* Tickets shown in **table format** with filters.
* Agent can click a ticket to see details.

**Ticket Detail Page Tabs** (AI-powered):

* **Conversation** (comments with user).
* **Relevant Tickets** (AI-recommended similar past tickets).
* **Relevant Articles** (KB suggestions).
* **Possible Solutions** (AI-generated hints).

---

### 2.3 Agent Actions

* **Add Comment**:

  * When an Agent comments, ticket status changes:

    * **Open → Waiting on User Response**.
    * Email notification sent to user.

* **Receive User Comment**:

  * When User replies, status changes:

    * **Waiting on User Response → Waiting for Agent Response**.

* **Close Ticket**:

  * Once resolved, Agent can manually mark ticket as **Closed**.
  * Mandatory: **Closing Comments** are required.
  * After 48 hrs in Closed state → Ticket auto-transitions to **Resolved**.

---

## 3. Lifecycle Summary

* **User**: Login → My Tickets → Create Ticket → AI Suggestions → Create Ticket → Ticket Assigned.
* **Agent**: Login → My Assigned Tickets / All Tickets → Work Ticket → Comment / Close.
* **Statuses**: Open → Waiting (User/Agent) → Closed → Resolved (auto) → Reopened (if Closed).

---

# Ticket Flow - User & Agent

```mermaid
sequenceDiagram
    autonumber

    participant U as User
    participant P as Portal (UI)
    participant AI as 🧠 AI Engine
    participant S as System (Backend)
    participant A as Agent

    %% User Login & Ticket View
    U->>P: Login
    P->>S: Fetch user's tickets
    S-->>P: Return ticket list
    alt No Tickets
        P-->>U: Show "No Tickets Found"
    else Tickets Exist
        P-->>U: Show tickets in table
    end

    %% Create Ticket
    U->>P: Click "Create New Ticket"
    P-->>U: Show form (Title, Description, Category, Subcategory, File)

    U->>P: Fill details & click Next
    P->>AI: Send Title + Description
    AI-->>P: Return Relevant Articles & AI Summary 🧠
    P-->>U: Show suggestions (with Cancel, Back, Create Ticket)

    %% Ticket Creation
    U->>P: Click "Create Ticket"
    P->>S: Save ticket
    S->>AI: Analyze ticket for Priority & Category/Subcategory validation 🧠
    AI-->>S: Priority level + Confirmed classification
    S->>S: Assign Agent based on skills
    S-->>P: Ticket Created (Status = Open)

    %% Agent Workflow
    A->>P: Login (Agent Portal)
    P->>S: Fetch Assigned Tickets
    S-->>P: Return tickets (Filtered: Open, Waiting, Reopened)

    A->>P: Open Ticket Details
    P->>AI: Fetch Relevant Tickets, Articles, Solutions 🧠
    AI-->>P: Provide AI recommendations
    P-->>A: Show details + AI tabs

    %% Agent Comments
    A->>S: Add Comment
    S-->>U: Send Email Notification
    S-->>S: Change Status to "Waiting on User Response"

    %% User Response
    U->>S: Add Comment
    S-->>S: Change Status to "Waiting for Agent Response"

    %% Closing Ticket
    A->>S: Mark Ticket as Closed (requires Closing Comments)
    S-->>S: Auto-transition to Resolved after 48 hrs
```

