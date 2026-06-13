# Global Review Rotator v3.1 — Operator Work Dashboards

Routes:

- `/` — choose operator page.
- `/worker/operator1` — Operator 1 simple work dashboard.
- `/worker/operator2` — Operator 2 simple work dashboard.
- `/worker/operator3` — Operator 3 simple work dashboard.
- `/worker/operator4` — Operator 4 simple work dashboard.
- `/analytics/operator1` through `/analytics/operator4` — operator-only analytics dashboards.
- `/admin` — admin dashboard.

## What changed in this version

- Every operator now has their own simple work dashboard.
- Operator work dashboards are open/no-password for fast use. Only analytics pages require the operator password.
- Every completed item is tracked to the correct operator.
- Work dashboards include a shortcut to the operator's analytics page.
- Analytics pages are password-protected and show only that operator's data.
- Admin sees all operators, all business tabs, submitted links, and full export data.
- Multi-sheet Excel import is supported.
- Fair distribution keeps link tabs balanced by selecting the least-used sheet, then a random link inside that sheet.

## Operator analytics passwords

Work dashboards do not require a password. Set these in Render environment variables to protect each operator analytics page:

```bash
OPERATOR1_PASSWORD=your-password-1
OPERATOR2_PASSWORD=your-password-2
OPERATOR3_PASSWORD=your-password-3
OPERATOR4_PASSWORD=your-password-4
```

If you do not set them, the default analytics passwords are:

```text
operator1
operator2
operator3
operator4
```

## Admin password

```bash
ADMIN_PASSWORD=your-admin-password
```

## Render setup

Build Command:
```bash
npm install
```

Start Command:
```bash
npm start
```

Recommended environment variables:

```bash
ADMIN_PASSWORD=your-admin-password
OPERATOR1_PASSWORD=your-password-1
OPERATOR2_PASSWORD=your-password-2
OPERATOR3_PASSWORD=your-password-3
OPERATOR4_PASSWORD=your-password-4
DATA_DIR=/opt/render/project/src/data
```

Persistent Disk:

```text
Mount Path: /opt/render/project/src/data
Size: 1 GB
```

## Excel format

Use one sheet named `Texts` for text suggestions.
Every other sheet is treated as a link/business tab.

Example:

```text
Texts
Business A
Business B
Business C
Business D
```

Column A is used in every sheet.
