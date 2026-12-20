# Northloop Analytics — SaaS Dashboard

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Responsive-Mobile%20%7C%20Tablet%20%7C%20Desktop-3B5BDB?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-161A22?style=flat-square)

A professional SaaS analytics dashboard for online businesses, built the way real product teams build internal tools: quiet chrome, neutral surfaces, one accent colour, and data that answers "is the business OK today?" in the first screen.

Northloop tracks revenue, active users, conversion and churn for a store workspace, then lets the operator drill into funnel and cohort analytics, manage customers and orders, generate reports, and administer workspace settings, team access, API keys and billing — all in one interface.

> Portfolio demo project. The store, customer, order and revenue data shown in the interface is sample content created for demonstration. State is kept in memory for the session only, so changes such as added customers or refunded orders reset on page reload. There is no backend or database behind this demo.

## Live demo

GitHub Pages link to be added after publish.

To publish: repository **Settings → Pages → Build and deployment → Deploy from a branch**, select the `main` branch and the root folder, then add the generated Pages URL here and in the repository About section.

## Screenshots

### Overview — KPIs, revenue chart and recent orders

![Northloop Overview with KPI panels, revenue chart, traffic sources and recent orders](screenshots/01-overview.png)

### Analytics — purchase funnel and cohort retention

![Northloop Analytics with purchase funnel, goals and cohort retention heatmap](screenshots/02-analytics.png)

### Customers — searchable, sortable customer table

![Northloop Customers table with plan and status filters, MRR and pagination](screenshots/03-customers.png)

### Orders — status tabs and order management

![Northloop Orders table with status filter tabs, totals and view actions](screenshots/04-orders.png)

### Settings — workspace, team and notifications

![Northloop Settings with workspace profile, notification toggles and team members](screenshots/05-settings.png)

### Mobile overview

<img src="screenshots/06-mobile-overview.png" alt="Northloop Overview on a 390px mobile viewport" width="320">

## Features

### Overview
- Four KPI panels — revenue, active users, conversion rate, churn rate — each with change versus the previous period and a sparkline, never a bare number
- Revenue area chart with current vs previous period, 7D / 30D / 90D / 12M range switching and hover tooltip
- Traffic sources by channel, recent orders and top pages
- Date-range selector, CSV export and new-report action in the page header

### Analytics
- Purchase funnel with step conversion and drop-off percentages
- Cohort retention heatmap by signup month and week
- Channel performance with sessions, conversion and revenue per channel
- Goal progress for revenue, new customers, conversion and subscribers

### Customers
- Data table with search, plan and status filters, column sorting and pagination
- Row selection with bulk actions and CSV export
- Customer detail drawer with account activity
- Add-customer form with inline validation

### Orders
- Status filter tabs with live counts — All, Paid, Pending, Refunded, Cancelled
- Search by order or customer, sortable columns, right-aligned totals
- Order detail drawer with line items and totals
- Refund and cancel actions that update status, counts and totals immediately

### Reports
- Report library with generation progress and ready states
- Schedule-a-report form
- CSV download for generated reports, with retry on a failed report

### Settings
- Workspace profile form with validation
- Team members with role changes and validated invite form
- API keys with reveal, copy and regenerate
- Notification preference toggles
- Billing plan comparison with plan switching

### App shell
- Collapsible sidebar (232px to icon rail) with usage meter, grouped navigation and pending-orders badge
- Command palette on `Ctrl/Cmd + K` for jumping to pages, customers and orders
- Notifications popover, dark theme toggle, breadcrumb top bar
- Toast feedback for actions, designed empty states, visible keyboard focus
- Fully responsive: sidebar becomes a drawer on small screens, KPI grid stacks, tables scroll inside their panels with no page-level horizontal overflow at 390px

## Design system

The interface follows the conventions of mature SaaS products rather than marketing pages:

- **Quiet chrome** — neutral slate surfaces and 1px borders structure the layout; shadows are reserved for overlays such as menus, drawers and toasts
- **One accent** — a single indigo (`#3B5BDB`) marks primary actions, active navigation and focus; green, amber and red are used only for status meaning
- **Typography** — Inter at a 14px base, hierarchy from weight and colour, page titles capped at 20px/600, IBM Plex Mono for IDs and keys
- **Numbers** — tabular figures everywhere, numeric columns right-aligned, every metric shown with period comparison context
- **Spacing** — 4/8px grid, 40px table rows, 32–36px controls, 6px radius on buttons and inputs, 8px on panels
- **Custom logo** — an interlocking N-loop SVG mark drawn for the product, used in the sidebar and as the favicon

## Tech stack

| Layer | Choice |
| --- | --- |
| Markup | Semantic HTML5 |
| Styling | Hand-written CSS with custom properties for light/dark themes |
| Logic | Vanilla JavaScript, no framework |
| Charts | Hand-drawn SVG — area chart, sparklines, funnel bars, cohort heatmap |
| Fonts | Inter and IBM Plex Mono via Google Fonts, with system-font fallback |
| Data | In-memory sample dataset (session only, resets on reload) |

## Pages

| Page | Purpose |
| --- | --- |
| Overview | Business health at a glance: KPIs, revenue trend, traffic, recent orders |
| Analytics | Funnel drop-off, cohort retention, channel performance, goals |
| Customers | Customer accounts, plans, MRR and account management |
| Orders | Order review, refunds, cancellations and totals |
| Reports | Generate, schedule and download reports |
| Settings | Workspace profile, team, API keys, notifications and billing |

## Run locally

No build step or dependencies. Clone the repository and open `index.html` in a browser:

```bash
git clone <repository-url>
cd northloop-analytics
open index.html
```

Or serve it with any static server:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Project structure

```text
northloop-analytics/
├── index.html          # Complete app: markup, styles and logic in one file
├── README.md
├── LICENSE
├── .gitignore
└── screenshots/
    ├── 01-overview.png
    ├── 02-analytics.png
    ├── 03-customers.png
    ├── 04-orders.png
    ├── 05-settings.png
    └── 06-mobile-overview.png
```

The app is intentionally a single self-contained `index.html` (about 100 KB) so it can be reviewed, hosted and shared as one file. All state lives in memory for the session; connecting it to a real API would replace the sample dataset without changing the interface.

## Author

**Kinza L.** — WordPress Developer specialising in Elementor, WooCommerce and SEO. Top Rated on Upwork with 100% Job Success.

Services: custom WordPress websites, WooCommerce stores, landing pages that convert, website redesign and migration, speed optimisation, and WordPress fixes.

## License

Released under the [MIT License](LICENSE).
