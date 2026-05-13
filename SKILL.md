---
name: live-artifact-builder
description: Build robust Cowork Live Artifacts (persisted HTML pages that fetch live data from MCP connectors via window.cowork.callMcpTool and window.cowork.askClaude). Use this skill WHENEVER you're about to call mcp__cowork__create_artifact, or when the user mentions "dashboard", "live page", "tracker", "something I can re-open", "live view of [data]", or wants to turn a one-off connector result into a refreshable view. Also trigger when the user asks to "rebuild as artifact", "make this persistent", or shows frustration that a previously-built artifact silently shows no data — the failure modes this skill prevents are the same ones causing that frustration. Covers response unwrapping (MCP envelopes vary by tool), Zapier output-filter quirks, quota-aware error handling, per-query localStorage caching, AI sections on-demand with history, skeleton loading, and the process discipline that separates working artifacts from artifacts that fail silently.
---

# Live Artifact Builder

A Live Artifact is a persisted HTML page created via `mcp__cowork__create_artifact` that opens in the Cowork sidebar, survives across sessions, and pulls fresh data from MCP connectors each time it loads. Done well, it transforms a one-off answer into a tool the user keeps coming back to. Done poorly, it shows "Brak danych" / "Loading..." / empty charts and the user loses trust fast.

This skill captures patterns learned from real failures. Every pattern here exists because skipping it produced a real bug.

## When this skill should trigger

Trigger when the user wants something they can re-open and the data changes over time:
- "dashboard" / "tracker" / "status page" / "live view"
- "something I can check each morning"
- "make this refresh automatically"
- "rebuild as an artifact"
- Any time you're about to call `mcp__cowork__create_artifact`

Do NOT use this skill when:
- The user asked a one-off question — answer in chat
- The output is a document/file the user wants to save (use docx/pdf/pptx skills)
- The data is static and won't change

## The path that actually works

Follow this order. Skipping steps produces silent failures.

### Step 1 — Probe before you build

Before writing artifact HTML, **call every MCP tool you plan to use in chat first**. Look at the actual response shape. Note:

- Field names. Often inconsistent even within one connector — e.g., Zapier's YouTube reports return `watch_time` from one report type and `watchTimeMinutes` from another for the same underlying metric.
- Whether the response is wrapped (`{content: [{text: '...'}]}`) or direct.
- What errors look like — does the tool throw, or return an envelope like `{isError: true, error: "..."}`?
- Whether the connector has an `output` parameter that filters/renames fields (Zapier does — see below).

Build your parser around what you observed, not what you assume. The system prompt warns about this explicitly: "MCP wrappers often rename parameters and reshape output relative to the underlying API." Listen to it.

### Step 2 — Build minimum viable first

Write the smallest possible version: one tool call, render the raw response somewhere visible (a `<pre>` works). Make sure that loads correctly in the artifact context. Then add features one at a time. Each feature is a new point of failure.

### Step 3 — Verify before reporting "fixed"

Before telling the user "I fixed X", check that X actually works. You can't see the running artifact from the chat side, so either:
- Re-call the underlying tool in chat with the same parameters and confirm it returns expected data
- Or tell the user explicitly: "This should work but I can't verify from my side — reload and let me know what you see."

Don't write "naprawione" / "fixed" without one of those.

### Step 4 — Stay in scope

Every feature the user didn't ask for is a new point of failure that the user will report as broken. Build what they asked for. Add value-adds only when they explicitly ask.

## Critical code patterns

These are the patterns you should drop into every live artifact that fetches MCP data. Don't reinvent them.

### Pattern A — Defensive response unwrap

`window.cowork.callMcpTool()` return shape varies. Sometimes it's the parsed JSON directly. Sometimes it's an MCP envelope. Sometimes it's a JSON string. Sometimes it's wrapped in `{result: ...}` or `{data: ...}`. Use this:

```js
function unwrap(res) {
  let data = res;
  for (let i = 0; i < 6; i++) {
    if (data == null) return null;
    if (typeof data === 'string') {
      const t = data.trim();
      if (t.startsWith('{') || t.startsWith('[')) {
        try { data = JSON.parse(t); continue; } catch(e) { return data; }
      }
      return data;
    }
    if (Array.isArray(data)) return data;
    if (typeof data === 'object') {
      // MCP envelope: {content: [{type:'text', text:'...'}]}
      if (Array.isArray(data.content) && data.content.length) {
        const c0 = data.content[0];
        if (c0 && typeof c0.text === 'string') { data = c0.text; continue; }
        if (c0 && typeof c0.json !== 'undefined') { data = c0.json; continue; }
      }
      // Tool-level error envelope (don't unwrap past this — caller handles)
      if (data.isError !== undefined || data.error !== undefined || data.results !== undefined) return data;
      if (data.result !== undefined) { data = data.result; continue; }
      if (data.data !== undefined) { data = data.data; continue; }
      return data;
    }
    return data;
  }
  return data;
}
```

### Pattern B — Field name normalization

