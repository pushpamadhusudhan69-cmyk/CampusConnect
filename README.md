# CampusConnect

**Discover. Participate. Connect.** CampusConnect is a multi-page college event management system prototype built for an EIT AAT assessment. It demonstrates student event discovery and registration, digital passes, and basic organizer workflows in the browser.

> This is a classroom prototype. It has no server, real admin authentication, email delivery, or production security. Use sample student details only.

## Problem statement

College event information can be scattered across notices, messages and social channels. Students may miss events or struggle to find registration details, while organizers need a straightforward way to track participant lists and seat counts.

## Objectives

- Present upcoming events in one searchable, filterable place.
- Let a student register and receive a digital pass.
- Prevent duplicate student/event registrations and registrations beyond capacity.
- Give organizers a simple local demonstration interface for events and participants.
- Keep the code readable enough to explain in a student assessment.

## Features

- Eight separate pages with shared navigation and responsive styling.
- Nine starter events, event details selected by URL parameter, search, category filter and date sorting.
- Registration form with required fields, email and phone validation, duplicate prevention and capacity checks.
- Automatically updated available seats, printable passes, cancellations and registration IDs.
- Organizer dashboard with summary counts, category bars, event create/edit/delete, participant search and CSV export.
- Gallery filters and full-size preview; local demo confirmation on the contact form.
- Event and registration data persist in browser LocalStorage.

## Technology

- HTML5 semantic elements and forms
- CSS3, Grid, Flexbox, responsive media queries and small hover transitions
- Vanilla JavaScript, DOM events and `localStorage`
- No package manager, framework, build step or backend

## Run locally

1. Open `index.html` in a modern browser. For the most consistent behavior, use a small local static file server or your editor’s live preview.
2. Navigate with the top menu. Try a registration with sample details, then inspect **My passes** and the **Organizer demo**.
3. To reset the demo, open the browser developer console and run:

   ```js
   localStorage.removeItem('campusconnect_events');
   localStorage.removeItem('campusconnect_registrations');
   location.reload();
   ```

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Hero, featured events, categories, statistics and workflow overview |
| `events.html` | Searchable and filterable event catalog |
| `event-details.html` | Selected event detail page, populated from `?id=` |
| `register.html` | Student registration form and confirmation |
| `my-registrations.html` | Printable event passes and cancellation actions |
| `dashboard.html` | Demonstration event and participant management |
| `gallery.html` | Responsive filtered photo gallery with preview modal |
| `about.html` | Project overview, objectives, editable team placeholders and demo contact form |

## Code guide

### CSS concepts

`css/style.css` defines shared color variables in `:root`, typography, reusable buttons and cards, then page layout classes. CSS Grid handles event, stats and team layouts; Flexbox handles navigation, toolbars and card actions. Two media query breakpoints adapt the layouts for tablets and phones. The gallery uses CSS columns to create a masonry-like flow.

### JavaScript files

`js/data.js` provides the starter event array and gallery entries. Each event is a plain object with an ID, display information, capacity and eligibility details.

`js/script.js` is shared by the pages. Its main functions are:

- `getEvents()` and `saveEvents(items)` read and write the event array. The starter data is copied into LocalStorage on first use.
- `getRegs()` and `saveRegs(items)` read and write registrations.
- `registeredCount(id)` and `seatsLeft(event)` calculate live seat availability from registrations.
- `prettyDate(date)` and `esc(text)` format dates and safely escape values inserted into HTML.
- `card(event)` renders a reusable event card.
- `initHome()` fills featured events and live counts.
- `initEvents()` applies search, category filtering and date sorting.
- `initDetails()` reads the event ID from the URL and fills the detail page.
- `initRegister()` checks browser form validation, duplicate student/event pairs and seat capacity, then saves the registration.
- `initMyRegs()` renders digital passes, prints them and cancels registrations.
- `initDashboard()` updates counts, edits event data, protects events with active registrations from deletion, searches participants and creates a CSV download.
- `initGallery()` filters the gallery and opens the selected image preview.
- `initAbout()` shows a local confirmation after contact form validation.
- `pageShell()` marks the current navigation link and opens the mobile menu.

### LocalStorage workflow

The keys `campusconnect_events` and `campusconnect_registrations` hold JSON arrays in this browser profile. A registration stores a unique pass ID, event ID and the sample student fields. Seat availability is calculated as event capacity minus matching registrations, so cancelling a registration increases the visible availability automatically. Dashboard edits use the same event key, which makes them visible on other pages after navigation or refresh.

## System workflow

