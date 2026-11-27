# Janaseva AI

AI-powered civic grievance routing and resolution platform for Bengaluru.

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/) [![React](https://img.shields.io/badge/React-19-61dafb?logo=react)](https://react.dev/) [![TypeScript](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript)](https://www.typescriptlang.org/) [![Supabase](https://img.shields.io/badge/Supabase-Database%20%26%20Storage-3ecf8e?logo=supabase)](https://supabase.com/)

## Overview

Janaseva AI helps citizens report civic problems and helps municipal teams route, track, and resolve those reports. A submission can include a category, location, description, and photo evidence. The application uses ward and locality information to direct the report to the appropriate department queue.

The resolution workflow supports status tracking and before/after evidence so that citizens can see how a report was handled.

## Highlights

- Citizen grievance reporting with location and photo evidence
- Automated routing based on Bengaluru ward and locality information
- Official dashboards for queues, metrics, and resolution updates
- Before/after resolution proof
- English and Kannada interface support
- Responsive, mobile-first user experience
- Supabase-backed data and storage integration

## Tech stack

- Next.js App Router, React 19, and TypeScript
- Tailwind CSS and reusable UI components
- Supabase Auth, PostgreSQL, and Storage
- ESLint and modern TypeScript tooling

## Getting started

```bash
npm install
npm run dev
```

Open [http://localhost:3001](http://localhost:3001).

Create a local `.env.local` file from the example configuration and add the required Supabase values. Never commit `.env.local` or service-role keys.

## Available scripts

```bash
npm run dev      # Start the development server on port 3001
npm run build    # Create a production build
npm run start    # Serve the production build
npm run lint     # Run ESLint
```

## Project focus

This project demonstrates product thinking, civic workflow design, geospatial routing logic, evidence-based status transitions, and a responsive full-stack implementation.

## Status

Active portfolio project. The live demo, when available, is linked from the repository description.

## License

See the repository for licensing details.
