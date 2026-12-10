---
name: ardi-python-driver
description: Build ARDI data-source drivers in Python. Covers LIVE drivers (polling current values into ARDI) and HISTORICAL drivers (answering time-range queries), plus the web UI folder they need. Enforces the ARDI Driver Guidelines for historical data. Use when asked to create, modify, review or debug an ARDI driver, a driverbase/histdriverbase script, or files under /opt/ardi/drivers.
---

# Creating ARDI Python Drivers

Sources (read these if anything here seems incomplete or out of date):
- Live: https://ardi.com.au/docs/ardisdk:creating_a_live_ardi_driver
- Historical: https://ardi.com.au/docs/ardisdk:creating_a_historical_ardi_driver
- Guidelines: https://ardi.com.au/docs/ardisdk:ardi_driver_guidelines
- UI: https://ardi.com.au/docs/ardisdk:creating_user_interfaces (child pages: `ardisdk:info_inc`, `ardisdk:configure-source_php`, `ardisdk:saveconfig-source_php`, `ardisdk:friendlyname_php`, `ardisdk:link_php`, `ardisdk:encode_php`, `ardisdk:decode_php`, `ardisdk:advanced_user_interfaces`, `ardisdk:large_addresses_and_files`). §1.2 summarises all of them, so you don't need to fetch them.

An ARDI driver is a Python script that the ARDI framework starts and calls back into. You write a **driver class** that has a fixed set of methods, plus a **factory class** that creates it. You hand the factory to the framework's base object. The framework handles scheduling, transport and talking to ARDI.

| | LIVE driver | HISTORICAL driver |
|---|---|---|
| Purpose | Push current values into ARDI | Answer time-range queries |
| Driver folder | `/opt/ardi/drivers/live/<name>/<name>.py` | `/opt/ardi/drivers/hist/<name>/<name>.py` |
| Base import | `from ardi.driver import driverbase, drivercore` | `from ardi.driver import histdriverbase` |
| Base object | `driverbase.ardidriver()` | `histdriverbase.historian()` |
| Work method | `Optimise()` + `Poll()` | `RunQuery(query)` |
| Output | `self.core.NewData(address, value)` | `query.AddLine(address, timestamp, value)`, then `return query.Finish()` |
| Guidelines apply | General good practice | **Mandatory** (see below) |


---

## 1. Shared Steps (both driver types)

### 1.1 Naming: everything must match
Choose a lowercase driver name such as `mysource`. You must use the same name for:
1. The driver folder: `/opt/ardi/drivers/<live|hist>/mysource/`
2. The script inside it: `mysource.py`
3. The web UI folder: `/opt/ardi/web/data/<live|historical>/mysource/`

If any of the three names differ, ARDI won't link the driver to its UI. The docs describe no separate registration step: the folder layout is how ARDI finds the driver. Restart the ARDI driver service after adding a driver if it does not show up.

WARNING: Ensure that you don't name the driver the same name as any of the required libraries, otherwise import problems will occur. For example, don't call your driver 'modbus.py' if you're planning on using the 'modbus' library.

### 1.2 Web UI (PHP)
Start from an existing driver's UI folder (for example `/opt/ardi/web/data/live/text`) and copy it to `/opt/ardi/web/data/<live|historical>/<name>/`. There are two UIs:

**Source configuration** (server, file, login and so on): builds the *source address*.
| File | Input variables | Must set | Role |
|---|---|---|---|
| `info.inc` | none | `$src[...]` | Driver details (name, address formats) |
| `configure-source.php` | `$currentaddress` (only if already configured) | outputs HTML rows | Form for configuring the data source |
| `saveconfig-source.php` | `$_REQUEST[<form field names>]` | `$savestring` | Turns the form values into one machine-readable **source address**, which reaches the driver's `SetAddress` |
| `friendlyname.php` | `$address` | `$friendlyname` | Turns the source address into a readable label |

**Point linking** (binds one ARDI asset property to one source point, such as a tag or column):
| File | Input variables | Must set | Role |
|---|---|---|---|
| `link.php` | `$address` (only if already linked) | outputs HTML rows | Form for picking the source point |
| `encode.php` | `$_REQUEST[<form field names>]` | `$internal` | Turns the link settings into a **point address**, which reaches the driver as `point.address` |
| `decode.php` | `$address` | `$results` | Turns a point address into a readable description |

