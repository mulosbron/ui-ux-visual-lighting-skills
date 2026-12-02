---
name: landing-page-builder
description: Builds high-converting, modern single-file HTML/CSS landing pages from raw website copy, offer details, testimonials, and a target CTA URL. Supports iterative screenshot-based visual refinement and deployment to Claude Artifacts, Netlify, WordPress, or GoHighLevel.
---

# Landing Page Builder Skill

## Purpose
Turn unstructured website copy, offer notes, and social proof into a clean, modern, conversion-focused landing page in a single HTML file—no coding knowledge required.

## Required Inputs
Ask for (or extract from user paste):
1. **Offer / Website Info**: Core value proposition, features/bonuses, target audience, and pricing/offer details.
2. **Primary Goal**: Default = `convert traffic`.
3. **CTA Destination URL**: Exact portal, checkout, or booking link (`cta_url`).
4. **Social Proof (Optional)**: Testimonials, case studies, metrics, or agency credentials.

## Execution Workflow
1. **Information Architecture**:
   - **Hero Section**: Clear outcome-driven headline, concise subheadline, primary CTA button linking to `cta_url`, and trust indicator.
   - **Problem / Agitation**: Address the visitor's current bottleneck concisely.
   - **Solution & Offer Breakdown**: Structured feature/benefit cards tailored to the pasted info.
   - **Social Proof / Testimonials**: Incorporate all user-supplied testimonials verbatim (never fabricate quotes).
   - **Agency / Creator Authority**: Brief credibility section based on supplied bio/agency info.
   - **Final Conversion CTA**: High-contrast closing call-to-action block linking to `cta_url`.
2. **Technical & Visual Standards**:
   - Output a **single self-contained HTML file** with embedded modern CSS (responsive Flexbox/Grid, clean typography, strong visual hierarchy, accessible contrast).
   - Route **every** CTA button throughout the page to the exact `cta_url`.
   - Zero external build steps so the file works immediately in Claude Artifacts, Netlify drag-and-drop, WordPress Custom HTML blocks, or GoHighLevel HTML elements.
3. **Iterative Polish Loop**:
   - After v1 renders, invite the user to share a screenshot or tweak request (e.g., "improve spacing", "make hero bolder", "add urgency banner") and apply targeted edits.

## Deployment Options to Suggest
- **Instant Share**: Publish as a live Artifact link.
- **Custom Domain**: Download HTML/project files and drag-and-drop onto Netlify.
- **CMS Embed**: Copy HTML into a WordPress Custom HTML block or GoHighLevel HTML section.
