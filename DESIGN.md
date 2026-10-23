# ENERGIE Design System — IT / EN
Version 0.1. Source of truth: ENERGIE Brand Guidelines 2024 (company PowerPoint).

## Identità / Identity
**Equilibrio naturale / Natural equilibrium.** Premium but approachable, authoritative without jargon, serious without stiffness. Spacious editorial layouts, warm light and disciplined UI. Cohere is an inspiration for enterprise layout; Linear for product interaction; Oura for natural editorial mood. None overrides the ENERGIE brand book.

## Official colors / Colori ufficiali
Forest / Verde scuro: #1C291E (primary); Gold / Giallo oro: #E8C100 (primary); Olive / Verde oliva: #354137; Mist / Bianco grigio: #E9EAE9; Clay / Arancio: #934C28; Black / Nero: #000000. White #FFFFFF, Paper #F5F6F2 and Line #DFE5DD are **derived digital design decisions**, not official primary colors. Forest text on gold has approximately 8.7:1 contrast. Never use white text on gold for text.

## Typography / Tipografia
DM Sans for headings and calls-to-action, Roboto for body. The brand book mentions DM Sans Light and ExtraBold, 40px+ principal headings, 32px+ secondary headings and 12–18px body. Mobile UI may use a responsive practical scale. Do not redistribute fonts.

## Logo / Marchio
The flame-leaf triad forms a tilted E. Never redraw, rotate, recolor, distort, split, add gradients, change proportions or remove details. Keep the official clear space. The existing company SVG uses #EEBF00, unlike the 2024 brand gold #E8C100. Preserve the original vector; this discrepancy requires brand-owner review.

## Photography / Fotografia
Nature, trees, landscapes and warm dawn/sunset/twilight light. People, buildings and abstract compositions only when aesthetically coherent. Use original or cleared/licensed images; do not extract copyrighted photography from the brand-book PowerPoint into public assets.

## Digital contexts / Contesti digitali
- Studio dashboards, CRM, app: forest sidebar, paper backgrounds, restrained gold CTAs, precise real-data tables/KPIs, loading and empty/error states.
- Corporate websites: warm editorial hierarchy, credible service descriptions, premium photography, SEO/accessibility.
- Campaigns: conversion-first but **template-independent** flexible sections (video, recruitment, product, hero, form, FAQ, testimonial). Global ENERGIE tokens are defaults, not forced per-campaign layout.
- Email, PDF, slides, social: reuse color, type, logo protections and voice; medium-specific grids and sizes.
- All contexts: **Italian and English**; localized labels, errors, SEO metadata and consent information.

## Components / Componenti
Buttons (gold with forest labels); navigation; input/select/textarea with explicit labels; cards/KPIs; accessible tables; dialogs; tabs; charts with legends/units; campaign CTA/forms; loading/empty/errors. Focus outlines visible; 44px recommended touch targets; keyboard and reduced-motion support. Never invent production KPIs.

## Consent and tracking / Consenso e tracciamento
GTM, GA4, Meta and other pixels require applicable GDPR consent; no personally identifiable data in analytics events. Campaign attribution belongs to the data/marketing system, not the visual style layer. SQL is lead source of truth and optional Google Workspace copies must synchronize safely.

## Engineering contract / Contratto tecnico
Use tokens/brand.tokens.json, tokens/themes.json, and scoped styles/energie.css. Never use global CSS that affects unrelated WordPress pages. Keep Studio and public campaign themes separate. Pin a commit/tag when reusing. Visual QA at 390px, 768px and 1440px in IT/EN, 200% zoom and WCAG AA contrast. Company approval before release.
