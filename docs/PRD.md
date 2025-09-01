# Product Requirements Document (PRD) - CommunityWatch

## 1. Introduction

**Product Name:** CommunityMap
**Version:** 1.0
**Date:** August 29, 2025
**Author:** Rafael Olivares

### Product Goal
To provide a free, open-source, and universally accessible platform for users to immediately report, visualize, and track dangers, perils, hazards, and emergencies in real-time on an interactive map, fostering safer communities by removing all barriers to entry, with a strong focus on exceptional performance and user experience even on low-power devices and slow network connections.

### Target Audience
General public, local authorities, community organizers, emergency services, anyone concerned with local safety, with a particular emphasis on users with entry-level smartphones or limited internet access.

## 2. Executive Summary

CommunityWatch is an interactive, open-source web application designed to empower everyone, without requiring any form of registration or login, to contribute to community safety by reporting various hazards and emergencies on a map. Built with SvelteKit for unparalleled performance, styled with Tailwind CSS and DaisyUI for a user-friendly and lightweight interface, and powered by Supabase for real-time data and storage, it aims to be an exceptionally fast and accessible public utility. Its open-source nature encourages collaboration and transparency, making it suitable for a wide range of community needs.

## 3. Business Requirements

### Problem Statement
Existing reporting mechanisms are often inaccessible, require personal information, or are too complex, especially for vulnerable populations or those with limited tech access. There's a critical need for a centralized, real-time, and universally accessible platform where any community member can instantly identify and communicate potential dangers, ensuring immediate awareness and action.

### Solution Overview
A web-based interactive map application where any user can place markers for incidents, categorized by type, add details, and optionally attach media. The map will display these incidents in real-time. Crucially, no login or personal data is required to report or view incidents. This introduces challenges around abuse and moderation, which will be mitigated through community flagging and a dedicated moderation system.

### Key Success Metrics
- Number of unique visitors/users (approximated via IP or session ID)
- Number of reported incidents per day/week
- Time to report an incident (should be minimal, targeting < 5 seconds even on 2G)
- User reach and adoption in underserved communities
- Measured performance (Lighthouse scores, Core Web Vitals) indicating high scores on low-spec devices/networks

### Monetization Strategy
None for V1, as it's free and open-source. Maintaining this "no barrier to entry" principle will be key.

### Open Source Strategy
Licensed under MIT or Apache 2.0. Encourage community contributions via GitHub. Clear guidelines for contributing.

## 4. User Stories (Reinforced for SvelteKit/DaisyUI)

Here are some example user stories:

- **As anyone with a basic smartphone**, I want the map to load instantly and be fully interactive even on a slow 2G connection.
- **As anyone**, I want to easily report a new hazard on my street without signing up, using a simple, clear form provided by DaisyUI, so that others are aware of it.
- **As anyone**, I want to see if there have been any emergencies reported nearby immediately, without creating an account or waiting for content to load.
- **As a user with privacy concerns**, I want to know that my identity is not tied to my incident reports, and that no personal data is collected from me.
- **As a user**, I want the app to be visually clear and easy to navigate with large touch targets, thanks to DaisyUI's responsive design.
- **As a developer**, I want to contribute to a performant and lightweight codebase built with SvelteKit, which produces minimal JavaScript.

## 5. Functional Requirements (Refined)

### 5.1 Map & Incident Display

- **FR-001:** The application shall display an interactive map using MapLibre GL JS, optimized for performance.
- **FR-002:** The map shall show markers representing reported incidents, loaded efficiently.
- **FR-003:** Markers shall be styled distinctively based on the incident type (e.g., color, icon) using Tailwind classes.
- **FR-004:** Users shall be able to pan, zoom, and rotate the map smoothly.
- **FR-005:** Clicking on a marker shall display a clear, lightweight popup (DaisyUI modal/tooltip inspired) with incident details (title, type, description, timestamp, optional image).
- **FR-006:** The map shall dynamically update with new incidents in real-time via Supabase Realtime, with minimal data transfer.
- **FR-007:** The map shall initially load with minimal data (e.g., recent, high-priority, or viewport-only incidents) and progressively load more as the user interacts, to optimize for slow networks.
- **FR-008:** Support for MapLibre's clustering feature to efficiently display a high density of markers at lower zoom levels.

### 5.2 Incident Reporting

- **FR-009:** Users shall be able to click on the map to place a new incident marker.
- **FR-010:** A responsive, easy-to-use form (DaisyUI components) shall appear for users to input incident details.
- **FR-011:** Incident details shall include:
  - **Required:** Title (kept short), Incident Type (dropdown: e.g., "Road Hazard", "Crime", "Medical", "Environmental", "Other"), Location (auto-filled by map click, editable).
  - **Optional:** Description (text area, kept concise, max characters), Severity Level (dropdown: e.g., Low, Medium, High, Critical), Image/Photo Upload (with client-side resizing/compression guidance).
- **FR-012:** Users shall be able to categorize incidents from a predefined list of types.
- **FR-013:** No user authentication shall be required to submit an incident.
- **FR-014:** Implement a lightweight, non-invasive mechanism (e.g., temporary session ID or anonymized IP hash stored in Supabase) to identify the reporter for internal moderation purposes only, without storing personally identifiable information (PII).
- **FR-015:** Submitted incidents shall be stored in the Supabase database.
- **FR-016:** Users shall receive clear, immediate feedback (DaisyUI toast/alert) upon successful incident submission.
- **FR-017:** Implement robust client-side and server-side validation to ensure data quality and prevent malicious inputs.
- **FR-018:** Implement rate-limiting mechanisms (e.g., Supabase Edge Functions, backend logic on the SvelteKit server for SSR routes) to prevent abuse by a single source.
- **FR-019:** Provide clear guidelines and warnings about responsible reporting and potential consequences of abuse on the reporting form.

