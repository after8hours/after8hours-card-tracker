---
name: card-benefits-tracker
description: >-
  Build a privacy-first, mobile-friendly single-page Credit Card Benefits & Annual Fee Tracker web app
  (个人信用卡福利与年费管家) from a user's sanitized card list. Use this skill whenever the user asks to
  create, customize, or update a personal credit card perks/credits tracker, annual fee calendar, or
  category "which card to swipe" cheat sheet without connecting bank accounts.
---

# Credit Card Benefits Tracker Skill (`card-benefits-tracker`)

Guide the user from a plain-text, privacy-safe card list to a self-contained, mobile-first single-page web app that tracks credit card annual fees, recurring credits across 5 reset cadences, expiring perks (`≤ 7 days`), and category swipe priorities.

## Mandatory Privacy Guardrails (Run First)

Before processing user inputs or writing any seed data into code, enforce the **3 Never-Collect Rules**:

1. **Zero Card Numbers or Last-4 Digits**: Never ask for, store, or output full card numbers OR 4-digit card endings (`last4`). If the user pastes last-4 digits or redemption certificate numbers, strip them immediately and warn the user.
2. **Zero Raw Statements**: Refuse raw bank statement PDFs or screenshots containing billing addresses, account numbers, or transaction histories. Ask for plain-text card names and annual fee billing months instead.
3. **Zero Real Names**: Never hardcode real personal names into the generated app. Default to a clean single holder (`持卡人 1`), and allow user-customizable neutral labels (`P1` / `P2`, `我` / `配偶`, `爸妈`, or `个人卡` / `商业卡`) when multi-person or multi-group filtering is needed.

---

## Workflow

### Step 1: Collect the Sanitized Card List

1. If the user has not yet listed their cards, share the structure in [`templates/card-list-template.md`](./templates/card-list-template.md) and ask only for public/non-sensitive fields:
   - **Card name & issuer** (e.g., `Chase Sapphire Preferred`, `Amex Gold`)
   - **Annual fee & billing month** (`1–12 月`; optional `首年免年费` note)
   - **Key recurring credits/perks** the user wants to track (or offer to look up standard public perks for their card names)
   - **Optional cardholder / group tag** (e.g., `持卡人 1` / `持卡人 2`, `P1` / `P2`, or `个人卡` / `商业卡`) if tracking multiple people or wallets
2. **Optional Read-Only Portfolio MCP (Zero-MCP by Default)**: This skill requires **no MCP servers** by default. However, if the user already has a read-only credit card tracker MCP configured in their own client (for example, **MaxWorth MCP** at `https://mcp.maxworth.app/mcp` in global `mcp_config.json`), you may offer to read their card list and perk usage directly from that MCP instead of asking them to type it manually — while still stripping any real names, card last-4 digits, or account balances before writing seed data into the generated app.
3. Sanitize any pasted or MCP-fetched text per the Mandatory Privacy Guardrails above before proceeding.

### Step 2: Consult the Verified Card Catalog & Web-Verify Current Rules

Credit card issuers frequently revise annual fees, statement credit amounts, eligible merchants, and reset cadences.

1. **Check the Built-in Verified Baseline First**: Read [`catalog/cards-catalog.json`](./catalog/cards-catalog.json) (`verified_at: "2026-12"`, covering 50 mainstream US cards across Chase, Amex, Capital One, Citi, Alaska/Bank of America, Bilt, Wells Fargo, U.S. Bank, and Discover) for pre-verified annual fees, recurring credits, reset cadences, point valuations, and conditional notes.
2. **Web-Verify Unlisted Cards or Newer Refreshes**: For any card not in [`catalog/cards-catalog.json`](./catalog/cards-catalog.json) (or when running significantly after `2026-12`), **use web search to verify current official issuer terms** rather than relying purely on model memory.
3. Pay special attention to common hallucination traps:
   - Perks discontinued or added in recent card refreshes (e.g., CSR $795 & Amex Platinum $895 refreshes, CSP $100 hotel credit, Bilt Obsidian choice category, 2nd-year renewal requirements).
   - Whether a benefit resets on a **calendar period** (`每月 / 每季 / 每半年 / 自然年`) vs. **cardmember anniversary** (`开卡周年`).
4. If any benefit amount or cadence is ambiguous or legacy-grandfathered, explicitly flag it to the user so they can confirm against their account.

### Step 3: Build the Mobile-First Single-Page Web App

Generate a clean, high-readability, mobile-portrait single-page web application (self-contained single-file HTML/CSS/JS or host React artifact, running directly in any browser with zero build step — see [`demo/index.html`](./demo/index.html) for the complete reference implementation with an offline inline 1-click catalog picker, and [`prompts/one-shot-prompt.md`](./prompts/one-shot-prompt.md) for the standalone prompt):

