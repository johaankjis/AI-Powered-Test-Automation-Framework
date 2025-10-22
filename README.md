# AI-Powered Test Automation Framework

An opinionated Next.js 15 dashboard that showcases AI-assisted quality engineering workflows. The project renders a single-page QA analytics experience with rich data visualizations, CI/CD health signals, and model evaluation insights to help engineering teams monitor automated testing at scale.

## Features
- **Unified QA analytics dashboard** with hero messaging and responsive layout defined in [`app/page.tsx`](app/page.tsx).
- **Test suite health indicators** surfaced through summary cards, coverage bar charts, and execution trend lines built with Recharts components such as [`TestCoverageChart`](components/test-coverage-chart.tsx) and [`TestTrendsChart`](components/test-trends-chart.tsx).
- **Model evaluation metrics** for LLM-driven quality gates powered by [`ModelEvaluationMetrics`](components/model-evaluation-metrics.tsx) and the shared `Progress` UI primitive.
- **Operational visibility** into recent runs and CI/CD pipeline status using [`RecentTestRuns`](components/recent-test-runs.tsx) and [`CIPipelineStatus`](components/ci-pipeline-status.tsx).
- **Accessible design system** composed of shadcn/ui-inspired primitives in [`components/ui`](components/ui) with Tailwind CSS utilities merged via the [`cn` helper](lib/utils.ts).
- **Light/dark theming** toggled client-side from [`components/header.tsx`](components/header.tsx).

## Tech Stack
- [Next.js 15 App Router](https://nextjs.org/) with React 19 and TypeScript for application structure and routing.
- Tailwind CSS v4 for styling, enhanced by `tailwind-merge` and utility helpers.
- Recharts for interactive data visualizations.
- Radix UI & shadcn/ui component patterns for accessible UI primitives.
- Lucide icons and Vercel Analytics for instrumentation.

## Getting Started
1. **Install dependencies**
   ```bash
   pnpm install
   ```
   > The repository ships with a `pnpm-lock.yaml`, so PNPM is the preferred package manager.
2. **Run the development server**
   ```bash
   pnpm dev
   ```
   Visit `http://localhost:3000` to explore the dashboard.
3. **Lint and type-check**
   ```bash
   pnpm lint
   ```
4. **Create a production build**
   ```bash
   pnpm build
   pnpm start
   ```

> ℹ️ Ensure you are running Node.js 18.17 or later to satisfy Next.js 15 requirements.

## Project Structure
```
app/                # Next.js app router entry points, metadata, and global styles
components/         # Dashboard widgets and shared UI primitives (see components/ui)
hooks/              # Reusable React hooks for media queries and toast helpers
lib/                # Utility helpers such as Tailwind class name merging
public/             # Static assets served by Next.js
styles/             # Tailwind configuration and global styling helpers
```

## Customizing the Dashboard
- Replace the placeholder datasets declared inside each dashboard component (for example in [`components/test-trends-chart.tsx`](components/test-trends-chart.tsx)) with live data fetched from your testing infrastructure or analytics APIs.
- Extend the UI system by composing primitives from [`components/ui`](components/ui) or creating additional domain widgets under `components/`.
- Update the metadata and branding in [`app/layout.tsx`](app/layout.tsx) and [`components/header.tsx`](components/header.tsx) to align with your organization.

## Deployment
This project is production-ready for platforms that support Next.js 15 (Vercel, Netlify, self-hosted). Configure your CI pipeline to run `pnpm install`, `pnpm lint`, `pnpm build`, and then deploy the generated `.next` output.
