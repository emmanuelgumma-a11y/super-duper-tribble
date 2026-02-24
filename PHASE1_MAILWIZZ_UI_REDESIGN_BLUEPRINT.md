# Sendoto – Phase 1 MailWizz UI Redesign Blueprint

## 0) Mission and non-negotiables

- **Goal:** Rebuild Sendoto’s customer-facing experience to look and feel like a premium SaaS while preserving MailWizz core behavior and feature wiring.
- **Constraint:** Do **not** alter MailWizz business logic, queue behavior, campaign logic, or feature relationships.
- **Operational model:** Fiverr developer continues manual customer provisioning, email service setup, and one-domain warm-up assignment per customer.
- **Delivery target:** Ship an MVP premium UI shell in 7 days; complete the first production-grade UI slice in 24 hours.

---

## 1) Architecture overview (Phase 1)

### 1.1 High-level architecture

Use a **strangler-fig UI architecture**:

1. Keep MailWizz backend (PHP/Yii + DB) as source of truth.
2. Introduce a **new customer UI layer** (“Sendoto Console”) that consumes MailWizz data via:
   - MailWizz APIs where available.
   - Read-safe DB views/adapters for missing API gaps.
3. Keep existing MailWizz customer auth/session as identity provider.
4. Route selected customer pages through the new UI shell while leaving un-redesigned screens accessible.

### 1.2 Components

- **MailWizz Core**
  - Existing campaigns, lists, segments, domains, sending servers, tracking, quotas.
- **Sendoto UI Theme Layer**
  - New layout system, design tokens, glass/minimal cards, spacing system, typography.
- **Integration Adapter Layer**
  - API clients + mapping layer that transforms MailWizz entities into UI view models.
- **Feature Flags / Page Routing Toggle**
  - Enable screen-by-screen rollout (Dashboard first, then Domains, Campaigns, Contacts).

### 1.3 Why this is best for 7-day launch

- Lowest risk: no deep MailWizz logic rewrite.
- Fastest speed: visual/UX lift first, backend stable.
- Controlled rollout: can fall back to legacy page if bug appears.

---

## 2) Integration model options (choose one)

### Option A — In-place MailWizz theme override (**Recommended**)

**Model:** Build a custom customer theme/layout inside MailWizz customer app templates and assets.

- Pros:
  - Fastest implementation.
  - Reuses existing auth and ACL natively.
  - No cross-domain/session complexity.
- Cons:
  - Frontend architecture constrained by MailWizz view stack.

**Use when:** 7-day deadline, no functional change allowed, minimal risk required.

### Option B — Sidecar frontend + backend adapter

**Model:** Separate SPA (e.g., Next.js) reading MailWizz via APIs/adapter service.

- Pros:
  - Best long-term UX flexibility.
- Cons:
  - More auth complexity, API coverage gaps, slower to production.

**Use when:** Post-launch v2 after revenue momentum.

### Option C — Hybrid embedded panels

**Model:** New UI shell wraps existing pages via iframe/embedded route handoff.

- Pros:
  - Quick skinning.
- Cons:
  - UX inconsistency, poor performance, brittle.

**Recommendation:** **Option A now**, schedule Option B exploration in Phase 2.5.

---

## 3) Exact file structure (Option A)

> Adapt paths to your exact MailWizz install if folder names differ. Keep structure deterministic for Manus AI.

```txt
/apps
  /customer
    /components
      /sendoto
        Topbar.php
        Sidebar.php
        StatsCard.php
        EmptyState.php
        DomainStatusPill.php
    /controllers
      SendotoDashboardController.php
      SendotoDomainsController.php
      SendotoCampaignsController.php
    /views
      /sendoto
        /layouts
          main.php
          auth.php
        /dashboard
          index.php
        /domains
          index.php
          detail.php
        /campaigns
          index.php
        /partials
          hero-banner.php
          kpi-grid.php
          setup-checklist.php
    /assets
      /sendoto
        /css
          tokens.css
          glass-theme.css
          layout.css
          components.css
          pages-dashboard.css
          pages-domains.css
        /js
          app-shell.js
          dashboard.js
          domains.js
          campaigns.js
        /img
          logo-mark.svg
          logo-wordmark.svg
          bg-gradient.webp
/common
  /components
    /sendoto
      ApiMapper.php
      DomainHealthService.php
      CustomerPlanGuard.php
/common
  /config
    sendoto.php
```

