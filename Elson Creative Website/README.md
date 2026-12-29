# Elson Creative — Website

## Overview

The Elson Creative website is the production marketing site for **Elson Creative**, a Lubbock, Texas design studio offering custom website design, development and production hosting, branding, logo design, and graphic design for growing businesses. The site serves as the studio's primary digital presence — presenting services and portfolio work, telling the story behind the studio, and converting visitors into client inquiries through a contact form and a multi-step project questionnaire.

This public repository is intentionally documentation-only. The application source code is private and maintained separately as proprietary business software.

**Live Site:** [elsoncreative.com](https://www.elsoncreative.com)

---

## Purpose

The site was built to give the studio a polished, self-owned home on the web that reflects the same level of craft it delivers to clients. Rather than relying on a template builder or a social media profile alone, Elson Creative presents its services, process, and portfolio with a custom brand identity — and routes every lead through structured intake so projects start with the right information from day one.

---

## What It Covers

### Visitors & Prospective Clients
- Homepage with hero, studio introduction, services overview, featured work, four-step process, and call to action
- About page covering the studio's story, mission and values, approach, differentiators, and team
- Services page detailing all eight offerings — Custom Website Design, Development & Production Hosting, Branding & Visual Identity, Logo Design, Social Media Graphics, Marketing & Promotional Materials, Print Design, and Custom Graphic Design — each with deliverables, plus an FAQ
- Portfolio with a filterable project gallery (Website Design, Development & Hosting, E-Commerce, Branding), per-project case studies with desktop and mobile previews, and a dedicated graphic design section
- Four-step project questionnaire (About You → The Project → Style & Brand → Budget & Timeline) with per-step validation, service and style multi-select, budget and timeline ranges, and referral tracking
- Contact page with studio details, social links, and a contact form
- Automatic confirmation emails sent to anyone who submits a form, including a copy of what they sent
- Custom 404 page and fully responsive, mobile-first layouts
- Subtle scroll-in motion throughout, with all animation respecting the user's reduced-motion preference

### Business Operations
- Form submissions delivered to the studio inbox via Resend with reply-to set to the client's address — one click to respond
- Questionnaire emails organized into clear sections (client, project, style & brand, logistics) with a subject line summarizing the business and requested services
- Layered spam protection on every endpoint: server-side schema validation, a honeypot field that silently absorbs bot submissions, and Cloudflare Turnstile human verification
- Unlisted digital business card pages for NFC tags — Save Contact (on-demand vCard), Call, Text, Email, Website, and Start a Project — excluded from search indexing and the sitemap
- All site copy, services, portfolio projects, and team information live in typed data files, so content updates don't require touching components
- SEO built in: per-page canonical URLs and Open Graph/Twitter tags, dynamically generated social share image, sitemap and robots rules, and Organization/ProfessionalService structured data with the full service catalog
- Vercel Analytics and Speed Insights for traffic and real-user performance monitoring

---

## Operational Value

The platform supports the business by:

- Establishing a credible, branded first impression that demonstrates the studio's capabilities before a conversation ever starts
- Qualifying leads up front — the questionnaire captures services, goals, audience, style direction, budget, and timeline so kickoff calls are productive
- Keeping the inbox clean with multi-layer bot protection that doesn't add friction for real visitors
- Making content updates fast and low-risk through centralized, typed data files
- Supporting discoverability through structured data, canonical metadata, and generated sitemaps

---

## Design

The visual identity for Elson Creative was developed by **Khloe Hudgins**, Co-Owner and Graphic Designer at the studio and a graphic design student at Texas Tech University. Khloe designed the logo and defined the brand palette — deep ink and purple grounded by navy, with warm cream accents — along with the typographic direction that gives the site its light, modern feel. Her work established the visual foundation across the entire platform, from the homepage hero to the portfolio and intake experience.

---

## Platform Summary

The production site was built with **Next.js 16** (App Router, TypeScript) and styled with **Tailwind CSS v4**, with **Framer Motion** powering scroll-based reveal animation and **Lucide** providing iconography. Forms are built with **React Hook Form** and validated end-to-end with **Zod** schemas shared between client and server. Backend integrations include **Resend** (transactional inbox notifications and submitter confirmation emails) and **Cloudflare Turnstile** (bot protection on all form endpoints). Typography is self-hosted via `next/font`. The site is deployed on **Vercel** with automatic deploys from GitHub, Vercel Analytics, and Speed Insights.

---

## Repository Note

This repository does not contain application source code. It exists to provide a public-facing overview of the project and its technical scope for portfolio and documentation purposes.

---

## Copyright

2026 Copyright © Elson Creative. All rights reserved.

This application and its associated software, assets, and documentation are proprietary and protected as business intellectual property. No source code is published in this repository.