1. **Clean Mobile UI Design System**:
   - **Canvas & Shell**: Centered mobile app shell (`max-width: 440px` on desktop with subtle frame shadow; full-bleed on phones), warm off-white background (`#F7F5F0`), crisp rounded white cards (`#FFFFFF`, `16px–20px` radius, soft border `#EAE6DD`), generous touch targets (`≥ 44px`), and clean system sans-serif typography.
   - **Sticky Header & Tab Separation**: Keep all card-adding, catalog-picking (`📚 美卡库选卡` / `+ 自定义`), holder management (`⚙️ 多人 / 改名`), and JSON backup controls **strictly inside the `卡片` tab** so `年费`, `福利`, and `刷哪张` remain clutter-free read/tracking views. Default to **1 holder (`持卡人 1`)** on fresh load; show the multi-holder filter bar across tabs only when the user has configured 2+ holders.
   - **Fixed Bottom 4-Tab Bar**: Always-accessible bottom navigation (`卡片` / `年费` / `福利` / `刷哪张`) with active highlight and urgent badge count on `福利` when perks expire within 7 days.
2. **Bottom 4-Tab Views**:
   - **`卡片` (Cards)**: When the wallet is empty on first load, show a clean **0-card Quick-Start Empty State** (primary CTA to pick from the built-in catalog, plus secondary `+ 手动添加自定义卡` and opt-in `⚡ 先加载 4 张示例卡体验` — never force unremovable sample cards). Once populated, display cards grouped by issuer with dynamic holder/group color badge, annual fee & billing month, key reward multipliers, per-card `编辑` and direct 1-tap `移除` buttons, plus a `🗑️ 清空全部` (with confirm modal) toolbar action.
   - **`年费` (Annual Fees)**: `1–12 月` timeline showing which cards bill annual fees in each month, plus a top summary card computing total annual fees, per-holder breakdown, and active card count (respecting the active holder filter).
   - **`福利` (Benefits & Credits)**: List of trackable perks showing card name, holder badge, total cap, used amount, remaining progress bar, and reset cadence (`每月`, `每季`, `每半年`, `自然年`, `开卡周年`).
     - Compute days remaining until the current cycle resets; **automatically highlight unfinished perks expiring in `≤ 7` days with a red urgency badge (`剩余 X 天 · 即将过期`)** and sort urgent unfinished perks to the top, plus filter pills (`待使用 / 7天内到期 / 已用完 / 全部`).
     - Provide `+ 记一笔` (quick-fill full remaining balance or enter custom partial amount) and `重置本期` (reset current period usage to `$0`) buttons on each perk.
   - **`刷哪张` (Which Card to Swipe)**: Scene-based priority cheat sheet (`餐饮吃饭`, `超市买菜`, `机票航空`, `酒店住宿`, `日常兜底`) automatically ranked from the user's cards, plus an instant keyword search box (filtering by category, merchant keyword, or card name).
3. **In-App Add & Edit Modal (No Re-Prompting Required)**:
   - Top-right `+ 自定义` button, per-card `编辑` button, and `⚙️ 持卡人` modal allow the user to customize holder/group names (`P1 / P2 / 爸妈 / 个人 / 商业`), add or delete cards, assign any holder tag, edit annual fee & billing month, edit category multipliers, and add/edit/remove recurring benefit items directly in the UI.
4. **JSON Backup Export & Import**:
   - Provide `导出 JSON 备份` (downloads a timestamped `.json` snapshot) and `导入 JSON 备份` (restores from `.json` file with schema validation), plus an opt-in `加载示例卡` option and `清空全部` action so users always control their card list cleanly.
5. **Sandbox-Safe Persistent Storage (Zero Backend / Zero Bank Login)**:
   - Never add external database servers, login walls, or bank/Plaid integrations unless explicitly requested.
   - Implement a resilient storage adapter that never crashes in sandboxed iframes (such as Claude Artifacts):
     1. Prefer platform-provided personal persistent storage APIs if exposed by the host runtime.
     2. Otherwise wrap `window.localStorage.getItem` / `setItem` inside `try { ... } catch (err) { ... }` (never call raw `localStorage` unprotected, as sandboxed iframes can throw `SecurityError` and cause a blank screen).
     3. Fall back gracefully to in-memory state with a subtle non-blocking notice reminding the user to use `导出 JSON 备份` if browser storage is restricted.

### Step 4: Validate & Communicate Honest Boundaries

Before presenting the finished app:

1. **Self-Check**:
   - Confirm zero real names, zero 4-digit card endings, and zero external bank API calls exist anywhere in source files.
   - Verify mobile viewport usability (`375px–430px` width): no clipped bottom tabs, working `+ 记一笔` progress updates, working `+ 新增 / 编辑` modal, and valid JSON export/import round-trip.
2. **User Handoff Notes**:
   - Explain how to save the web app as a phone home-screen icon (open preview/published link in mobile Safari or Chrome → Share → **Add to Home Screen / 添加到主屏幕**).
   - State the 3 operational boundaries clearly:
     1. **Manual logging**: Does not connect to bank accounts; tap `+ 记一笔` after using a credit (ideal for a quick monthly check-in).
     2. **No system push notifications**: Relies on opening the app to see the red `≤ 7 天` expiring badge.
     3. **Backup & issuer updates**: Tap `导出 JSON 备份` before clearing browser cache or switching phones, and update perk rules manually when banks change terms.

---

## Attribution

Original workflow and template designed by **八小时外研究所 (after8hours)**.