None of these files are full pages. ARDI includes them inside its own page and form, so:
- The form files (`configure-source.php`, `link.php`) output **only `<tr>` table rows**, one `<tr><td><label>…</label></td><td>…control…</td></tr>` per setting. Don't add `<html>`, `<form>`, `<table>` or a submit button.
- The `name=` attribute of each control is the key that the matching save file reads from `$_REQUEST`.
- The other files only set their output variable. They must not echo anything.
- No PHP helper library is documented. Plain PHP (`isset`, `explode`, `count`, `implode`) is all the official examples use.
- Wrap echoed values in `htmlspecialchars()`, which the official samples leave out.

#### `info.inc`
```php
<?php
$src['code'] = 'mysource';                 // MUST equal the driver folder / .py name
$src['name'] = 'My Source Data';           // Human-readable driver name shown in ARDI
$src['sourceformat'] = '<filename>|<delimiter>|<lookupcol>|<valuecol>';  // documents the source address
$src['linkformat'] = '<lookup>';           // documents the point address
?>
```
`sourceformat` and `linkformat` are only documentation strings, but keep them in step with the real formats.

#### `configure-source.php`
It has two parts. First it loads defaults and replaces them with the values from `$currentaddress` if that exists. Then it outputs the rows.
```php
<?php
$filename = ""; $delimiter = "\\t"; $lookupcol = 1; $valuecol = 2;   // defaults
if (isset($currentaddress)) {
    $bits = explode('|', $currentaddress);
    if (count($bits) > 3) {
        $filename = $bits[0]; $delimiter = $bits[1];
        $lookupcol = $bits[2]; $valuecol = $bits[3];
    }
}
?>
<tr><td><label>Filename : </label></td>
    <td><input id="val_address" name="filename" type="text" value="<?php echo htmlspecialchars($filename); ?>"/></td></tr>
<tr><td><label>Delimiter : </label></td>
    <td><select id="val_delim" name="delimiter">
        <option value="\t" <?php if ($delimiter == "\\t") echo "selected"; ?>>Tab Delimited</option>
        <option value=","  <?php if ($delimiter == ",")   echo "selected"; ?>>Comma Delimited</option>
        <option value=";"  <?php if ($delimiter == ";")   echo "selected"; ?>>Semicolon Delimited</option>
    </select></td></tr>
<tr><td><label>Lookup Column : </label></td>
    <td><input id="val_lookup" name="lookupcol" type="text" value="<?php echo htmlspecialchars($lookupcol); ?>"/></td></tr>
<tr><td><label>Value Column : </label></td>
    <td><input id="val_val" name="valuecol" type="text" value="<?php echo htmlspecialchars($valuecol); ?>"/></td></tr>
```
The delimiter list leaves out `|` because `|` is the address separator (see §1.3). The tab option posts the two characters `\t`, which the Python `SetAddress` converts to a real tab.

#### `saveconfig-source.php`
```php
<?php
$savestring = implode('|', array($_REQUEST['filename'], $_REQUEST['delimiter'],
                                 $_REQUEST['lookupcol'], $_REQUEST['valuecol']));
?>
```
The fields must be in the order that `SetAddress` and the loader in `configure-source.php` expect. Store columns the way the user typed them (1-based here). The Python side subtracts 1.

#### `friendlyname.php`
```php
<?php
$bits = explode('|', $address);
$friendlyname = "My Source: " . $bits[0];
?>
```

#### `link.php`
```php
<?php if (!isset($address)) $address = ""; ?>
<tr><td><label>Lookup:</label></td>
    <td><input type="text" name="name" value="<?php echo htmlspecialchars($address); ?>"/></td></tr>
```
If the point address has more than one part, split `$address` here the same way `configure-source.php` does.

#### `encode.php`
```php
<?php
$internal = $_REQUEST['name'];
// multi-part: $internal = implode('|', array($_REQUEST['table'], $_REQUEST['column']));
?>
```

