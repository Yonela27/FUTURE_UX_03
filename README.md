# FUTURE_UX_03 - CRM / Client Management Dashboard UI

## Project Overview
GlowDesk CRM is a client management dashboard designed for a beauty salon business. It helps the salon owner track new enquiries, manage existing clients, follow up on leads, and organise daily tasks in one simple interface.

## Run locally
Open `index.html` in a browser, or run `python -m http.server 8000` from this folder and visit http://localhost:8000.


## Demo limitations
All data is fictional sample data stored in browser memory only. There is no database, real authentication, role-based access, automated email/SMS, or persistent storage. Production use requires secure backend services, consent and privacy controls, audit logging and data backups.


**Interactive Prototype:** https://canva.link/d8re9ai2mwd2s72

## Problem
Salon owners often manage bookings and enquiries through WhatsApp and notebooks. This makes it easy to lose leads, forget follow-ups, and miss repeat clients who have not visited in a while.

GlowDesk solves this by giving a clear overview of leads, clients, and tasks.

## Screens

### 1. Overview Dashboard
Shows lead activity from January to June and recent activity, so the owner can quickly see business growth and the latest enquiries.

![Overview](<img width="390" height="844" alt="Overview" src="https://github.com/user-attachments/assets/2b090bcd-673e-4e32-9d8c-dfb1991a1420" />)

### 2. Lead Pipeline
Leads are organised by stage, for example Proposal and Booked. Each lead shows the client name, service of interest, and estimated value in Rand.

![Leads Pipeline](<img width="390" height="844" alt="Lead pipeline" src="https://github.com/user-attachments/assets/83c45e4e-5e45-4d21-846e-67a0b20b004e" />)

### 3. Client List
All clients are listed with contact details and a status pill: New, Active, or At risk. At risk helps identify clients who need a follow-up before they are lost.

![Clients] <img width="390" height="844" alt="Clients" src="https://github.com/user-attachments/assets/55c41530-b329-4fe0-9baf-5af7498b1461" />
<img width="390" height="844" alt="Client profile" src="https://github.com/user-attachments/assets/2d4d77f8-9d35-43b8-ac7c-bed6a5634416" />

### 4. Task Tracker
Daily follow-ups are listed with checkboxes, priority levels (High, Medium, Low), and due times. Summary cards show open tasks, tasks due today, and overdue tasks.

![Tasks](<img width="390" height="844" alt="Tasks and follow-ups" src="https://github.com/user-attachments/assets/870886c4-4186-40fd-824c-a3d55e6c113c" />)

### 5. Add New Lead
A simple form to capture a new enquiry with name, service, estimated value, and pipeline stage.

![Add Lead](<img width="390" height="844" alt="Add new lead" src="https://github.com/user-attachments/assets/9b179bb2-81d9-42bb-b4e4-28190d71f769" />)

## UX Flow
Overview → Leads → Add New Lead → Clients → Tasks

The bottom navigation (Overview, Leads, Clients, Tasks) is always visible, so the user can move between sections in one tap without getting lost.

## Design Decisions
- **Consistent branding:** Burgundy and soft pink were used to match the salon brand from Task 2, while keeping the dashboard clean and professional.
- **Status colours:** Green, yellow, and soft pink pills make client status and task priority easy to scan quickly.
- **Data visualisation:** A bar chart was used for lead activity because it is easy to compare months at a glance. June is highlighted in dark burgundy.
- **Clear actions:** Large buttons like Add new lead, Add client, and Add task are placed at the bottom of each screen where thumbs naturally reach.
- **Realistic content:** South African client names, local services, and Rand values were used to make the design feel real and relevant.

## Usability Considerations
- Large tap targets for mobile use
- Short labels and helper text on forms to reduce errors
- Priority and status are shown with colour and text, not colour alone
- Important information like overdue tasks is summarised at the bottom of the Tasks screen

## Tools Used
- Canva (interactive prototype and PNG export)
- GitHub for documentation

## Conclusion
GlowDesk shows how a small salon can move from manual enquiry tracking to a simple CRM system that improves follow-ups, client retention, and daily organisation.
