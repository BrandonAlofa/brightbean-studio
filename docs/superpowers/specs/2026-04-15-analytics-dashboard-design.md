# Analytics Dashboard — Design Spec

**Date:** 2026-04-15
**Repo:** brightbeanxyz/brightbean-studio
**Status:** Approved

## Overview

Add an engagement analytics dashboard to BrightBean Studio. A content creator managing 4+ brand deals — each with its own social media accounts — can see how recent posts are performing across platforms without leaving BrightBean.

**Primary audience:** Content creators with multiple brand partnerships, each mapped to a BrightBean workspace with connected social accounts.

**Core metric focus:** Engagement — likes, comments, shares, saves, engagement rate. These are the proof that content landed for brand partners.

**Time horizon:** Last 7–14 days of posts. Quick feedback loop, not long-term trend analysis.

**Data freshness model:** On-demand refresh. User clicks "Refresh" to pull latest metrics from platform APIs. No background polling.

## Architecture

New Django app: `apps/analytics`. Follows BrightBean's existing conventions:
- UUID primary keys
- `WorkspaceScopedManager` for queryset scoping
- HTMX partials for dynamic updates
- Alpine.js for client-side interactivity
- Tailwind CSS for styling

### Why a dedicated app with DB persistence

- Follows the project's one-app-per-domain pattern (composer, calendar, inbox, etc.)
- Reuses existing `credentials`, `workspaces`, and `social_accounts` infrastructure
- DB-backed metrics enable fast page loads after first fetch
- Stored snapshots allow future week-over-week comparisons
- On-demand refresh means the DB acts as a user-controlled cache

## Data Model

### PostSnapshot

Stores a point-in-time capture of engagement metrics for a published post. Upserted on refresh (keyed on `social_account` + `platform_post_id`), so each post always has exactly one row with the latest metrics.

| Field | Type | Purpose |
|---|---|---|
| `id` | UUIDField (PK) | Standard |
| `workspace` | FK → Workspace | Scoping |
| `social_account` | FK → SocialAccount | Which account/brand |
| `platform_post` | FK → PlatformPost (nullable) | Link to BrightBean post if published through the app |
| `platform_post_id` | CharField | Native post ID on the platform |
| `post_url` | URLField | Link to post on the platform |
| `post_text` | TextField | Caption snippet for display |
| `post_type` | CharField | image, video, reel, carousel, etc. |
| `posted_at` | DateTimeField | When the post was originally published |
| `likes` | IntegerField | |
| `comments` | IntegerField | |
| `shares` | IntegerField | |
| `saves` | IntegerField | |
| `engagements` | IntegerField | Total engagement (platform-calculated) |
| `impressions` | IntegerField | For engagement rate calculation |
| `extra` | JSONField | Platform-specific extras |
| `fetched_at` | DateTimeField | When this snapshot was captured |

**Unique constraint:** `(social_account, platform_post_id)` — enforces one row per post per account.

### RefreshLog

Tracks each refresh action for observability and error display.

| Field | Type | Purpose |
|---|---|---|
| `id` | UUIDField (PK) | Standard |
| `workspace` | FK → Workspace | Scoping |
| `social_account` | FK → SocialAccount | Which account was refreshed |
| `status` | CharField | `success` / `error` / `rate_limited` |
| `posts_fetched` | IntegerField | Count of posts fetched |
| `error_message` | TextField | Error details if failed |
| `started_at` | DateTimeField | When the refresh began |
| `completed_at` | DateTimeField | When the refresh finished |

## Provider Layer

### New abstract method on SocialProvider

```python
@abstractmethod
def get_recent_post_metrics(
    self, access_token: str, account_platform_id: str, limit: int = 20
) -> list[PostMetrics]:
    """Fetch metrics for recent posts."""
```

Each provider implements this by calling its platform's API. Post identification metadata is carried in the `extra` dict of the existing frozen `PostMetrics` dataclass using these standardized keys:

- `extra["platform_post_id"]` — native post ID (required)
- `extra["post_url"]` — permalink to the post (required)
- `extra["post_text"]` — caption/title text (required, may be truncated)
- `extra["posted_at"]` — ISO 8601 timestamp string (required)
- `extra["post_type"]` — one of: `image`, `video`, `reel`, `carousel`, `story`, `short`, `pin` (required)

The service layer maps these `extra` keys into `PostSnapshot` model fields during upsert. This avoids modifying the frozen `PostMetrics` dataclass while keeping a clear contract between providers and the analytics service.

### Priority platforms (implement first)

1. **Instagram** — Instagram Graph API (`/media` + `/insights`)
2. **TikTok** — TikTok Content Posting API (video metrics endpoints)
3. **YouTube** — YouTube Data API v3 (`/videos` with `statistics` part)

### Deferred platforms

