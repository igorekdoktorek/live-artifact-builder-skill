# Full error banner UX

Drop-in pattern for a status banner that surfaces specific error classes with actionable copy.

## CSS

```css
.banner { border-radius: 12px; padding: 14px 18px; margin-bottom: 14px; font-size: 14px; line-height: 1.5; }
.banner.err { background: #fef2f2; border: 1px solid #fecaca; color: #991b1b; }
.banner.warn { background: #fffbeb; border: 1px solid #fde68a; color: #78350f; }
.banner.ok { background: #f0fdf4; border: 1px solid #bbf7d0; color: #166534; }
.banner .title { font-weight: 700; margin-bottom: 4px; }
.banner a { font-weight: 600; text-decoration: underline; }
.banner.err a { color: #b91c1c; }
```

## HTML placement

Put the banner div near the top of the artifact, between the title and the controls:

```html
<div id="statusBanner" style="display:none"></div>
```

## JS — classifier + banner

```js
function classifyError(err, rawData) {
  const msg = String((err && err.message) || err || '');
  const rawStr = JSON.stringify(rawData || '');
  const combined = (msg + ' ' + rawStr).toLowerCase();
  if (combined.includes('insufficient tasks') || combined.includes('402') || combined.includes('payment required'))
    return { kind: 'quota', message: 'Connector account is out of monthly tasks.' };
  if (combined.includes('401') || combined.includes('unauthorized') || combined.includes('needs_auth'))
    return { kind: 'auth', message: 'Connector needs re-authorization.' };
  if (combined.includes('rate limit') || combined.includes('429'))
    return { kind: 'rate', message: 'Rate limited — too many requests.' };
  if (combined.includes('network') || combined.includes('fetch') || combined.includes('timeout'))
    return { kind: 'network', message: 'Network problem reaching the connector.' };
  if (msg) return { kind: 'unknown', message: msg };
  return { kind: 'empty', message: 'Empty response from the connector.' };
}

function showStatusBanner(kind, html) {
  const el = document.getElementById('statusBanner');
  if (!kind) { el.style.display = 'none'; el.innerHTML = ''; return; }
  el.className = 'banner ' + (kind === 'ok' ? 'ok' : kind === 'warn' ? 'warn' : 'err');
  el.innerHTML = html;
  el.style.display = 'block';
}

function renderError(err) {
  const cls = classifyError(err, err && err.envelope);
  if (cls.kind === 'quota') {
    showStatusBanner('err', `
      <div class="title">Out of quota</div>
      <div>${cls.message} Each tool call consumes one task from your connector's monthly limit.</div>
      <div style="margin-top:8px"><strong>What to do:</strong></div>
      <ul style="margin:4px 0 0 18px;padding:0">
        <li>Check usage at <a href="https://mcp.zapier.com" target="_blank">mcp.zapier.com</a> (or your connector's dashboard)</li>
        <li>Upgrade plan or wait for the next billing cycle</li>
        <li>This artifact will show cached data in the meantime</li>
      </ul>`);
  } else if (cls.kind === 'auth') {
    showStatusBanner('err', `
      <div class="title">Reauthorization needed</div>
      <div>${cls.message} Open <a href="https://mcp.zapier.com" target="_blank">your connector dashboard</a> and refresh the connection.</div>`);
  } else if (cls.kind === 'rate') {
    showStatusBanner('warn', `
      <div class="title">Rate limited</div>
      <div>${cls.message} Wait ~60 seconds and click refresh.</div>`);
  } else if (cls.kind === 'network') {
    showStatusBanner('warn', `
      <div class="title">Network problem</div>
      <div>${cls.message} Check your connection and try again.</div>`);
  } else {
    showStatusBanner('err', `
      <div class="title">Error fetching data</div>
      <div>${cls.message}</div>
      <div style="margin-top:6px;font-size:12px">Expand "Debug" below to see the raw response.</div>`);
  }
}
```

## Fetch flow

```js
async function loadData() {
  showLoading();
  showStatusBanner(null); // clear

  const settled = await Promise.allSettled([
    callTool1(),
    callTool2(),
    callTool3()
  ]);

  hideLoading();

  const errors = settled.filter(r => r.status === 'rejected').map(r => r.reason);
  if (errors.length) {
    renderError(errors[0]);
    // Fall back to expired cache if available
    const stale = getStaleCache();
    if (stale) {
      renderAll(stale);
      showCachePill(`Showing cached data from ${stale.savedAt}`);
    } else {
      renderAll(emptyData());
    }
    return;
  }

  const data = combineResults(settled.map(r => r.value));
  saveCachedData(data);
  renderAll(data);

  showStatusBanner('ok', `<div class="title">Data refreshed</div>`);
  setTimeout(() => {
    const b = document.getElementById('statusBanner');
    if (b && b.classList.contains('banner')) showStatusBanner(null);
  }, 5000);
}
```

## Sanity check — empty success

Even on success, if ALL calls returned 0 rows, surface that loudly. Don't render empty charts with no explanation:

```js
if (!top.length && !traffic.length && !trend.length) {
  showStatusBanner('warn', `
    <div class="title">No data in response</div>
    <div>All reports returned 0 rows. Possible causes: no activity in this period,
    auth expired silently, or connector-side issue. Expand "Debug" below.</div>`);
}
```

## Debug panel — always include one

A collapsed `<details>` at the bottom of the artifact that exposes the raw response of the last call. Saves enormous debugging time:

```html
<details class="debug" id="debugBox">
  <summary>Debug — raw response / errors</summary>
  <pre id="debugOut">(no data yet)</pre>
</details>
```

```js
let lastDebug = {};
function setDebug(label, payload) {
  lastDebug[label] = payload;
  const el = document.getElementById('debugOut');
  if (el) el.textContent = JSON.stringify(lastDebug, (k,v) => v instanceof Error ? { message: v.message, stack: v.stack } : v, 2);
}
```

Call `setDebug('toolname', data)` after each tool response. If something looks wrong, you can ask the user to expand it and see the raw shape.