#### `decode.php`
```php
<?php
$results = $address;      // multi-part: build a readable string from explode('|', $address)
?>
```

#### Introspection-powered drop-downs (ARDI 2026+)
`link.php` (or `configure-source.php`) can ask the running driver for its point list. ARDI calls the driver's `Introspection(query)` method (§1.5) through `POST <siteroot>/api/driverintro` and returns the result as JSON, either a list of strings or richer objects. The introspection function returns the **json-encoded string**.

| Parameter | Meaning |
|---|---|
| `source` | ID of the data-source asset (passed to the page as `$_REQUEST['source']`) |
| `mode` | `0` = live, `1` = historical (`$_REQUEST['mode']`) |
| `context` | Context ID (default `1`) |
| `query` | Free text passed to `Introspection(query)` |
| `evsource` | Instead of `source`/`mode`: the event-source driver ID, for event drivers |

The official example also passes `profile=$_REQUEST['profile']`. Pass it through as well.

You choose what `query` means. Options include a branch of a hierarchy to browse, a search prefix, autocomplete text, or a prefix that picks the resource type (for example `mytable.` lists the fields of `mytable`). You can also ignore it.

`link.php` example (jQuery `$` and `$siteroot` are already available on the page):
```php
<?php if (!isset($address)) $address = ""; ?>
<tr><td colspan="2">
  <div class="loading"><span style="color: silver;">Loading Options...</span></div>
  <div class="mname" style="display: none;"><b>Point name:</b><br/>
    <select style="width: 100%;" id="namecolumn" name="name"></select></div>
</td></tr>
<script>
$.post('<?php echo $siteroot;?>/api/driverintro?source=<?php echo urlencode($_REQUEST['source']);?>&mode=<?php echo urlencode($_REQUEST['mode']);?>&profile=<?php echo urlencode($_REQUEST['profile']);?>&query=',
  function (d) {
    d.sort();
    var current = <?php echo json_encode($address); ?>;
    var content = '';
    for (var q = 0; q < d.length; q++)
      content += $('<option>').val(d[q]).text(d[q]).prop('selected', d[q] == current)[0].outerHTML;
    $('#namecolumn').html('<option value="">[Choose A Point]</option>' + content);
    $('.mname').fadeIn(500);
    $('.loading').hide(0);
  });
</script>
```
The `<select>`'s `name` must match what `encode.php` reads (`name` in this example).

#### Historical driver UI
The files and variables are the same. Only the fields change to match the driver's `SetAddress`. For the template in §3.4, the source address is `filename|delimiter|datecol|namecol|valuecol`, so add a `datecol` field to `configure-source.php`, `saveconfig-source.php` and `info.inc`.

#### Large addresses (long queries, keys, certificates)
If an address is too large to store in the database, save the address as just `#`. ARDI then reads the real address from `<sitefolder>/media/assets/<asset id>/driveraddress<mode>.txt`, where mode is `0` for live, `1` for historical and `4` for events. If that file doesn't exist, ARDI falls back to `driveraddress.txt`. Avoid the fallback, because several sources on the same asset would share it.

### 1.3 Address strings
- The source address reaches your driver as a **single string** in `SetAddress(addr)`.
- `saveconfig-source.php` sets the field delimiter, so the delimiter is a convention you choose. The live example uses `|` (`/tmp/data.txt||1|2`).
- **Pick a delimiter that cannot appear in any field.** For example, `:` breaks Windows paths (`C:\...`) and URLs. Use the same delimiter in the PHP and the Python code.
- Empty fields mean "use the default". In the examples, an empty delimiter field means TAB, and the escaped text `\t` must become a real tab character.

### 1.4 Shared driver methods
| Method | Called | Must do |
|---|---|---|
| `__init__(self)` | Driver creation | Set defaults, including `self.connected = False` |
| `SetAddress(self, addr)` | Once, after creation | Split the address and store every part as an attribute |
| `Connect(self)` | When connecting | Return `True` if it succeeds and `False` if it fails. Log the reason when it fails. |
| `Disconnect(self)` | When shutting down or reconnecting | Close handles and release resources |
| `Introspection(self, query)` | Optional | Return source metadata (such as tables or tags) for the UI to browse. Return `""` if you don't support it. See §1.5. |