Same field, different names across reports. Always normalize via a `pick`/`norm` pair:

```js
function pick(row, names) {
  if (!row || typeof row !== 'object') return undefined;
  for (const n of names) { if (row[n] !== undefined && row[n] !== null) return row[n]; }
  return undefined;
}

function normRow(r) {
  return {
    title: pick(r, ['title','video_title','videoTitle','name']),
    views: Number(pick(r, ['views','view_count'])) || 0,
    watchMinutes: Number(pick(r, ['estimatedMinutesWatched','watchTime','watch_time','watchTimeMinutes'])) || 0,
    // ... extend as needed
  };
}
```

### Pattern C — askClaude returns objects, not strings

`window.cowork.askClaude()` does **not** reliably return a string. Could be `{text}`, `{content: [...]}`, `{response}`, `{messages: [...]}`, an array of strings, or a plain string. Always coerce:

```js
function asString(x) {
  if (x == null) return '';
  if (typeof x === 'string') return x;
  if (Array.isArray(x)) return x.map(asString).join('\n');
  if (typeof x === 'object') {
    if (typeof x.text === 'string') return x.text;
    if (typeof x.response === 'string') return x.response;
    if (typeof x.output === 'string') return x.output;
    if (typeof x.content === 'string') return x.content;
    if (Array.isArray(x.content)) {
      const parts = x.content.map(c => typeof c === 'string' ? c : (c && (c.text || c.content)) || '').filter(Boolean);
      if (parts.length) return parts.join('\n');
    }
    if (Array.isArray(x.messages)) return x.messages.map(m => asString(m && (m.content || m.text))).join('\n');
    try { return JSON.stringify(x); } catch(e) { return String(x); }
  }
  return String(x);
}

async function askClaudeText(prompt, data) {
  const raw = await window.cowork.askClaude(prompt, Array.isArray(data) ? data : [data]);
  return asString(raw).trim();
}
```

If you skip this you'll render `[object Object]` in production.

### Pattern D — Loud error handling

Never use `.catch(e => ({results: [], error: e}))` followed by a silent empty render. The user sees "no data" with no idea what's wrong. Use `Promise.allSettled` + classifier + visible banner:

```js
function classifyError(err, rawData) {
  const msg = String((err && err.message) || err || '');
  const combined = (msg + ' ' + JSON.stringify(rawData || '')).toLowerCase();
  if (combined.includes('insufficient tasks') || combined.includes('402') || combined.includes('payment required'))
    return { kind: 'quota', message: 'Connector account is out of monthly tasks/quota.' };
  if (combined.includes('401') || combined.includes('unauthorized') || combined.includes('needs_auth'))
    return { kind: 'auth', message: 'Connector needs re-authorization.' };
  if (combined.includes('rate limit') || combined.includes('429'))
    return { kind: 'rate', message: 'Rate limit — too many requests.' };
  if (combined.includes('network') || combined.includes('fetch') || combined.includes('timeout'))
    return { kind: 'network', message: 'Network problem reaching the connector.' };
  return { kind: 'unknown', message: msg || 'Empty response from the connector.' };
}
```

And in your fetch flow:

```js
const [a, b, c] = await Promise.allSettled([call1(), call2(), call3()]);
const errors = [a, b, c].filter(r => r.status === 'rejected').map(r => r.reason);
if (errors.length) {
  const cls = classifyError(errors[0]);
  showBanner('err', `<strong>${cls.kind === 'quota' ? 'Out of quota' : 'Error'}:</strong> ${cls.message}`);
  // Try to fall back to cached data even if expired
}
```

Also: when calling a tool, parse the response and check for tool-level error envelopes BEFORE treating results as success:

```js
const data = unwrap(raw);
if (data && (data.isError === true || data.error)) {
  const err = new Error(typeof data.error === 'string' ? data.error : JSON.stringify(data.error));
  err.envelope = data;
  throw err;
}
```

### Pattern E — Connector `output` parameter is a filter, not a description

Some MCP servers (Zapier in particular) auto-generate a filter from the `output` parameter that **renames or drops fields**. Generic descriptions in another language or vague wording will silently destroy your data shape.

```js
// BAD — generic, Zapier drops fields it can't map
output: "Dashboard data with metrics"

// GOOD — explicit English schema with exact field names you want back
output: "For each row: trafficSource (e.g. SUBSCRIBER, RELATED_VIDEO, YT_SEARCH), views, watchTimeMinutes"
```

Treat `output` as a **schema declaration**, not a friendly hint. Always English, always name the fields you expect.

### Pattern F — Per-query localStorage cache

Every connector call costs something. Cache aggressively:

