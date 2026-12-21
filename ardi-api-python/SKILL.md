---
name: ardi-python-api
description: Use the `ardiapi` Python module to connect to an ARDI server, subscribe to live data, read historical data (as pandas DataFrames) and run AQL (ARDI Query Language) queries. Use when writing or debugging Python that reads from ARDI, including client scripts, reports, and drivers that need to read ARDI values back (e.g. Session/AddChannel/AQLQuery/History code).
---

# Reading ARDI Data from Python (`ardiapi`)

Sources (fetch these if something here seems incomplete or out of date):
- Python examples index: https://ardi.com.au/docs/pyapi:examples
  - https://ardi.com.au/docs/pyapi:connecting_to_an_ardi_server
  - https://ardi.com.au/docs/pyapi:reading_live_data
  - https://ardi.com.au/docs/pyapi:querying_ardi_data
  - https://ardi.com.au/docs/pyapi:reading_historical_data
- Module source: https://github.com/OptrixARDI/ardiapi (a copy may be in the workspace as `ardiapi.py`. **Where it disagrees with the docs, the code is right.**)
- AQL: https://ardi.com.au/docs/aql:welcome, https://ardi.com.au/docs/aql:example_queries, https://ardi.com.au/docs/aql:fgethistory

Dependencies `ardiapi.py` imports: `requests`, `xmltodict`, `pandas`, `numpy`, `python-dateutil`, `pytz`.

| Task | Object | Key calls |
|---|---|---|
| Connect | `ardiapi.Server` | `Server(host, site='default', port=None, secure=True)`, `.Connect()` |
| Live data | `ardiapi.Session` | `AddChannel` / `AddChannelList` / `AddChannels`, `Callback`, `Start` (**blocks**), `Stop` |
| One-off query | `ardiapi.AQLQuery` | `.Execute(aql)` returns the parsed JSON dict |
| History | `ardiapi.AQLQuery` | `.History(aql, samples, start, end)` returns an `AQLHistResponse` (`.data` is a DataFrame) |

---

## 1. Connecting

```python
import sys
import ardiapi

server = ardiapi.Server("demo.optrix.com.au", "default", secure=True)

try:
    connected = server.Connect()
except Exception:
    connected = False

if not connected:
    print("Unable to Connect to ARDI Server")
    sys.exit(-1)
```