The framework provides:
- `self.core.logger`: a standard Python `logging` logger. Use `.debug/.info/.warning`.
- A factory class named exactly **`driverfactory`** with a `createinstance(self)` method that returns a new driver instance.

### 1.5 Introspection (point discovery)
`Introspection` lets the UI (for example `link.php`) offer the user a list of points instead of making them type addresses by hand. Both templates return a **list of every available point name**: the distinct values in the file's lookup/name column, in first-seen order.

Discovery can be expensive, because it may scan a whole file, table or tag tree. Follow this caching pattern:
- Set the cache to `None` in `__init__`, `Connect` and `Disconnect`, so every connection starts with an empty cache.
- On the **first** `Introspection` call, read the source, store the result and return it. Every later call returns the cached list without touching the source.
- If discovery **fails**, log the error and return `[]` **without caching it**, so the next call tries again.
- Return a copy (`list(self._points_cache)`) so callers can't change the cache.
- Never call `Introspection` from `Poll` or `RunQuery`. It exists for the UI only.

---

## 2. LIVE Driver

### 2.1 Lifecycle
```
createinstance → SetAddress(addr) → Connect() ──True──► Optimise() → Poll() → Poll() → …
                                        │                  ▲
                                      False                └── called again whenever ARDI links change
                                        ▼
                                   (framework retries)
```
- **`Optimise(self)`**: called after a successful `Connect` and before the first `Poll`. It is called **again whenever the set of linked points changes**. Do any expensive preparation here, prepare SQL statements, optimise fetches of ranges of data, and subscribe to tags.
- **`Poll(self)`**: called repeatedly at the driver's refresh rate, which is set in the ARDI web UI. It reads new values, or delivers the values gathered by asynchronous callbacks, and queues them with `self.core.NewData(address, value)`. **Nothing is sent until `Poll` returns**, so keep `Poll` short and never block indefinitely.
- `self.core.points`: the linked points. Each point has `.address` (your lookup key) and `.code` (`asset_id:property_id:attribute`). Treat the other attributes as internal.
- `self.core.addresslookup`: a dictionary mapping addresses to point objects. Useful for validating that points are needed in ARDI before transmitting them. Treat the other attributes as internal.

If data is bad (ie. has a poor quality indicator), can not be parsed, or is unavailable, return call self.core.NewData with a value of "^", which indicates 'null'.

If disconnected, go through the keys of 'self.core.addresslookup' and set all values to "^" with 'self.core.NewData()' to indicate a bad data source. This will ensure that the ARDI system is aware of the disconnection and can handle it appropriately.