### File responsibilities

- `tokens.css`: color scale, spacing, radius, blur, shadows.
- `glass-theme.css`: translucent cards, gradients, backdrop effects.
- `layout.css`: sidebar/topbar/grid rules.
- `components.css`: reusable card/button/badge/table styles.
- `ApiMapper.php`: standardize MailWizz entities for consistent frontend rendering.
- `CustomerPlanGuard.php`: enforce one warm-up domain policy in UI visibility/alerts.

---

## 4) Database linking approach (no risky schema rewrites)

### 4.1 Strategy

- **Primary read path:** MailWizz service layer/API.
- **Secondary read path:** SQL read-only queries for fields not surfaced cleanly.
- **Write path:** Use existing MailWizz controllers/models only.
- **No direct ad-hoc writes** from UI JS.

### 4.2 Mapping table

Create a mapping document for Manus AI using this format:

| UI Widget | MailWizz Source | Access Type | Notes |
|---|---|---|---|
| Total active campaigns | campaigns table/service | Read | Filter by customer + active status |
| Contacts count | lists + subscribers aggregate | Read | Sum across customer lists |
| Domain warm-up status | custom/domain metadata used by ops flow | Read | Show one assigned domain only |
| Deliverability hints | campaign/bounce/complaint indicators | Read | Derived metric, no overwrite |
| New campaign action | existing campaign create endpoint | Write | Preserve current flow |

### 4.3 Data safety rules

- Add DB user with read-only privileges for any raw query adapter.
- Keep all warm-up assignment writes restricted to ops/admin flow.
- Log every new UI mutation route to audit table or app logs.

---

## 5) Authentication strategy

### 5.1 Required behavior

- Reuse MailWizz customer login/session/cookies.
- No second login in Phase 1.
- Preserve existing password reset, 2FA (if enabled), and ACL.

### 5.2 Flow

1. User authenticates via existing MailWizz login.
2. On success, route to `/customer/sendoto-dashboard`.
3. Middleware checks customer session + plan entitlement.
4. UI loads mapped data via server-rendered payload + AJAX refresh where needed.
5. Unauthorized route access falls back to default MailWizz permission handler.

### 5.3 Guardrails

- CSRF on all POST/PUT/DELETE.
- Session timeout unchanged.
- Use same domain/subdomain to avoid cookie fragmentation.

---

## 6) API mapping blueprint

### 6.1 Adapter contract (example)

Define stable response contract so frontend stays clean:

```json
{
  "customer": {"id": 0, "name": "", "plan": ""},
  "kpis": {
    "activeCampaigns": 0,
    "totalContacts": 0,
    "emailsSent30d": 0,
    "replyRate": 0
  },
  "domain": {
    "name": "example.com",
    "warmupStatus": "warming|ready|attention",
    "dns": "valid|missing",
    "healthScore": 0
  },
  "alerts": []
}
```

### 6.2 Endpoints to expose first

- `GET /customer/sendoto-api/dashboard-summary`
- `GET /customer/sendoto-api/domain-status`
- `GET /customer/sendoto-api/campaign-list`
- `POST /customer/sendoto-api/campaign-create` (proxy to existing flow)

### 6.3 API principles

- Never duplicate MailWizz business logic.
- Adapter formats only (shape + labels + computed display metrics).
- Return deterministic error codes for Manus AI UI states.

---

## 7) UI/UX structure diagram