1. The first page load seeds the event list if no saved event list exists.
2. A student finds an event, opens its details and submits the registration form.
3. The app validates required fields and formats, checks for a duplicate student/event pair and checks remaining capacity.
4. A unique ID and registration record are saved in LocalStorage; available seats are recalculated from that record.
5. The student can print the pass or cancel the registration. The organizer demo sees the same saved records.
6. Organizers can edit or create events, search records and download participant details as CSV.

## Advantages and limitations

**Advantages:** no setup or accounts are required; it works as a self-contained front-end demonstration; the common workflows are visible; and the JavaScript uses familiar arrays, objects, functions and DOM updates.

**Limitations:** data exists only in the current browser and can be cleared; there is no server-side validation, user identity, authorization or multi-device synchronization; the organizer dashboard is not secure; and generated event details are demonstration content.

The photography currently loads from Unsplash image URLs in the HTML and event data. Those photographs need an internet connection. The `images/` folder is reserved for local assets, but no image files were supplied in the workspace, so the project does not yet meet the brief’s offline-photo requirement. To make the photo experience fully offline, save appropriately licensed images into `images/` and replace the corresponding URLs in `index.html` and `js/data.js` with relative paths.

## Future enhancements

- Add a backend and real authentication with role-based access.
- Add server-side registration and capacity checks, email confirmations and a database.
- Add calendar downloads, QR-based check-in and event reminders.
- Add pagination, stronger organizer reporting and accessibility review with assistive technology.
- Replace hosted image URLs with locally stored, appropriately licensed event photographs.

## Five-minute demonstration plan

1. **0:00–0:40** — Introduce the problem and the CampusConnect home page.
2. **0:40–1:30** — Search and filter events; open an event detail page.
3. **1:30–2:30** — Register with sample details and show the success confirmation.
4. **2:30–3:15** — Open My registrations, show the generated pass and print preview; cancel it and point out seat availability.
5. **3:15–4:25** — Show organizer counts, create/edit an event, search participants and export CSV.
6. **4:25–5:00** — Explain LocalStorage, limitations and one future enhancement.

## Suggested responsibility split (four people)

| Team member | Presentation and code responsibility |
| --- | --- |
| Member 1 | Problem statement, homepage and visual design |
| Member 2 | Event catalog and event detail flow |
| Member 3 | Registration, digital pass and LocalStorage workflow |
| Member 4 | Organizer dashboard, CSV export, testing and limitations |

Replace the names and roles in `about.html` before the assessment.

## Viva questions and simple answers

1. **What is CampusConnect?** A front-end prototype for discovering and managing college events.
2. **Which technologies are used?** HTML, CSS, vanilla JavaScript and browser LocalStorage.
3. **Why use LocalStorage?** It lets this demo retain small data in the same browser without a backend.
4. **What are the LocalStorage keys?** `campusconnect_events` and `campusconnect_registrations`.
5. **How does the site seed sample events?** `getEvents()` saves `starterEvents` when the event key is missing.
6. **How are seats calculated?** Capacity minus registrations that reference that event ID.
7. **How is a duplicate stopped?** The app checks whether the student ID and event ID pair already exists.
8. **How does the detail page know its event?** It reads the `id` query parameter from the page URL.
9. **What is form validation?** Required attributes and input types check fields before the submit handler saves them.
10. **How does the pass ID work?** JavaScript combines a time-based value with a short random string.
11. **How does cancellation affect seats?** It removes the saved registration; seat counts are then calculated again.
12. **How does search work?** The input text is matched against event names, descriptions and categories.
13. **How does category filtering work?** The selected category is used to filter the event array before rendering.
14. **How does date sorting work?** Event date strings are compared in chronological order.
15. **What does `defer` do on the script tags?** It lets the HTML parse before the scripts run.
16. **Why use CSS Grid?** It creates flexible two-dimensional layouts for cards, stats and dashboard sections.
17. **Why use media queries?** They change layout rules for smaller screens.
18. **How does CSV export work?** JavaScript builds comma-separated text and downloads it as a Blob.
19. **Can the dashboard securely protect organizer actions?** No; it is explicitly a local demonstration with no authentication.
20. **Where is the data stored?** In the browser profile’s LocalStorage, not in a shared database.
21. **What happens if browser storage is cleared?** The saved registrations and event edits are removed and starter events return.
22. **Why can’t an event with registrations be deleted?** The demo protects participant records from becoming orphaned.
23. **Does the contact form send email?** No; it validates inputs and displays a local confirmation only.
24. **What is one key limitation?** Data does not synchronize across browsers or devices.
25. **What would you add next?** A secure backend, database and server-side validation for real use.