### 2.2 Template (corrected and runnable; the doc sample has bugs)
```python
#!/usr/bin/env python3
"""ARDI LIVE driver: <mysource>. Reads <name><delim><value> rows from a text file."""
import os
import json

from ardi.driver import driverbase, drivercore  


class MyDriver:
    def __init__(self):
        self.connected = False
        self.polling = True
        self.filename = ""
        self.delimiter = "\t"
        self.lookupcol = 0
        self.valuecol = 1        
        self._points_cache = None        # Introspection cache, cleared on (re)connect/disconnect

    # Source address example: /tmp/data.txt||1|2  (file|delimiter|lookupcol|valuecol)
    def SetAddress(self, addr):
        bits = addr.split("|")
        self.filename = bits[0]
        delim = bits[1] if len(bits) > 1 else ""
        self.delimiter = "\t" if delim in ("", "\\t") else delim
        # The UI uses 1-based column numbers; Python indexes from 0.
        self.lookupcol = int(bits[2]) - 1 if len(bits) > 2 and bits[2] else 0
        self.valuecol = int(bits[3]) - 1 if len(bits) > 3 and bits[3] else 1

    def Connect(self):
        self._points_cache = None        # fresh connection → rediscover points
        if os.path.isfile(self.filename):
            self.connected = True
            return True
        self.core.logger.warning("File not found - Data source could not be opened: %s", self.filename)
        return False

    def Disconnect(self):
        # Nothing held open: the file is reopened on every poll so other processes can write to it.
        self.connected = False
        self._points_cache = None
        for addr in self.core.addresslookup:
            self.core.NewData(addr, "^")  # indicate that the source is disconnected

    def Optimise(self):
        # Runs after Connect, and again whenever ARDI links change. 
        pass

    def Poll(self):
        try:
            with open(self.filename, "r", encoding="utf-8", errors="replace") as fh:
                for line in fh:
                    bits = line.rstrip("\r\n").split(self.delimiter)
                    if len(bits) <= max(self.lookupcol, self.valuecol):
                        continue
                    name = bits[self.lookupcol].strip()
                    if name in self.core.addresslookup:
                        self.core.NewData(name, bits[self.valuecol].strip())
        except OSError as exc:
            self.core.logger.warning("Poll failed: %s", exc)

    def Introspection(self, query):
        """Return every point name in the lookup column. Read once, cached until (re)connect."""
        if self._points_cache is None:
            try:
                names = {}               # dict keeps first-seen order and removes duplicates
                with open(self.filename, "r", encoding="utf-8", errors="replace") as fh:
                    for line in fh:
                        bits = line.rstrip("\r\n").split(self.delimiter)
                        if len(bits) > max(self.lookupcol, self.valuecol):
                            name = bits[self.lookupcol].strip()
                            if name:
                                names[name] = None
                self._points_cache = list(names)
            except OSError as exc:
                self.core.logger.warning("Introspection failed: %s", exc)
                return []                # don't cache failures; retry next time
        return json.dumps(list(self._points_cache))


class driverfactory:
    def createinstance(self):
        return MyDriver()


if __name__ == "__main__":
    factory = driverfactory()
    base = driverbase.ardidriver()
    base.start(factory)
```

### 2.3 Live driver rules
- Do expensive setup in `Optimise` and keep it out of `Poll`. If you need a point-lookup table, **Rebuild your point lookup in `Optimise`** every time it is called, because links change while the driver runs.
- Only send `NewData` for addresses that are in `self.core.pointlist`.
- Keep `Poll` fast and bounded. Use timeouts on network and database calls, catch exceptions, and log them. One bad row must not stop the driver.
- Don't hold resources that block other writers (as in the file example) unless the source needs a persistent session. In that case, open it in `Connect` and close it in `Disconnect`.
- If the source pushes data to you through a subscription or callback, buffer the values in the callback and flush them with `NewData` inside `Poll`.

For most drivers, set 'self.polling = True' in the __init__method, which tells the infrastructure to run the Poll method at recurring intervals (controlled by the ARDI server, always 1 second or more). Otherwise, you'll need to manually call 'Poll' when new subscription data arrives.

---

## 3. HISTORICAL Driver

### 3.1 Lifecycle
`createinstance → SetAddress(addr) → Connect() → RunQuery(query) …` (there is **no** `Optimise` or `Poll`).

### 3.2 The `query` object
| Member | Meaning |
|---|---|
| `query.addresses` | List of point addresses (lookup values). **The order matters**: the response refers to points/addresses by position, so never reorder this list. |
| `query.sd`, `query.ed` | The requested range (sd = start, ed = end). `ed` can equal `sd`. These may arrive as strings, so parse them defensively. |
| `query.function` | `"raw"` returns samples as stored and ignores `grain`. `"interp"` asks you to reduce or interpolate the data (a request you may ignore). |
| `query.grain` | If it is above 0, it is the seconds between samples. If it is below 0, it is the total number of samples wanted. |
| `query.interpolates` | Set it to `True` if your source has already reduced or interpolated analogue data. |
| `query.AddLine(address, ts, value)` | Emits one sample. `ts` is a `datetime` or a `"YYYY-MM-DD HH:MM:SS"` string. ARDI applies any link transform automatically. |
| `query.Finish()` | Finalises the response. **`RunQuery` must `return query.Finish()`.** |

If any query operation fails, call `self.Failure(message)` to send a human-readable message back to the ARDI server to explain the problem. Then return `query.Finish()` with no data. Never let an exception escape `RunQuery`.

