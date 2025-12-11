# Architecture v1 – ChatGPT AI Web Manager

## 1. Scope

This project aims to be an **AI-powered control panel** for large e-commerce
catalogs (starting with Shopify), focused on:

- Product categorization & tagging (500k+ products, scalable to 1M+).
- Google Product Category and channel-specific attributes.
- SEO content generation.
- Ads & creative suggestions for Google / Meta / TikTok.
- Feed diagnostics and policy compliance (Google Merchant, Meta Commerce, TikTok).

The system is designed so that **no critical change** (product data, SEO,
ads) happens without being evaluated and shaped by AI.

---

## 2. Core Components

### 2.1 Backend

- **API Layer (Node/TypeScript)**  
  - `/shopify/*` – Shopify integration:
    - Sync products, collections, metafields.
    - Apply changes back (categories, tags, SEO fields, etc.).
  - `/ai/*` – AI endpoints:
    - `categorizeProduct`, `generateSEO`, `generateAds`, `fixFeedIssue`,
      `createProductFromPrompt`.
  - `/jobs/*` – Batch processing:
    - Long-running jobs for categorizing large batches of products,
      generating SEO in bulk, etc.
  - `/reports/*` – Dashboard data:
    - Feed health, AI status counts, error summaries.

- **Database (Prisma)**  
  Key models (names may be adjusted to match existing schema):

  - `Product`  
    - Mirror of Shopify product data (IDs, titles, vendor, price, etc.).

  - `ProductAIState`  
    - AI perspective on each product:
      - `aiCategory`, `googleCategory`, `tags`, `confidence`,
        `status (PENDING/APPROVED/AUTO_APPROVED/REJECTED)`.

  - `AIJob`  
    - Tracks long-running operations:
      - Type, status, counts, timestamps, meta (filters, channel, etc.).

  - `AIChangeLog`  
    - Audit log of AI-driven changes:
      - Before/after values for fields like category, tags, title, description.

- **Workers / Job System**  
  - `SyncShopifyProductsJob`
  - `CategorizeProductsJob`
  - `GenerateSEOJob`
  - `FeedDiagnosticsJob`
  - `CreateProductsFromPromptJob` (optional future extension)

---

## 3. AI Services (Roles)

We model AI as separate “roles” inside `ai.service`:

- **Product Manager AI**
  - Categorizes products.
  - Suggests tags, product types, collections.
  - Ensures consistency across the catalog.

- **SEO Manager AI**
  - Generates titles, descriptions, meta descriptions, alt texts.
  - Follows best practices for Shopify and Google.

- **Ads Manager AI**
  - Creates ad copy and creatives suggestions for:
    - Google Search / Shopping / Performance Max,
    - Meta (Facebook / Instagram),
    - TikTok.

- **Feed Doctor AI**
  - Reads feed errors and policy issues (Google Merchant, Meta, TikTok).
  - Suggests fixes and improved attributes.

Each role is implemented as a function in `ai.service.ts` with a clear JSON
contract: the backend and frontend know exactly what fields to expect.

---

## 4. Main Flows (V1)

### 4.1. Large-scale Product Categorization

1. **Sync** products from Shopify to the local DB in batches.
2. Run `CategorizeProductsJob`:
   - For each product, call `categorizeProduct(productData)`.
   - Store AI output in `ProductAIState` (status = PENDING).
3. In the frontend:
   - List products with AI suggestions, status, and confidence.
   - Allow bulk approval.
4. When approved (or auto-approved based on confidence):
   - Apply changes to Shopify (collections, product_type, tags).
   - Store an entry in `AIChangeLog`.

### 4.2. Product Creation from Prompt

1. User provides a prompt:
   - e.g. “New Lancôme Rénergie HPN 50 ml cream, price 129.99 USD for US market”.
2. Backend calls `createProductFromPrompt(prompt)`:
   - Generates full product draft:
     - Title, description, tags, variants, Google Product Category, SEO fields.
3. Frontend shows a draft form:
   - User can review and edit fields.
4. “Create in Shopify (TEST)” button creates the product in a sandbox store.
5. Once validated, the same flow can be applied to the live store.

---

## 5. Frontend Overview

- **Dashboard**
  - Global stats:
    - Total products, categorized vs. pending,
    - Feed health score per channel,
    - Recent AI jobs and their statuses.

- **Products**
  - Table with:
    - Basic product info (title, vendor, price).
    - Shopify category/collections.
    - AI category, Google category, tags, status, confidence.
  - Actions:
    - Trigger AI categorization for selection.
    - Approve/reject suggestions.
    - View change history for a product.

- **SEO**
  - Filters products with weak SEO.
  - AI suggestions for bulk SEO fixes.
  - Side-by-side comparison before applying.

- **Ads**
  - Select channel(s) and products.
  - Generate draft ad copy and creative ideas.
  - Export for manual use or future API-based campaign creation.

---

## 6. Testing & Safety

- **Sandbox Mode**
  - All write actions go to a test store, not the live store.

- **Dry-run Mode**
  - For any bulk operation, the system can:
    - Generate a “diff report” (what would change),
    - Without applying changes.

- **Audit & Rollback**
  - `AIChangeLog` keeps track of AI-applied changes.
  - Future versions can expose UI to revert certain changes.