```js
const CACHE_TTL_MS = 1000 * 60 * 60 * 24; // 24h — tune to your data freshness needs

function cacheKey(params) { return 'artifact_cache_' + JSON.stringify(params); }

function getCached(params) {
  try {
    const raw = localStorage.getItem(cacheKey(params));
    if (!raw) return null;
    const obj = JSON.parse(raw);
    if (Date.now() - new Date(obj.savedAt).getTime() > CACHE_TTL_MS) return null;
    return obj;
  } catch(e) { return null; }
}

function setCached(params, data) {
  try { localStorage.setItem(cacheKey(params), JSON.stringify({ ...data, savedAt: new Date().toISOString() })); } catch(e) {}
}
```

Always show the user the cache state ("Cache: 5 min ago" / "Cache: 3 h ago") so they know freshness. Provide a manual refresh button that forces a fresh fetch. On quota errors, fall back to **stale** cache (no TTL check) so the artifact still shows something.

### Pattern G — AI sections on demand with history

Never auto-run AI generation on every artifact load. Each `askClaude` call uses user credits. And insights/summaries don't change as often as raw data.

For each AI section:
1. **Button** to generate (idle by default)
2. **History dropdown** showing last 10 generations (timestamp + params)
3. **Meta line** under the title: "Last generated: [time] for [params]"
4. **localStorage** array per section, capped at 10 entries

```js
function getHistory(key) { try { return JSON.parse(localStorage.getItem('ai_hist_'+key) || '[]'); } catch(e) { return []; } }
function saveHistory(key, entry) {
  const arr = getHistory(key);
  arr.unshift(entry); // entry = { ts, params, html }
  while (arr.length > 10) arr.pop();
  localStorage.setItem('ai_hist_'+key, JSON.stringify(arr));
}
```

On page load, render the latest history entry without re-calling AI. User clicks "Generate" only when they want fresh output.

### Pattern H — Skeleton loading everywhere

When user triggers a reload (parameter switch, refresh):
1. Disable all relevant controls immediately
2. Destroy old chart instances
3. Replace data sections with skeleton placeholders
4. Show a loading pill in the header
5. Re-enable controls when done

```js
function showLoading() {
  document.querySelectorAll('.period-btn').forEach(b => b.disabled = true);
  document.getElementById('kpis').innerHTML = '<div class="skel"></div>'.repeat(4);
  if (chartInstance) { chartInstance.destroy(); chartInstance = null; }
  // etc
}
```

NEVER let stale data linger while new data loads. Users will trust the wrong numbers.

### Pattern I — Context-bound AI prompts

When the artifact shows data for a specific window or filter, embed that context explicitly in any AI prompt — otherwise the model produces generic advice instead of period-specific insights.

```js
// BAD — model gives generic channel advice
"Write insights about this YouTube channel based on the data"

// GOOD — model produces period-specific analysis
`These data are from the LAST 7 DAYS (${start} to ${end}). Use phrases like
"this week", "in the analyzed period". Do NOT give generic channel advice.`
```

Same applies to filter dimensions, persona context, language preference, etc. Be explicit, repeat the constraint, give a positive example of the phrasing you want.

## Reference files

- `references/zapier-and-connector-quirks.md` — quota/auth/output-filter behavior for common connectors
- `references/full-error-banner.md` — complete error-banner UX with all four error classes
- `scripts/starter-artifact.html` — minimal working starter you can adapt

## Pre-flight checklist before calling `create_artifact`

Run through this every time. It's faster than debugging.

1. ☐ Probed every MCP tool in chat first; know exact response shape
2. ☐ `unwrap`, `asString`, `pick`/`normRow` in your script
3. ☐ `output` parameters (for Zapier-like tools) name exact fields in English
4. ☐ Every MCP call wrapped in `Promise.allSettled` or try/catch with `classifyError`
5. ☐ Status banner shows specific error class + action link, never silent empty state
6. ☐ Tool-level error envelopes (`isError`, `error`) detected and re-thrown
7. ☐ localStorage cache per unique query + manual refresh button + age indicator
8. ☐ Stale cache fallback when fresh fetch fails
9. ☐ AI sections behind buttons with localStorage history
10. ☐ Skeleton loaders for every data section; controls disabled during load
11. ☐ AI prompts embed the active filter context explicitly
12. ☐ Only sections the user asked for — no "bonus" features

## Anti-patterns (don't do these)

- **`.catch(() => ({}))`** — silent failure. Always classify and surface.
- **Auto-running AI on every load** — drains user credits, content rarely changes that fast.
- **Generic `output` parameter for Zapier-like tools** — drops your fields.
- **Adding sections the user didn't ask for** — every one is a future "X is broken" report.
- **Reporting "fixed" without verification** — the user will check, find it isn't, lose trust.
- **Leaving stale data on screen during reload** — users will read the wrong numbers.
- **Assuming chat-call response shape == artifact-call response shape** — they differ.
- **Skipping the probe step** — every minute saved here costs 30 minutes of debugging.

## The mental model

You're not writing a "page that shows data". You're writing a **resilient front-end to a flaky-by-default API surface**. The connector might be out of quota. The tool might rename your fields. The wrapper might add envelope layers. The user might reload three times. Your artifact has to keep being useful through all of that.

Build like you expect everything to fail at some point — because in production it will.