### 3.3 ARDI Driver Guidelines: MANDATORY for historical drivers
Every historical driver must follow these rules wherever the source allows it. Check every `RunQuery` against them.

1. **No overlapping timestamps.** Never emit two values for the same point with the same timestamp. When a discrete state changes, offset the pair by a small amount, such as 0.1 s.
2. **Do not interpolate discrete data.** Integer, boolean and text values must not be interpolated, *even when `function == "interp"`*. (If 1 means "forwards" and 2 means "error", then 1.5 means nothing.) Return discrete data as if `raw` had been requested.
3. **Step discrete data.** Insert a sample just before each change that holds the old value. For a boolean that is 0 at 06:00, 1 at 07:00 and 0 at 10:00, return at least:

   | Time | Value |
   |---|---|
   | 06:00:00 | 0 |
   | 06:59:59 | 0 |
   | 07:00:00 | 1 |
   | 09:59:59 | 1 |
   | 10:00:00 | 0 |

4. **Always include values at the start and end times.** Return the value current at `start` and the value valid at `end`. This means at least two records per point, *even if nothing changed in the range*. Never stamp these samples outside the requested range, even when the real sample is older: carry the last known value forward and stamp it at `start`. Interpolate analogue start and end values where it makes sense. This applies to sparse and report-by-exception sources too. You may need an extra "last value before start" lookup, for example `ORDER BY ts DESC LIMIT 1`.
5. **Interpolate or aggregate where possible.** When `function == "interp"` and the source can aggregate or average, return a reduced resolution that honours `grain` (for example, about 1000 samples for a day instead of 840,000). Analogue data only (see rule 2).
6. **You do not have to hit the exact sample count** as the requested sample count is a suggestion, not a demand. If your data isn't available at that high a resolution, there's no need to add extra points. If you can't aggregate or bucket your data easily or evenly, that's fine.
7. **If data is bad, unavailable or can't be read**, return a '^' value. This acts as a 'null'.