- `Connect()` returns `True` or `False`. It can also **raise** (for example, a `requests` exception when the host can't be reached over HTTP), so wrap it in `try`.
- With `secure=True` (the default), it tries HTTPS first and falls back to HTTP. With `secure=False`, it uses HTTP only.
- The `srv` argument is the host, optionally with a port. It also accepts `host/s/<site>`, and then takes the site from the path. **It does not handle a URL scheme.** `"http://localhost/s/empty"` will not parse. Strip the scheme first:

  ```python
  url = "http://localhost/s/empty"            # e.g. from driver config
  secure = url.lower().startswith("https://")
  server = ardiapi.Server(url.split("://", 1)[-1].rstrip("/"), secure=secure)
  ```
- After it connects, `server.timezone` holds the server's timezone (pytz). `server.ToUTC(dt)` and `server.ToLocal(dt)` convert naive datetimes between server-local time and UTC. `server.Endpoint()` returns the base URL, `http(s)://host:port/s/site`.

---

## 2. Subscribing to Live Data

```python
sess = ardiapi.Session(server)
spd = sess.AddChannel("Baking Conveyor", "Speed - Conveyor")

def DataUpdates(updated):          # updated = list of Channel objects that changed
    if spd in updated:
        print("Conveyor Speed: " + spd.AsText())

sess.Callback(DataUpdates)
sess.Start()                       # BLOCKS: long-polls and calls DataUpdates on every change
```

### Adding channels

| Method | Input | Notes |
|---|---|---|
| `AddChannel(asset, prop)` | Asset name, property name | Runs `'asset' ASSET 'prop' PROPERTY VALUES` and keeps the **first** point. Returns `None` if nothing matched. |
| `AddChannelList(["Asset.Property", ...])` | List of `Asset.Property` strings | Resolves them all in one call (`/api/lookuppoints`). Returns a list of channels. **Use this for complex/multi-value properties**, e.g. `"Big Rig.Position[latitude]"`. A channel with an empty `.code` was not resolved. |
| `AddChannels(aql)` | An AQL query that returns points | Every point the query returns becomes a channel, e.g. `"'Pump' OFTYPE 'Temperature' PROPERTY VALUES"`. |

Add all channels **before** you call `Start()`. Channels added later are not subscribed.

### Channel values
- `ch.AsText()` returns `str(value)`. `ch.AsFloat()` returns `float(value)` and raises if the value isn't numeric. `ch.value` is the raw value. `ch.name` is `"Asset Property"`. `ch.properties` may hold `min`, `max` and `units`.
- Values from `AddChannelList` start at `0` until the first update arrives. Check `updated` before you trust a value.
- To compare against `updated`, use `in` or `is` on the channel object.

### Threading and stopping
- `Start()` does not return until `Stop()` is called. To keep working while you subscribe (for example in a driver or GUI), run it in a separate thread:

  ```python
  import threading
  t = threading.Thread(target=sess.Start, daemon=True)
  t.start()
  ...
  sess.Stop()        # sets a cancel flag; the loop exits once the current long-poll returns
  ```
- The callback runs **on the subscription thread**. Protect shared state with a `threading.Lock`, and keep the callback fast.
- If the subscription fails, it retries every 5 s on its own. You don't need reconnect logic for live data. The initial `Connect()` and `AddChannel*` calls are plain HTTP, though, and they can fail or raise.

---

## 3. One-off AQL Queries

```python
query = ardiapi.AQLQuery(server)          # or server.StartQuery()
data = query.Execute("'Shearer' ASSET 'Closest Support' PROPERTY VALUES")

for r in data['results'][0]['value']:
    print(r['name'] + " " + r['propname'] + " = " + str(r['value']))
```

The response is a dict. `data['results']` is a list with one item for each value left on the AQL stack. Each item has a `type` (e.g. `'pointlist'`) and a `value` list. Each point dict includes `name`, `propname`, `value` and `type` (`MEASUREMENT`/`STATUS`/`TEXT`/`LOOKUP`/`ENUM`). For measurements it also includes `units`, `min` and `max`. Errors, if any, are in `data['errors']`.

---

## 4. Reading Historical Data

```python
import datetime

query = ardiapi.AQLQuery(server)
end = datetime.datetime.utcnow()
start = end - datetime.timedelta(hours=24)

response = query.History("'Pump 1' ASSET 'Temperature' PROPERTY VALUES",
                         samples=1000, start=start, end=end)
df = response.data                 # pandas DataFrame, indexed by time
print(df)
```

Actual signature: `History(query, samples=1000, start=None, end=None, seconds=3600, mode="interp")`.
- **Pass `start` and `end` together**, as naive **UTC** datetimes. If `start` is `None`, it uses the last `seconds` seconds and ignores `end`. Example: `query.History(aql, 500, seconds=3600)`.
- `samples` is the approximate number of rows the server spreads across the range (it sends `grain = -samples`).
- 'mode can be 'interp' (interpolated, the default), 'raw','min' or 'max'. Avoid 'raw' where possible as some data-sources can provide extremely detailed sub-second data.

  ```python
  req = query.StartHistoryRequest(aql, start, end)
  req.samples = 1000          # or req.span = 60  -> one sample every 60 s
  req.Raw()                   # or .Min() / .Max() / .Interpolated()
  response = query.GetHistory(req, md=True)   # md=False returns just the DataFrame
  ```
  You can also use `SetRange(start, end, chunks=N)` to split long ranges into N-hour requests.
- If the query doesn't contain `GETHISTORY`, `History()` appends `{} GETHISTORY`. If it already does, the query is left as it is. Either way, **every `{`** in the query is replaced with the generated `start`/`end`/`grain`/`method` options, so:
  - `"... PROPERTY VALUES"` and `"... PROPERTY POINTS {} GETHISTORY"` both work.
  - A **non-empty** map such as `{ "range": "today" } GETHISTORY` breaks without adding a leading comma. 
  - Any other `{` in the query (e.g. a `GETTABLE` map) is replaced as well, which corrupts it.
- Columns are named `"<Asset> <Property>"`, e.g. `Pump 1 Temperature`. Complex properties add the sub-value, e.g. `Truck 1 GPS Latitude`.
- Metadata: `response.GetColumnData(col)` returns the point dict (units, min/max, and so on). `response.GetColumnText(col, val)` maps enum or status values to text. `response.GetColumnColour(col, val)` returns the colour. `response.errors` lists any errors.

---

## 5. AQL Quick Reference

AQL is **stack-based**. Parameters come *before* the command that uses them. Each command consumes items from the stack and pushes its result back. Whatever is left on the stack is returned, one entry in `results` for each item. Strings are single-quoted. `(...)` is a list. `{...}` is a JSON-style options map.

Common commands:

| Command | Purpose |
|---|---|
| `ASSET` | Find asset(s) by name or ID. Short form: `A('name')` |
| `PROPERTY` | Choose property(s) by name. Short form: `P('name')` |
| `VALUES` | Points for asset + property (the usual way to get "the value") |
| `POINTS` | Points for the property selection (used before `GETHISTORY`) |
| `ALLPROPS` / `ALLPOINTS` | All properties / all point values of an asset |
| `RELATIONSHIP` + `RELATED` | Follow a relationship: `'down'`/`'up'` (direct), `'ddown'`/`'dup'` (deep) |
| `DVALUES` / `UVALUES` | Values for a property, searching downstream / upstream |
| `OFTYPE` | All assets of a type |
| `INSIDE` | Assets located inside an asset |
| `GETHISTORY` | History for a point list (options map: `start`, `end`, `range`, `grain`, `type`=`interp`/`raw`/`continue`, `tz`) |
| `MEDIA` + `FILTERMAP` | Media attached to an asset, filtered by name |
| `GETTABLE` | Rows from a table connected to an asset |

Common queries (with `'Pump 1'`, `'Temperature'` and so on as placeholders):

```text
'Pump 1' ASSET 'Temperature' PROPERTY VALUES                # one value
'Pump 1' ASSET ('Temperature','Status') PROPERTY POINTS     # several properties
'Pump 1' ASSET ALLPROPS                                     # what properties exist?
'Pump 1' ASSET ALLPOINTS                                    # every current value
'Pump' OFTYPE 'Temperature' PROPERTY VALUES                 # a property across all assets of a type
'Pump 1' ASSET 'Electrical' RELATIONSHIP 'down' RELATED     # assets directly downstream
'Line 1' ASSET INSIDE                                       # assets located inside Line 1
('Pump 1','Pump 2') ASSET 'Temperature' PROPERTY POINTS { "range": "today" } GETHISTORY
A('TE101') P('Temperature') POINTS { "start": "2020-01-01 00:00:00", "end": "2020-01-02 00:00:00" } GETHISTORY
'Pump 1' ASSET MEDIA 'name' '*isolation*' FILTERMAP         # media whose name contains 'isolation'
'Pump 1' ASSET { "Table": "Maintenance" } GETTABLE          # rows from a connected table
```

- From Python, send `GETHISTORY` queries with their own non-empty options map to `Execute()`, not to `History()` (see §4). `Execute()` returns the raw per-point history rather than a DataFrame.
- `GETHISTORY` times are UTC strings in the form `'YYYY-MM-DD hh:mm:ss'`. `grain` > 0 means seconds between samples, and `grain` < 0 means a sample count (default `-100`). `range` takes text such as `'30 minutes'` or `'24 hours'`, and is ignored when `start` or `end` is set.
- `Session.AddChannels(aql)` accepts any of the value-returning queries above, so you can subscribe to the results of a query.
- Full function list: https://ardi.com.au/docs/aql:aql_reference_-_alphabetical

---

## 6. Gotchas Checklist

- [ ] Strip `http://` / `https://` before you pass a host to `ardiapi.Server`. Set `secure` to match the scheme.
- [ ] Wrap `Connect()` in `try`, and check that it returns `True`.
- [ ] Check `AddChannel` for `None`, and check `AddChannelList` results for an empty `.code`. Either means the point was not found.
- [ ] Use `AddChannelList(["Asset.Prop[sub]"])` for sub-values like `[latitude]` / `[longitude]`.
- [ ] Add every channel before `Start()`. `Start()` blocks, so put it on its own thread if anything else needs to run.
- [ ] Lock shared state that the callback touches. Call `Stop()` on shutdown.
- [ ] Pass naive UTC datetimes to `History()`. Provide both `start` and `end`. Leave `GETHISTORY` out of the query, or use it with an empty `{}`, never with your own options.
