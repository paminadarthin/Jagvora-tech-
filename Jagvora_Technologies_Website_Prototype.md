# Jagvora Technologies Website Prototype

A responsive React/Vite prototype for Jagvora Technologies, positioned as an AI-powered cloud security and infrastructure solutions company.

## Run locally

```bash
pnpm install
pnpm dev
```

The managed Preview runtime serves the app on port `3000`.

## Included experience

The homepage includes the requested Home, About, Solutions, Services, SaaS Platform, Resources and Contact structure. The SaaS section contains a clearly labelled prototype dashboard with Overview, Risk Analysis and Recommendations navigation. It uses illustrative data only and does not imply that a cloud account is connected.

The contact form includes required-field and email validation in the browser. It currently displays a secure API submission handoff message rather than inventing contact details or silently sending data. The form is ready to connect to a REST endpoint when the backend is provisioned.

## Architecture notes

- `src/App.tsx` contains modular data-driven solution, service, technology, dashboard and contact components.
- `src/index.css` and `src/prototype.css` contain the Midnight Black, Electric Cobalt Blue and Acid Lime design system.
- `public/manus-routes.json` defines the homepage route for managed Preview and future publishing.
- The current project is frontend-first and backend-ready. Any future cloud scanning integration must require explicit account-owner authorization and temporary IAM/STS credentials rather than long-lived keys.