### 3.4 Template (corrected; puts the guidelines into practice)
Example source: a text file with rows of `date<delim>name<delim>value`, sorted by date.
```python
#!/usr/bin/env python3
"""ARDI HISTORICAL driver: <mysource>. Follows the ARDI Driver Guidelines."""
import os
import json
from datetime import datetime, timedelta

from ardi.driver import histdriverbase

TS_FMT = "%Y-%m-%d %H:%M:%S"
STEP_OFFSET = timedelta(seconds=1)      # guideline 3: sample just before a change
MIN_OFFSET = timedelta(seconds=0.1)     # guideline 1: smallest separation


def to_dt(v):
    if isinstance(v, datetime):
        return v
    s = str(v).strip()
    for fmt in (TS_FMT, "%Y-%m-%d %H:%M:%S.%f", "%Y-%m-%dT%H:%M:%S"):
        try:
            return datetime.strptime(s, fmt)
        except ValueError:
            pass
    raise ValueError(f"Unrecognised timestamp: {v!r}")


def is_analogue(value):
    """Discrete = int/bool/text. Prefer the source's own type metadata if it has any."""
    try:
        f = float(value)
    except (TypeError, ValueError):
        return False                     # text → discrete
    return not f.is_integer() or "." in str(value)


class MyDriver:
    def __init__(self):
        self.connected = False
        self.filename = ""
        self.delimiter = "\t"
        self.datecol, self.namecol, self.valuecol = 0, 1, 2
        self._points_cache = None        # Introspection cache, cleared on (re)connect/disconnect

    # Source address example: /tmp/data.txt|||1|2|3  (file|delim|datecol|namecol|valuecol)
    def SetAddress(self, addr):
        bits = addr.split("|") + [""] * 5
        self.filename = bits[0]
        self.delimiter = "\t" if bits[1] in ("", "\\t") else bits[1]
        self.datecol = int(bits[2]) - 1 if bits[2] else 0
        self.namecol = int(bits[3]) - 1 if bits[3] else 1
        self.valuecol = int(bits[4]) - 1 if bits[4] else 2

    def Connect(self):
        self._points_cache = None        # fresh connection → rediscover points
        if os.path.isfile(self.filename):
            self.connected = True
            return True
        self.core.logger.warning("File not found - Data source could not be opened: %s", self.filename)
        self.Failure('Could Not Connect')
        return False

    def Disconnect(self):
        self.connected = False
        self._points_cache = None

    # ---------- source access: replace these for your data source ----------
    def fetch(self, names, start, end):
        """Return ({name: (ts, val) last before start}, {name: [(ts, val), ...] within range})."""
        before = {}
        inside = {n: [] for n in names}
        with open(self.filename, "r", encoding="utf-8", errors="replace") as fh:
            for line in fh:
                bits = line.rstrip("\r\n").split(self.delimiter)
                if len(bits) <= max(self.datecol, self.namecol, self.valuecol):
                    continue
                name = bits[self.namecol].strip()
                if name not in inside:
                    continue
                try:
                    ts = to_dt(bits[self.datecol])
                except ValueError:
                    continue
                val = bits[self.valuecol].strip()
                if ts < start:
                    before[name] = (ts, val)
                elif ts <= end:
                    inside[name].append((ts, val))
                else:
                    break                # file is time-sorted
        return before, inside

    # ---------- guideline-compliant shaping ----------
    def shape(self, prior, samples, start, end, function, grain):
        allv = ([prior] if prior else []) + samples
        if not allv:
            return []
        analogue = all(is_analogue(v) for _, v in allv)

        # Guideline 4: value at start, stamped at start (never earlier)
        out = []
        if samples and samples[0][0] == start:
            pass
        elif prior:
            v = prior[1]
            if analogue and samples:     # interpolate analogue between prior and first in-range sample
                v = self.lerp(prior, samples[0], start)
            out.append((start, v))

        if analogue and function == "interp" and grain:
            samples = self.reduce(samples, start, end, grain)  # Guideline 5 (analogue only)

        for ts, v in samples:
            # Guideline 3: step discrete data
            if not analogue and out and out[-1][1] != v:
                gap = ts - out[-1][0]
                step = min(STEP_OFFSET, gap / 2)
                if step >= MIN_OFFSET:
                    out.append((ts - step, out[-1][1]))
            # Guideline 1: no duplicate timestamps
            if out and ts <= out[-1][0]:
                ts = out[-1][0] + MIN_OFFSET
                if ts > end:
                    continue
            out.append((ts, v))

        # Guideline 4: value at end
        if out and out[-1][0] < end:
            out.append((end, out[-1][1]))
        return out

    @staticmethod
    def lerp(a, b, t):
        (ta, va), (tb, vb) = a, b
        span = (tb - ta).total_seconds()
        if span <= 0:
            return vb
        return float(va) + (float(vb) - float(va)) * (t - ta).total_seconds() / span

    @staticmethod
    def reduce(samples, start, end, grain):
        """Average analogue samples into buckets. grain>0 = seconds per bucket, grain<0 = bucket count."""
        total = max((end - start).total_seconds(), 1)
        width = grain if grain > 0 else total / abs(grain)
        if width <= 0 or len(samples) <= total / width:
            return samples
        buckets = {}
        for ts, v in samples:
            idx = int((ts - start).total_seconds() // width)
            buckets.setdefault(idx, []).append(float(v))
        return [(start + timedelta(seconds=i * width), sum(vs) / len(vs))
                for i, vs in sorted(buckets.items())]

    def RunQuery(self, query):
        log = self.core.logger
        start, end = to_dt(query.start), to_dt(query.end)
        function = str(query.function).lower()
        grain = float(query.grain or 0)        

        try:
            before, inside = self.fetch(list(query.addresses), start, end)
        except OSError as exc:
            log.warning("Query failed: %s", exc)
            return query.Finish()

        reduced = False
        for addr in query.addresses:        # keep ARDI's point order
            rows = self.shape(before.get(addr), inside.get(addr, []), start, end, function, grain)
            if function == "interp" and grain and rows and is_analogue(rows[0][1]):
                reduced = True
            for ts, v in rows:
                query.AddLine(addr, ts.strftime(TS_FMT), v)
        if reduced:
            query.interpolates = True
        return query.Finish()

    def Introspection(self, query):
        """Return every point name in the name column. Read once, cached until (re)connect."""
        if self._points_cache is None:
            try:
                names = {}               # dict keeps first-seen order and removes duplicates
                with open(self.filename, "r", encoding="utf-8", errors="replace") as fh:
                    for line in fh:
                        bits = line.rstrip("\r\n").split(self.delimiter)
                        if len(bits) > max(self.datecol, self.namecol, self.valuecol):
                            name = bits[self.namecol].strip()
                            if name:
                                names[name] = None
                self._points_cache = list(names)
            except OSError as exc:
                self.core.logger.warning("Introspection failed: %s", exc)
                return []                # don't cache failures; retry next time
        return json.dumps(list(self._points_cache))


class driverfactory:
    def createinstance(self):
        return MyDriver()


if __name__ == "__main__":
    factory = driverfactory()
    base = histdriverbase.historian()
    base.start(factory)
```
`AddLine` takes "YYYY-MM-DD HH:MM:SS" and "YYYY-MM-DD HH:MM:SS.ss" strings, and DateTime objects in UTC. If you rely on the 0.1 s offsets from guideline 1, pass `datetime` objects instead, and check that sub-second precision survives on your ARDI version.

