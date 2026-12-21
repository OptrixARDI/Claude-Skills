---
name: ardi-javascript-api
description: Use ARDI's browser JavaScript API (`hmitt.js` / `HMITTPanel`) to subscribe to live data, and the AQL table endpoint (`/aql/api/table`) to read historical data, from an ARDI server. Use when writing or debugging JavaScript/HTML/SVG that displays ARDI values, including web pages, dashboards, SVG HMIs and anything that calls `Sub`/`Connect`/`GetValue` or fetches ARDI history with AQL `GETHISTORY`.
---

# Reading ARDI Data from JavaScript

Sources (fetch these if something here seems incomplete or out of date):
- JS API docs: https://ardi.com.au/docs/jsapi:welcome
  - https://ardi.com.au/docs/jsapi:hmittpanel, https://ardi.com.au/docs/jsapi:sub, https://ardi.com.au/docs/jsapi:connect, https://ardi.com.au/docs/jsapi:usessl, https://ardi.com.au/docs/jsapi:getvalue, https://ardi.com.au/docs/jsapi:a_simple_example
- Library source: `https://<your-ardi-server>/plugins/optrix/hmitt.js` (e.g. https://demo.optrix.com.au/plugins/optrix/hmitt.js). **Where it disagrees with the docs, the code is right.**
- Historical/tabular data: https://ardi.com.au/docs/analyst:aql_tabular_data
- AQL: https://ardi.com.au/docs/aql:welcome, https://ardi.com.au/docs/aql:example_queries, https://ardi.com.au/docs/aql:fgethistory

| Task | How | Key calls |
|---|---|---|
| Include the library | `<script>` tag from the ARDI server | `/plugins/optrix/hmitt.js` (+ optional `hmitt.css`) |
| Live data | `HMITTPanel` | `Sub(point, cb, discrete)`, `UseSSL()`, `Connect(server)`, `GetValue(point, dflt)` |
| History | HTTP `fetch` | `POST <server>/aql/api/table` with `query=<AQL ... GETHISTORY>&format=json` |
| Name → code lookup | HTTP `fetch` | `POST <server>/api/lookuppoints` with `points=A.P;B.Q&format=json` |

`hmitt.js` is for **live and momentary data only**. For data over time, query the AQL table endpoint directly (§4).

---

## 1. Including the Library

```html
<script src="https://myardiserver/plugins/optrix/hmitt.js"></script>
<!-- Optional: only needed for visual elements such as the time-travel UI -->
<link rel="stylesheet" href="https://myardiserver/plugins/optrix/hmitt.css"/>
```

- Load it **from your own ARDI server**, so the library version matches the server.
- Basic live data (`Sub` / `Connect` / `GetValue`) needs only browser built-ins (`fetch`, `URLSearchParams`).
- `InteractiveControls()` and the history-playback features also need **jQuery**, **moment.js**, the `timeselector` jQuery plugin and Font Awesome. Don't call them unless those are loaded.
- It is a browser script, not an ES module or npm package. It relies on `document`, `window` and `performance`, and won't run as-is under Node.

---

## 2. Subscribing to Live Data

```javascript
var connection = new HMITTPanel();

connection.Sub("Paint Line.Speed - Actual", function (v) {
    document.querySelector('#display').innerHTML = parseFloat(v).toFixed(2) + " m/min";
});

connection.UseSSL();                      // optional - see below
connection.Connect("demo.optrix.com.au/s/pl");
```

**Order matters:** call every `Sub` first, then `UseSSL` (optional), then `Connect`.

### `Connect(server)`
- `server` is the host plus the site path, **without a scheme**: `"myardiserver/s/default"`, not `"https://myardiserver/s/default"`.
- The protocol comes from the **page** (`document.location.protocol`). `file:` pages use `https:`. If the page is `https:`, SSL/indirect mode is switched on automatically.
- It's `async`. It looks up all `Sub` names in one request, then subscribes. Nothing has arrived yet when it returns.
- By default it also calls `OnlyWhenFocused()`, so the feed **pauses while the tab is hidden** and reconnects when it's visible again. Pass `Connect(server, true)` to keep the feed running in the background.

### `UseSSL()`
Sends live data through the ARDI web server over HTTPS (`/data/livedata?...`), instead of connecting straight to the data port over plain HTTP (port 8079 by default). Use it whenever the page is served over HTTPS or the data port isn't reachable from the browser. The library turns it on anyway for `https:` pages.

### `Sub(point, callback, discrete = false)`
- `point` is `"Asset Name.Property Name"`. Sub-values of complex properties use brackets, e.g. `"Big Rig.Position[latitude]"`. These names go to `/api/lookuppoints`, the same as Python's `AddChannelList`.
- `callback(v)` is called with **one argument, the new value**. It's the raw value from the server, **usually a string**, so convert it: `parseFloat(v)`.
- **Animation:** by default, measurement (analogue) values are **interpolated** smoothly over about 1 s (20 steps at 50 ms). The callback runs on every step, not just once per real update. Pass `discrete = true` to get exactly one call per real update. Use this for text and status values, values you log or compare, or anywhere in-between values would mislead.
- A name that doesn't resolve is **silently dropped**. There's no error and the callback is never called. If a callback never fires, check the spelling of the asset and property (§5 shows how to check).
- Values only update about **once a second** (the update long-poll interval).

### `GetValue(point, default = null)`
Returns the latest raw (non-animated) value for a point, or `default` if nothing has arrived yet. Call it **inside a `Sub` callback** to combine several points:

```javascript
connection.Sub("Tank 1.Level", function (v) {
    var cap = parseFloat(connection.GetValue("Tank 1.Capacity", 0));
    document.querySelector('#pct').textContent = cap ? (100 * parseFloat(v) / cap).toFixed(1) + "%" : "--";
}, true);
connection.Sub("Tank 1.Capacity", function () {}, true);   // GetValue only knows points that were Sub'd
connection.Connect("myardiserver/s/default");
```

A point must be subscribed (`Sub`) before `GetValue` can return it.

### Other callbacks and controls
| Member | Meaning |
|---|---|
| `connection.OnConnected(fn)` | `fn()` runs once, when the first data arrives. |
| `connection.UpdateCycleComplete = fn` | `fn()` runs after each batch of updates has been delivered. Good for redrawing once per batch rather than once per point. |
| `connection.Pause()` / `connection.Resume()` | Stop and restart the live feed. |
| `connection.Close()` | Unsubscribe and stop the timers. Use it on page teardown. |
| `connection.OnlyWhenFocused()` | Pause while hidden. Already called by `Connect` unless you pass `background = true`. |
| `connection.InteractiveControls(selector)` | Adds a time-travel / playback UI. HTML only, **not SVG**. Needs jQuery, moment.js and timeselector. |

### Reconnection
Reconnection is automatic. Failed or lapsed subscriptions are retried (every 1–5 s), so you don't need your own reconnect logic. A server that is out of licensed users shows a browser `alert("Too Many Users")`.

### Library quirks (from `hmitt.js`)
- `HMITTPanel()` also assigns a **global `Panel`**. Two panels on one page share that global, so use **one `HMITTPanel` per page**.
- `OnConnected(fn)` (method) and `onConnected` (lower-case property) are **different callbacks**. The property also fires when the connect request *fails*. Use the method.
- `ResetSubscription()` references an undeclared variable. Don't use it. Use `Pause()` and then `Resume()` instead.

---

## 3. Doing It Without `hmitt.js` (Name Lookup)

To turn names into point codes yourself, for example to check names, or to read units, min and max:

```javascript
const base = "https://myardiserver/s/default";

const res = await fetch(base + "/api/lookuppoints", {
    method: "POST",
    headers: { "Content-Type": "application/x-www-form-urlencoded" },
    body: new URLSearchParams({ format: "json", points: ["Paint Line.Speed - Actual", "Big Rig.Position[latitude]"].join(";") })
});
const points = await res.json();
// [{"name":"Paint Line.Speed - Actual","asset":"Paint Line","assetid":5,"property":"Speed - Actual",
//   "propertyid":26,"type":"MEASUREMENT","min":"0","max":"80","units":"m/min","decimals":"1",
//   "code":"5:26:measurement"}]
```

- Names are separated with `;`. **Unresolved names are simply missing** from the result, so compare `name` against what you asked for.
- Numbers such as `min`, `max` and `decimals` come back as **strings**.

---

## 4. Reading Historical Data (AQL Table Endpoint)

```javascript
const base = "https://myardiserver/s/default";      // same host+site as Connect(), plus a scheme

async function getHistory(aql) {
    const res = await fetch(base + "/aql/api/table", {
        method: "POST",
        headers: { "Content-Type": "application/x-www-form-urlencoded" },
        body: new URLSearchParams({ query: aql, format: "json" })
    });
    const t = await res.json();
    if (t.failures && t.failures.length) console.warn("ARDI:", t.failures);
    return t;
}

const t = await getHistory(
    `'Pump 1' ASSET ('Temperature','Speed') PROPERTY VALUES ` +
    `{"start": "2026-12-01 00:00:00", "end": "2026-12-02 00:00:00", "grain": -500} GETHISTORY`);

// t.columns -> ["Time", "Pump 1 Temperature", "Pump 1 Speed"]
// t.data    -> [["2026-12-01 00:00:00", "41.2", "1450"], ...]
const rows = t.data.map(r => ({
    time: new Date(r[0].replace(" ", "T") + "Z"),    // timestamps are UTC
    values: r.slice(1).map(parseFloat)
}));
```

### Endpoint
`<server>/aql/api/table?query=<AQL>&format=<fmt>`. Use either GET with an `encodeURIComponent`'d query, or POST form-encoded as above. POST avoids URL-length limits.

| Param | Values |
|---|---|
| `query` | AQL text, normally ending in `GETHISTORY`. |
| `format` | `csv` (default), `json` or `html`. |
| `ids` | `1` names columns by point **code** (e.g. `5:26`) instead of `Asset Property`. hmitt.js uses this to map columns back to subscriptions. Note that the subscription code (`5:26:measurement`) only **starts with** the column name. |

### Response (`format=json`)
```json
{ "columns": ["Time", "Paint Line Speed - Actual"],
  "data": [["2026-12-21 23:08:58", "64.819933629776"], ["2026-12-21 23:18:58", "64.82"]],
  "failures": ["History iba Server Driver Not Available"] }
```
- `columns[0]` is always `Time`. The other columns are `"<Asset> <Property>"` (with a sub-value for complex properties) or codes if you passed `ids=1`.
- `data` is an array of rows. `row[0]` is a `"YYYY-MM-DD hh:mm:ss"` string in **UTC** (no `Z`). The values are **strings**. Parse them yourself.
- The table is aligned: there is a value for every column at every row. Analogue values are interpolated, and discrete values are filled forwards and backwards.
- Check `failures` (or `errors`) as well as the HTTP status. You can get data back **and** failures in the same response. With CSV or HTML output, errors are in the `X-ARDI-Failures` response header. Cross-origin pages can only read that header if the server exposes it.

### `GETHISTORY` options (the `{...}` map)
| Key | Default | Meaning |
|---|---|---|
| `start`, `end` | now − 1 day, now | `"YYYY-MM-DD hh:mm:ss"`, **UTC** |
| `range` | — | Text such as `"30 minutes"` or `"24 hours"`, ending now. Ignored if `start` or `end` is given. |
| `grain` | `-100` | `< 0`: about that many samples across the range. `> 0`: seconds between samples. |
| `type` | `interp` | `interp`, `raw`, or `continue` (interpolated, without the value before the range). Avoid `raw` over long ranges, because some sources hold sub-second data. |
| `tz` | `UTC` | Time zone for the range and the returned times. `"local"` uses the ARDI site's configured zone. |

- The map is **JSON**. Use straight double quotes. The curly quotes in the online example will fail.
- Build UTC strings from a JS `Date` like this: `d.toISOString().slice(0, 19).replace("T", " ")`.
- For live sub-second values, use §2. The table endpoint is for history.

---

## 5. AQL Quick Reference

AQL is **stack-based**. Parameters come *before* the command that uses them. Strings use single quotes, `(...)` is a list and `{...}` is a JSON options map. The same queries work from JS, Python or a browser URL. You can test any query at `<server>/aql/api/query?query=...`, which returns the raw JSON stack result.

| Command | Purpose |
|---|---|
| `ASSET` / `A('x')` | Find asset(s) by name or ID |
| `PROPERTY` / `P('x')` | Choose property(s) by name |
| `VALUES` | Points for asset + property |
| `POINTS` | Points for the property selection (used before `GETHISTORY`) |
| `CODEPOINTS` | Points from a list of point codes, e.g. `('5:26:measurement') CODEPOINTS` |
| `ALLPROPS` / `ALLPOINTS` | All properties / all current values of an asset |
| `OFTYPE` | All assets of a type |
| `RELATIONSHIP` + `RELATED` | Follow a relationship (`'down'`, `'up'`, `'ddown'`, `'dup'`) |
| `INSIDE` | Assets located inside an asset |
| `GETHISTORY` | History for a point list (see §4) |

```text
'Pump 1' ASSET 'Temperature' PROPERTY VALUES {"range": "24 hours"} GETHISTORY
('Pump 1','Pump 2') ASSET 'Temperature' PROPERTY POINTS {"start": "2026-12-01 00:00:00", "end": "2026-12-02 00:00:00", "grain": 60} GETHISTORY
'Pump' OFTYPE 'Temperature' PROPERTY VALUES {"range": "8 hours", "grain": -200} GETHISTORY
'Big Rig' ASSET 'Position' PROPERTY VALUES {"range": "1 hours"} GETHISTORY
('5:26:measurement') CODEPOINTS {"range": "30 minutes"} GETHISTORY
```

Full function list: https://ardi.com.au/docs/aql:aql_reference_-_alphabetical

---

## 6. Gotchas Checklist

- [ ] Load `hmitt.js` from **your** ARDI server. Use one `HMITTPanel` per page.
- [ ] Call `Sub` for every point **before** `Connect`. Call `UseSSL` before `Connect` too.
- [ ] `Connect("host/s/site")` takes **no scheme**. The `fetch` calls for history and lookup **do** need one.
- [ ] Values arrive as **strings**. Use `parseFloat`.
- [ ] Measurements are animated, so the callback runs many times per update. Pass `true` as `Sub`'s third argument for discrete or exact values.
- [ ] Names that don't resolve fail **silently**. Check them with `/api/lookuppoints`.
- [ ] Use `GetValue` inside a `Sub` callback, and only for points you've subscribed to.
- [ ] The feed pauses in background tabs unless you call `Connect(server, true)`.
- [ ] History: `/aql/api/table` + `format=json`. `row[0]` is a UTC string and the values are strings. Check `failures`.
- [ ] `GETHISTORY` `start`/`end` are UTC `"YYYY-MM-DD hh:mm:ss"`. The options map is strict JSON with straight quotes.
- [ ] Cross-origin pages (not served by the ARDI server) depend on the server's CORS settings. Host the page on the ARDI server if you can.
