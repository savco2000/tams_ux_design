# Tabiri TAMS UX Design Project

This repository contains the UX design prototype for **Tabiri Analytics Management System (TAMS)**, Tabiri's case management platform for cybersecurity assessments and remediation.

The prototype explores workflows for security analysts and executive stakeholders, including:

- Risk and compliance reporting
- Technical security findings
- Infrastructure health
- Operational assessments
- Password and account recovery
- State and agency-level security posture

## Prototype scope

TAMS is presented here as a collection of responsive HTML interface states rather than a complete application. The screens demonstrate layout, navigation, and intended interactions.

Data, authentication, and server actions are placeholders. API endpoints referenced by HTMX may need to be implemented by the production application.

## Screen map

| Area | Screens |
| --- | --- |
| Authentication | Sign in, forgot password, email confirmation, and new-password states |
| Executive reporting | Executive risk summary and remediation reporting |
| Maryland assessment | Agency selector, NIST maturity scorecard, and assessment progress |
| Technical assessment | Security findings, finding details, ticket workflow, and infrastructure health |
| Operational assessment | Security governance, risk management, data protection, access management, security architecture, and incident response |

Entry pages:

- [Sign in](src/login-page.html)
- [Executive dashboard](src/dashboards/executive.html)
- [Maryland dashboard](src/dashboards/maryland.html)
- [Security findings](src/technical-assessment/security-findings.html)
- [Security governance](src/operational-assessment/security-governance.html)

## Technology

- HTML5
- Plain CSS
- HTMX 1.9.10
- Geist and JetBrains Mono fonts
- Inline SVG icons

The screens load [src/tams.css](src/tams.css) directly. No CSS compilation or npm packages are required. The fonts and HTMX are loaded from external services; system fonts provide a fallback when the font service is unavailable.

HTMX adds behavior to static HTML by requesting server-rendered fragments. Examples include:

- Loading report metrics
- Filtering security findings
- Loading nested assessment questions
- Updating ticket statuses
- Adding ticket comments
- Loading agency-specific assessment content

Several interactions rely on placeholder endpoints such as `/api/findings`, `/api/submit`, `/api/tickets/1/status`, and `/api/maryland/dashboard`.

## Getting started

### Requirements

- A browser
- Python 3, or another static file server

### Preview the prototype

From the repository root, serve the `src` directory:

```bash
python3 -m http.server 8000 --directory src
```

Open `http://localhost:8000/login-page.html`, or choose a direct HTML entry page from the `src` directory. Relative assets and links assume the project is hosted with `src` as the web root.

## Project structure

```text
src/
  assets/                     Shared logos and image assets
  dashboards/
    executive.html            Executive risk dashboard
    maryland.html             State of Maryland assessment dashboard
  technical-assessment/
    security-findings.html    Finding filters and remediation workflow
    infrastructure-health.html Sensor and agent status
  operational-assessment/
    security-governance.html  Governance and compliance questions
    security-governance-filled.html
    security-governance-strategic-planning.html
    security-risk-management.html
    data-protection.html
    access-management.html
    security-architecture.html
    incident-response.html
  login-page.html
  forgot-password.html
  check-your-email.html
  choose-new-password.html
  tams.css                    Shared plain CSS
```

## UX patterns

- Desktop and mobile responsive navigation
- Sticky headers and side panels
- Horizontal category and tab navigation on smaller screens
- Native HTML `details` and radio controls for menus and state changes
- Severity and completion indicators
- Inline compliance-framework mappings
- Filterable lists and expandable finding details
- Status, assignee, and ticket-remediation workflows

## Prototype limitations

- Authentication and password reset actions are not connected to a backend.
- HTMX request handlers are not included.
- Assessment and dashboard values are hardcoded sample data.
- Form validation is limited to browser HTML constraints.
- Some links and API routes are design placeholders.
- The password reset token in the prototype is illustrative.

## Design and implementation guidance

When extending this prototype into TAMS:

1. Replace hardcoded findings and metrics with domain models and API responses.
2. Add authentication, role-based access control, and session handling.
3. Preserve the existing information architecture and reusable navigation patterns.
4. Implement consistent loading, empty, error, and permission states.
5. Add server-side validation and accessible form feedback.
6. Verify keyboard navigation and screen-reader labels for native and custom controls.
7. Add automated tests for assessment, filtering, ticket, and reporting workflows.
