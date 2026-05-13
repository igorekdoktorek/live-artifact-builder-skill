# Zapier and connector quirks

Specific behaviors of common MCP connectors that bit me. Read this when building an artifact that touches one of these.

## Zapier MCP

Zapier MCP is the broadest connector (8000+ apps under one auth) but has specific behaviors that are not documented in tool descriptions.

### Quota / billing — HTTP 402

Every `execute_zapier_read_action` or `execute_zapier_write_action` call consumes ONE task from the user's monthly Zapier plan.

- Free: 100 tasks/month
- Starter: 750 tasks/month
- Professional: 2,000+ tasks/month

When quota is exhausted, every call returns:

```json
{
  "isError": true,
  "error": ["insufficient tasks on account"],
  "errorDetails": {
    "message": "[\n  \"insufficient tasks on account\"\n]",
    "name": "ZapierFacadeError",
    "stack": "ZapierFacadeError: Monolith API Error: [POST /api/v4/implementations/invoke/] 402 Payment Required"
  }
}
```

**Important:** the call does NOT throw an exception. It returns a response object with `isError: true`. If you only catch thrown errors and treat returned response as success, you silently render empty data.

Detect this in your unwrap/handler:

```js
const data = unwrap(raw);
if (data && (data.isError === true || data.error)) {
  const err = new Error(typeof data.error === 'string' ? data.error : JSON.stringify(data.error));
  err.zapierEnvelope = data;
  throw err;
}
```

When showing the error, link the user to billing:
- `https://mcp.zapier.com` — task usage view
- `https://zapier.com/app/billing` — upgrade plan

### The `output` parameter is a filter, not a description

The most subtle Zapier behavior: `output` triggers an auto-generated filter that **renames or drops fields** from the raw API response.

If you write `output: "Daily data with metrics"`, Zapier may:
- Drop fields whose names don't appear in your description
- Rename `insightTrafficSourceType` to a guess like `source` or just omit it
- Return only fields whose role is unambiguous from the description

This is why a tool that returns `trafficSource` in one call (with a specific output) returned `undefined` for `trafficSource` in the next call (with a vague output).

**Always treat `output` as a schema declaration:**

```js
// Bad
output: 'Top videos report'

// Good
output: 'Top videos with title, views, watch_time, and average_view_duration'

// Also good — using exact names you'll parse on the JS side
output: 'For each row: trafficSource (the code like SUBSCRIBER, RELATED_VIDEO, YT_SEARCH), views, watchTimeMinutes'
```

English. Specific. Name every field. The closer to a real schema the better.

### The `instructions` parameter is just a hint

Do NOT put values in `instructions`. The actual parameters go in `params`. `instructions` is a natural-language hint for Zapier's LLM-side parameter resolution, used as a fallback when `params` doesn't fully specify the call.

### Action keys are not guessable

Always call `list_enabled_zapier_actions` (or `discover_zapier_actions` if the app isn't enabled) before calling `execute_zapier_read_action`. The action key for a "search Gmail" might be `find_email` or `gmail_search` or something else — there's no way to know without checking.

### YouTube Analytics specifics

For `report_type: video_time_based`, the API caps results around 10 rows regardless of the requested date range. A 90-day request returns ~10 days. Surface this to the user:

```js
if (days > 28 && trend.results.length < days * 0.5) {
  showWarning(`YouTube returned only ${trend.results.length} of ${days} days (Analytics API limit)`);
}
```

Same data field is named differently across report types within YouTube:
- `video_top` returns `watch_time` (snake_case)
- `video_traffic_source_type` returns `watchTimeMinutes` (camelCase)
- `video_time_based` returns `watchTime` (camelCase)

Always normalize via `pick(row, ['watch_time', 'watchTime', 'watchTimeMinutes', 'estimatedMinutesWatched'])`.

## General connector hygiene

### Auth expiry — HTTP 401

OAuth tokens expire. When they do, calls return 401 / "needs_auth". For most connectors, the fix is the user re-authenticating in the connector dashboard. Don't try to refresh tokens yourself — surface the link.

### Rate limits — HTTP 429

Most connectors rate-limit. Detect 429 / "rate limit" / "too many requests" and:
- Don't immediately retry
- Show a banner: "Slow down — wait a minute and refresh"
- If you have a cache, fall back to it

### Network failures

Browser-side network failures (the artifact runs in a sandboxed iframe). Detect `fetch failed` / `timeout` / `network` and:
- Suggest a retry
- Fall back to cache if available