### 5.3 Filtering & Searching

- **FR-020:** Users shall be able to filter incidents by type (DaisyUI dropdown/checkboxes).
- **FR-021:** Users shall be able to filter incidents by severity level.
- **FR-022:** Users shall be able to filter incidents by time range (e.g., last 24 hours, last week, all time).
- **FR-023:** Users shall be able to search for incidents by keywords in their title or description.
- **FR-024:** Filtering and searching should be highly responsive, utilizing optimized Supabase queries and potentially client-side filtering for already loaded data.

### 5.4 Real-time Updates

- **FR-025:** The map shall display new incidents in real-time as they are reported using Supabase Realtime, consuming minimal bandwidth.
- **FR-026:** Updates to existing incidents (e.g., resolution status by a moderator) shall reflect in real-time for all active users.

### 5.5 Abuse Prevention & Moderation

- **FR-027:** Implement a prominent "Report Abuse" feature (DaisyUI button) on each incident detail popup, allowing any user to flag an incident as inappropriate, spam, or false.
- **FR-028:** Implement a basic moderation dashboard (a separate, possibly internal-only SvelteKit application secured with Supabase Auth) for designated volunteers/administrators to review flagged incidents.
- **FR-029:** Moderators shall be able to hide/unhide (is_active flag), delete, or mark incidents as "resolved" or "verified."
- **FR-030:** Consider automated checks for common spam patterns or offensive language using Supabase triggers/functions.

## 6. Non-Functional Requirements (Optimized for SvelteKit)

### Performance (Extreme Focus)
- **NFR-001:** Initial page load time: < 3 seconds on a simulated 2G network and low-end mobile device (achieved through SvelteKit's compilation, SSR, minimal JS, aggressive caching).
- **NFR-002:** Map tile loading: Optimized for speed, potentially using lower resolution tiles for initial load or on slow connections.
- **NFR-003:** Incident submission time: < 2 seconds on a 2G network.
- **NFR-004:** Real-time updates: Incidents appear on the map within 2 seconds of being reported, even on slow networks (Supabase Realtime should handle this efficiently).
- **NFR-005:** Minimal JavaScript bundle size (<50KB compressed for initial load where possible).
- **NFR-006:** Minimal data transfer for all operations (e.g., compressed images, optimized JSON payloads, efficient Supabase queries).
- **NFR-007:** Low CPU and memory footprint to ensure smooth operation on low-power devices and preserve battery life.
- **NFR-008:** High Lighthouse scores (targeting 90+ across all categories for performance and accessibility).

### Scalability
- **NFR-009:** The application shall handle thousands of concurrent anonymous users and tens of thousands of incidents without significant performance degradation, leveraging Supabase's managed scaling.

### Security
- **NFR-010:** All data transmission between client and server shall be encrypted (HTTPS).
- **NFR-011:** Supabase Row Level Security (RLS) shall be strictly implemented to ensure anonymous users can only SELECT active incidents and INSERT new incidents/flags (with strict validation), preventing any unauthorized data manipulation.
- **NFR-012:** All user input fields shall be thoroughly sanitized to prevent injection attacks (e.g., XSS, SQL injection).
- **NFR-013:** Implement robust anti-spam and anti-DDoS measures (e.g., Cloudflare, Supabase Edge Functions).

### Usability
- **NFR-014:** Intuitive, clean user interface with clear calls to action, utilizing DaisyUI components for consistency and ease of use.
- **NFR-015:** Fully responsive design, optimized for desktop and all mobile screen sizes, ensuring large, easily tappable elements.
- **NFR-016:** Clear, immediate feedback mechanisms (e.g., loading spinners, success toasts) for all user actions, especially during slow network conditions.

### Maintainability
- **NFR-017:** Well-documented SvelteKit codebase following best practices, utilizing TypeScript for type safety.
- **NFR-018:** Clear separation of concerns in the application architecture, making it easy for new contributors.

### Accessibility
- **NFR-019:** Adhere to WCAG 2.1 AA standards as much as possible, including proper semantic HTML, keyboard navigation, and high color contrast (DaisyUI themes generally assist here).
- **NFR-020:** Text should be legible and easily understandable across various devices.

### Open Source
- **NFR-021:** All code publicly available on GitHub.
- **NFR-022:** Comprehensive README.md with setup, development, contribution guidelines, and clear moderation instructions.

### Data Minimization
- **NFR-023:** Collect only essential, non-PII data for reporting incidents and moderation. Avoid collecting any personal information wherever possible.

## 7. Technology Stack (Finalized)

- **Frontend Framework:** SvelteKit (with Vite for bundling)
- **Styling:** Tailwind CSS, DaisyUI
- **Map Library:** MapLibre GL JS
- **Backend/Database:** Supabase (PostgreSQL, Realtime, Storage)
- **Deployment:** Vercel, Netlify, or similar (leveraging SvelteKit adapters for SSR/SSG)

## 8. Future Considerations (V2+)

- **Local Caching:** Store map tiles and recent incidents client-side for faster loading on subsequent visits or for rudimentary offline use.
- **Offline Reporting:** Allow users to draft reports offline and submit when a connection is available.
- **"I'm Affected" Button:** Allow users to indicate they are impacted by a specific incident.
- **Language Support:** Multi-language interface for broader global accessibility.
- **Automated Moderation Enhancements:** More sophisticated AI/ML for identifying spam or false reports using Supabase Edge Functions.
- **Geo-fencing for Local Admins:** Allow specific areas to have their own designated moderators.