LinkedIn, Pinterest, Threads, Bluesky, Mastodon, Google Business Profile — these get a default implementation that raises `NotImplementedError`. The dashboard gracefully skips them.

### Fetch flow

1. User clicks "Refresh" on a brand's dashboard
2. `apps/analytics/services.py` iterates over the workspace's connected `SocialAccount`s
3. For each account, instantiates the provider via the existing provider registry, calls `get_recent_post_metrics()`
4. Upserts `PostSnapshot` rows (keyed on `social_account` + `platform_post_id`)
5. Creates a `RefreshLog` entry per account with the result

Each platform refreshes independently — one failure does not block others.

## Views, URLs, and Templates

### URL structure

Registered under `apps/analytics/urls.py`, included in the root URL conf.

| URL | View | Purpose |
|---|---|---|
| `/analytics/` | `brand_list` | Landing page — workspace cards with summary stats |
| `/analytics/<workspace_id>/` | `brand_dashboard` | Single brand's metrics across all connected accounts |
| `/analytics/<workspace_id>/refresh/` | `refresh_metrics` | HTMX POST — on-demand fetch, returns updated partials |

### Brand list page (`/analytics/`)

Grid of workspace cards. Each card shows:
- Workspace name and icon
- Connected platform badges (Instagram, TikTok, YouTube icons)
- Summary stat: total engagements in last 7 days (or "No data yet — click to refresh")

Click a card to drill into the brand dashboard.

### Brand dashboard page (`/analytics/<workspace_id>/`)

**Layout: Stacked sections** (one per connected platform, collapsible).

Components:
- **Header** — brand name, last refreshed timestamp, "Refresh" button
- **Summary bar** — four stat cards showing total likes, comments, shares, saves across all accounts for the visible time window
- **Per-account sections** — one collapsible section per connected `SocialAccount`:
  - Account name + handle + follower count
  - Bar chart of engagements per post (last ~20 posts, newest on right)
  - Post table: caption snippet, post type badge, likes, comments, shares, saves, engagement rate, posted date
  - Posts sortable by any metric column

### Refresh flow

- "Refresh" button sends HTMX POST to `/analytics/<workspace_id>/refresh/`
- View calls `refresh_metrics()` service
- Returns updated dashboard partial via HTMX swap
- `hx-indicator` spinner shows during the multi-second API calls

### Navigation

Add "Analytics" link to the existing sidebar, following the same pattern as Calendar, Inbox, Media Library.

## Charting

**Library:** Chart.js (~60KB), vendored into `static/js/` alongside the existing `htmx.min.js` and `alpine.min.js`. No npm build step.

**Chart type:** Vertical bar chart, one per platform section.

- **X-axis:** recent posts (newest on right), labeled with truncated captions
- **Y-axis:** total engagements
- **Hover tooltip:** full breakdown — likes, comments, shares, saves
- **Bar color:** platform brand color (Instagram pink/gradient, TikTok teal, YouTube red)

**Initialization:** Alpine.js `x-init` directive on the chart container, consistent with existing patterns.

## Error Handling

### API failures during refresh

Each platform refreshes independently. If TikTok fails but Instagram succeeds:
- Dashboard shows fresh Instagram data
- TikTok section shows inline error banner: "Could not refresh TikTok — last data from [timestamp]. Try again."
- `RefreshLog` records the failure with error details

### Rate limiting

Providers already have `RateLimitConfig`. On rate limit response, the dashboard shows: "Rate limited — try again in X minutes."

### No data yet

- First visit before any refresh: empty state with prominent "Refresh now" CTA
- Account connected but no recent posts: "No posts found for this account in the last 14 days."

### Disconnected accounts

If `SocialAccount.connection_status` is `disconnected` or `error`: muted card reading "Account disconnected — reconnect in Settings to fetch metrics."

### Unsupported platforms

Platforms without `get_recent_post_metrics` implementation show: "Analytics not yet available for [platform]." No errors thrown.

## Testing

### Unit tests (`apps/analytics/tests/`)

- **Model tests** — `PostSnapshot` upsert logic: create new, update existing, verify unique constraint on `(social_account, platform_post_id)`
- **Service tests** — `refresh_metrics()` with mocked providers: success path, partial failure (one provider fails, others succeed), rate limit handling
- **Engagement rate calculation** — verify `engagements / impressions` math, handle zero-impression edge case

### Integration tests

- **View tests** — authenticated requests to analytics URLs, verify correct workspace scoping (cannot see another org's data), HTMX partial responses on refresh
- **Provider adapter tests** — one test per implemented provider using recorded API response fixtures, verifying mapping from platform JSON into `PostMetrics`

### Out of scope

- No end-to-end browser tests (no Selenium/Playwright in the project)
- No live API tests (require real tokens, flaky by nature)