### 3.5 Historical driver rules
- Process `query.addresses` in the given order, and emit samples using the same address strings ARDI sent.
- **Always `return query.Finish()`**, including when the query fails (return an empty result and log the error). Never let an exception escape `RunQuery`.
- Get the start and end values with **targeted lookups** (`last value <= start`) instead of scanning everything before `start`, especially on RDBMS sources.
- Push filtering and aggregation down into the source (SQL `WHERE ts BETWEEN`, historian interpolation APIs) when it can do them.
- Decide whether a point is discrete or analogue from the **source's type metadata** when it has any. Guessing from the value text (as the template does) is the fallback.

---

## 4. Checklist Before Delivering a Driver

- [ ] The folder name, `.py` file name and web UI folder name all match.
- [ ] The correct base import and base object are used for the driver type, and the factory class is named `driverfactory`.
- [ ] `SetAddress` parses every field the UI's `saveconfig-source.php` / `encode.php` produce, with the **same delimiter**, and handles empty fields with defaults.
- [ ] UI folder has all 7 files. `info.inc` has `$src['code']` set to the driver name. The form files output only `<tr>` rows. The save and decode files set `$savestring`, `$friendlyname`, `$internal` and `$results`. Each form field's `name=` matches the `$_REQUEST` key that is read.
- [ ] `Connect` returns a bool and logs why it failed. `Disconnect` releases everything.
- [ ] Python 3 only (no `iteritems`), with all modules imported (for example `os`).
- [ ] `Introspection` (if implemented) returns a list of point names, caches it on the first successful call, never caches a failure, and clears the cache in `Connect` and `Disconnect`.
- [ ] **Live:** the lookup is rebuilt in `Optimise`. `Poll` is fast, catches exceptions and only queues values for linked points.
- [ ] **Historical:** `RunQuery` always returns `query.Finish()`, and every output passes guidelines 1–5:
  - [ ] no duplicate timestamps per point
  - [ ] discrete data is never interpolated
  - [ ] discrete data is stepped
  - [ ] start and end values are present, stamped inside the range
  - [ ] analogue data is reduced or interpolated when `interp` is requested and the source supports it
- [ ] Tested against a range with no changes, a range before any data exists, and a range of a single instant (`start == end`).

## 5. Known Bugs in the Official Doc Samples (don't copy them)
- `SetAddress` stores `self.filename`, but `Connect` and `Poll` read `self.file`.
- `import os` is missing.
- The historical sample compares the query start and end, which are strings, against `datetime` objects. Parse them first.
- UI samples: `saveconfig-source.php` joins with `:`, but `friendlyname.php` splits on `^`. Use one delimiter everywhere.
- UI samples: `configure-source.php` adds 1 to the stored column numbers when it loads them, but `saveconfig-source.php` stores the raw 1-based values, so the columns shift by one every time the form is saved. Store and show the same base.
- UI samples: values are echoed into HTML without escaping.
