# ChatGPT AI Web Manager

An AI-powered control panel for large-scale e-commerce stores (starting with Shopify),
designed to act like a virtual **store manager + SEO expert + ads strategist**.

## Goals

- Manage **500k+ products** (and growing) with AI assistance.
- Automatically:
  - Categorize products (Shopify collections, product types, tags).
  - Assign **Google Product Categories** and channel-specific attributes.
  - Generate SEO titles, descriptions, meta tags, alt texts.
  - Prepare ad copy for **Google, Meta, TikTok** and other channels.
- Ensure **no critical change** is applied without AI validation and, when desired,
  human approval.

## High-level Architecture

- **Backend (Node/TypeScript + Prisma)**
  - Shopify sync (products, collections, metafields, webhooks).
  - AI services:
    - Product categorization.
    - SEO generation.
    - Ads & creative suggestions.
    - Feed diagnostics (Google Merchant, Meta, TikTok).
  - Job/worker system for batch processing (500k+ products).

- **Frontend (React)**
  - Dashboard (feed health, product AI status).
  - Products view (AI category, tags, confidence, approval workflow).
  - SEO panel (bulk SEO fixes with AI).
  - Ads panel (multi-channel ad copy & campaign suggestions).

## Key Principles

- **AI-first**: No product/category/SEO/ads changes without AI evaluation.
- **Human-in-the-loop** (optional): Approval flows for sensitive actions.
- **Test-first**: All bulk operations are tested in sandbox/test stores before
  hitting the live store.

---

More detailed architecture and implementation notes are in:

- `docs/architecture-v1.md`