```txt
[App Shell]
 ├─ Sidebar
 │   ├─ Dashboard
 │   ├─ Campaigns
 │   ├─ Contacts
 │   ├─ Domains (single warm-up domain view)
 │   ├─ Deliverability
 │   ├─ Settings
 │   └─ Support
 ├─ Topbar
 │   ├─ Workspace / Account
 │   ├─ Quick actions (New Campaign, Validate List)
 │   ├─ Notifications
 │   └─ User menu
 └─ Main Content
     ├─ KPI row (glass cards)
     ├─ Warm-up domain health panel
     ├─ Campaign performance panel
     ├─ Setup checklist / recommended actions
     └─ Activity feed
```

### Visual direction (from your reference)

- Dark-indigo gradient background base.
- Frosted glass cards (`backdrop-filter: blur(...)`).
- High spacing discipline (8px scale: 8/16/24/32).
- Rounded corners (12–16px) + subtle border alpha.
- White/soft-blue typography hierarchy.
- Single accent color for action consistency.

---

## 8) Navigation structure (customer-facing)

### Primary nav

1. **Dashboard** – overview + warm-up health + actions.
2. **Campaigns** – create/manage campaigns (existing MailWizz flows wrapped in new layout).
3. **Contacts** – lists, imports, suppression, validation entry point.
4. **Domain** – exactly one assigned warm-up domain status and DNS checklist.
5. **Deliverability** – inboxing indicators, spam risk guidance.
6. **Settings** – profile, API keys, tracking domain settings.
7. **Support** – ticket/contact + onboarding docs.

### UX rules

- Keep page titles explicit and conversion-oriented.
- Every page has top-right primary CTA.
- Replace generic technical labels with outcome labels (e.g., “Inbox Health” not “Diagnostics”).

---

## 9) Step-by-step build order for Manus AI (strict)

### Day 1 (first 24 hours) – **what to build first**

#### Block A — Foundation (hours 0–4)

1. Create Sendoto theme asset folders and base layout files.
2. Implement design tokens (`tokens.css`) and base shell (`main.php`).
3. Build reusable components: Sidebar, Topbar, Card, Status Pill.
4. Add route toggle flag in config (`sendoto.php`) for staged rollout.

**Done when:** New shell renders with placeholder content for authenticated customer.

#### Block B — Data plumbing (hours 4–10)

5. Implement `SendotoDashboardController`.
6. Build `ApiMapper.php` and dashboard summary endpoint.
7. Connect KPI widgets to real MailWizz data (campaigns/contacts/sent volume).
8. Add domain status adapter with one-domain constraint display.

**Done when:** Dashboard shows real customer metrics and assigned domain status.

#### Block C — UX polish pass (hours 10–16)

9. Apply glass theme styles and spacing system consistently.
10. Add loading/empty/error states for each dashboard block.
11. Add alert banners for misconfigured DNS/warm-up attention.

**Done when:** Dashboard is production-presentable on desktop/tablet.

#### Block D — QA + fallback safety (hours 16–24)

12. Validate permission boundaries with low-privilege customer user.
13. Confirm no legacy feature regression (campaign create/edit/send).
14. Add feature flag fallback to legacy dashboard if API fails.
15. Capture screenshots for handoff and approve visual baseline.

**Done when:** New dashboard can be enabled for pilot customers safely.

---

## 10) Execution checklist (Manus-ready)

- [ ] New UI shell mounted under authenticated customer area.
- [ ] Existing MailWizz functionality untouched and working.
- [ ] Dashboard data mapped from real source, no mock data.
- [ ] One-domain warm-up rule visible and enforced in UI messaging.
- [ ] Feature flag for instant rollback.
- [ ] Visual system matches clean/minimal/glass direction.
- [ ] Loading/empty/error states complete.
- [ ] Pilot-ready by end of first 24 hours.

---

## 11) Immediate tactical notes for your team

- Keep Fiverr dev’s ops process unchanged in Phase 1.
- Expose “Warm-up managed by Sendoto team” status so customer sees concierge value.
- Prioritize **perceived premium experience** on first login:
  - fast render,
  - clear KPI story,
  - domain health confidence,
  - obvious next action CTA.

This maximizes retention and justifies your $500/mo flat plan positioning quickly.
