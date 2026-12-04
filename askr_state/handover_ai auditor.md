# Handover: ai auditor

Last updated: 2026-12-04 19:23

*Source of truth: `handover_ai auditor.json`*


## Task
Removed the inaccurate '500+ investors' claim from the home page hero and identified a stale hardcoded 'Next pitch evening' date requiring removal or vault-based editability.

## Discussion
Session 1 implemented auto-updating site pages with file-optional entry creation, simplified Portfolio schema, repositioned Resources filter dropdowns, and integrated vault navigation into the main header. Session 2 removed the '500+ investors' claim from HomeClient.tsx and identified the stale 'Next pitch evening: Thursday, 14 November 2026' date. This session completed the removal of '500+ investors' and verified it in the browser on port 3001 (since port 3000 is occupied by the Leaps app). The outstanding decision is whether to remove the pitch evening box entirely or make it editable from the vault.

## Accomplishments
- [x] Removed '500+ investors' claim from frontend/components/HomeClient.tsx hero section
- [x] Verified removal in browser: home page hero now ends at 'Access curated deals in AI, SaaS, and disruptive technologies.'
- [x] Confirmed TypeScript compilation clean after edits (tsc)
- [x] Identified stale hardcoded date 'Next pitch evening: Thursday, 14 November 2026' in HomeClient.tsx requiring decision on removal vs. vault-based editability

## Next Actions
1. Decide on 'Next pitch evening' box: remove it entirely, or implement vault-based editability (new site_config or similar table) to allow date updates without code changes
   *Why: The date has passed and is hardcoded; this decision unblocks the next commit*
2. Commit changes: removal of '500+ investors' from HomeClient.tsx and any decision-related code for the pitch evening box
   *Why: Both sessions' work (removal of '500+ investors' and identification of pitch evening issue) should be committed together*
3. Remove test entries ('Example YouTube video (test)' and 'Example Co (test)') from vault or document cleanup procedure for local development
   *Why: Test data should not persist in the vault; cleanup procedure helps future developers*
4. Implement edit-in-place functionality for vault entries (currently only add/remove supported)
   *Why: Users cannot modify existing entries without deleting and re-adding them*
5. Review and document the 15-second refresh interval in useLive; consider making it configurable or user-triggered if real-time updates are needed
   *Why: Current polling interval is hardcoded; may need adjustment based on usage patterns*

## Decisions
- Simplified Portfolio schema and UI: removed sector, status, stage, invested_month, latest_update, update_month fields; vault form now collects only company name, website, and info — Reduces friction for adding portfolio entries; essential fields (name, website, description) are sufficient for the landing page display
- Repositioned Resources filter dropdown arrows: moved from right edge to inside the select box (12px from right), preventing text overflow and improving visual alignment — Improves visual consistency and prevents layout issues on smaller screens
- Integrated vault navigation into main site header: added 'Assets' link to NavAuth component with active-page indicator — Provides consistent navigation across all pages; users can access vault from any page
- Public-facing pages (Resources, Portfolio, Panel of Experts, Pitched) auto-refresh every 15 seconds and immediately on tab focus — Provides near-real-time visibility of published content without requiring manual page reload; balances responsiveness with server load
- Portfolio, Panel of Experts, and Pitched entries can be created without file uploads; entries show initials instead of photo/logo — Reduces friction for adding entries; not all portfolio companies or experts have logos; file_id is nullable in site_items table
- Vault entries without files have remove (✕) button; entries with files use standard assignment workflow — Provides clear deletion path for file-optional entries; maintains consistency with file-based entry management
- YouTube resources supported via youtube_id parsing and thumbnail display from i.ytimg.com — Allows vault to accept YouTube URLs instead of requiring MP4 file uploads; reduces storage requirements
- Removed '500+ investors' claim from home page hero — Claim was inaccurate and misleading; verified removal in browser

## Files In Play
- `frontend/components/HomeClient.tsx`

## Relational Files
- `frontend/app/vault/VaultClient.tsx` (related): Vault form for creating/managing entries that appear on home page and other public pages
- `frontend/app/resources/page.tsx` (related): Public page that displays vault-published resources with auto-refresh
- `frontend/app/portfolio/page.tsx` (related): Public page that displays vault-published portfolio entries with auto-refresh
- `frontend/app/advisor/page.tsx` (related): Public page that displays vault-published expert entries with auto-refresh
- `frontend/app/pitched/page.tsx` (related): Public page that displays vault-published pitched entries with auto-refresh
- `frontend/components/NavAuth.tsx` (related): Navigation component with 'Assets' link to vault; appears on all pages including home
- `backend/app/routers/vault.py` (related): Backend API for vault operations; publishes entries to site_items and resource_items

## Blockers
- Port 3000 is occupied by the Leaps app (pid 43492); temporary frontend viewing on port 3001 requires stopping Leaps or using a different port
- Backend and frontend servers are not currently running; user must restart them manually or request restart
