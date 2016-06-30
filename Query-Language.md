## <a name="querylang"></a>Query Language

The sMAP query language (original formulation can be found [here](http://pythonhosted.org/Smap/en/2.0/archiver.html#query-language)) is a simple,
SQL-like language that allows the user to treat Metadata tags like SQL column names. Giles implements a modern reimplementation with an eye towards
extensibility. The full YACC implementation of the sMAP query language is [here](https://github.com/gtfierro/giles2/blob/master/archiver/internal/querylang/query.y).
**Aside from sMAP operators, which have yet to be implemented**, the Giles-flavored sMAP query language aims to support the full range of old sMAP
queries, as well as some new features.

To execute queries, query strings can be sent as the body of a POST request to
the query-endpoint on an archiver instance. Over the HTTP interface, this might
look something like (for a local archiver)

```bash
$ curl -XPOST -d "select data before now where Metadata/XYZ=123" http://localhost:8079/api/query
```

In the following snippets of documentation, **bolded words** indicate keywords
that are meant to be typed as-is (e.g. if a query definition starts with
**select**, the actual query string will start with the word `select`). Non-bolded
words will be defined elsewhere.

### Select Query

<p class="message"><b>select</b> selector <b>where</b> where-clause</p>

The basic `select` query retrieves a JSON list of documents that match the provided `where-clause`. Each JSON document
will correspond to a single timeseries stream, and will contain the tags contained in the `selector`. Omitting `where where-clause`
from this query will evaluate the `selector` against all timeseries streams in the database.

#### Selector

A `selector` can be

* a comma-separated list of fully-qualified tags: e.g. `Metadata/Tag1, Properties/UnitofTime, Metadata/Location/Building`.

    Example:

    ```sql
    smap> select uuid, Properties/UnitofTime, Metadata/Floor;
    ```

    returns (`...` indicates more records)

      ```json
    [
        ...
        {
            "Metadata": {
                "Floor": "2"
            },
            "Properties": {
                "UnitofTime": "ms"
            },
            "uuid": "f9aeb8b1-d0aa-5682-9592-110a517293c5"
        },
        {
            "Metadata": {
                "Floor": "1"
            },
            "Properties": {
                "UnitofTime": "s"
            },
            "uuid": "fe1d7301-d92e-573a-ae56-ff7bf2953b0b"
        }
        ...
    ]
      ```

* a **distinct** selector, which takes the form of `distinct <tag>`, and returns a JSON list of all unique values of that tag. A `distinct` selector
  that does not contain one and only one tag is an error.

    Example:

    ```sql
    smap> select distinct Metadata/System
    ```

    returns

    ```json
    [
      "GeneralControl",
      "HVAC",
      "Lighting",
      "Monitoring"
    ]
    ```

* an "everything" selector, designated by `*`. Selecting `*` will return the full document (all tags) for each timeseries stream that matches
  the provided where clause

    Example:

    ```sql
    smap> select *;
    ```

    returns

    ```json
    [
    ...
    {
        "Actuator": {
            "MaxValue": 95,
            "MinValue": 45,
            "Model": "continuous"
        },
        "Metadata": {
            "Building": "IOET",
            "Device": "Thermostat",
            "Driver": "smap.drivers.thermostats.imt550c",
            "Floor": "1",
            "HVACZone": "Invention Lab",
            "Model": "IMT550C",
            "Name": "IOET Class IMT550C Thermostat",
            "Role": "Building HVAC",
            "Site": "d5ed4f6e-a8db-11e4-bd8a-0001c0158419",
            "SourceName": "IOET Class",
            "System": "HVAC",
            "Type": "SP",
            "configured": "True"
        },
        "Path": "/buildinghvac/thermostat0/temp_heat_act",
        "Properties": {
            "ReadingType": "double",
            "Timezone": "America/Los_Angeles",
            "UnitofMeasure": "F",
            "UnitofTime": "s"
        },
        "uuid": "dd57fcd6-7b0b-57dd-9ec0-a952f8e6a117"
    },
    ...
    ]
    ```

#### <a name="where"></a>Where

The `where-clause` describes how to filter the result set. There are several operators you can use:
Tag values should be quoted strings, and tag names should not be quoted. Statements can be grouped using parenthesis.
The `where-clause` construction is used in nearly all sMAP queries, not just `select`-based ones.

| Operator | Description | Usage | Example |
|:--------:| ----------- | ----- | ------  |
|  `=`     | Compare tag values.  | `tagname = "tagval"` | `Metadata/Location/Building = "Soda Hall"` |
|  `like`  | String matching. Use Perl-style regex | `tagname like "pattern"` | `Metadata/Instrument/Manufacturer like "Dent.*"` |
| `has`    | Filters streams that have the provided tag | `has tagname` | `has Metadata/System` |
| `and`    | Logical AND of two queries (on either side) | `where-clause and where-clause` | `has Metadata/System and Properties/UnitofTime = "s"` |
| `or`     | Logical OR of two queries | | |
| `not`    | Inverts a where clause | `not where-clause` | `not Properties/UnitofMeasure = "volts"` |
| `in`     | Matches set intersection on lists of tags | `[list,of,tags] in tagname` | `["zone","temp"] in Metadata/HaystackTags` | 


### Data Query

<p class="message">
<b>select data in</b> (start-reference, end-reference) limit as <b>where</b> where-clause
<br />
<b>select data before</b> reference limit as <b>where</b> where-clause
<br />
<b>select data after</b> reference limit as <b>where</b> where-clause
</p>

You can access stored data from multiple streams by using a data query. Data matching the indicated ranges will be returned for each of the
streams that match the provided `where-clause`.

#### Statistical, Window Queries

All of the above queries can be turned into statistical or window queries.

Replacing `data` with `statistical(pw) data` (where pw is the log of the number of nanoseconds in each bucket) will return the count, min, mean and max of each data bucket in addition to the time. For example:

``` select statistical(44) data in (now, now -30d) where uuid = '3c911217-4a40-3992-9e16-80f66b3178ee'```

gives (abbreviated)

```javascript
  {
      [
        "Wed Jun 29 20:51:24 2016", 
        2931, 
        210.01917147648646, 
        220.6892385008838, 
        345.5599136329745
      ], 
      [
        "Thu Jun 30 01:44:37 2016", 
        2930, 
        207.3469011094518, 
        218.79780907820253, 
        415.23502109807436
      ]
    ], 
    "uuid": "3c911217-4a40-3992-9e16-80f66b3178ee"
  }
```

Likewise, BtrDB supports querying windows of arbitrary size. Giles can query this using `window(size)`, where `size` is some time string: `1234567s` or `5min` or `1d - 3h`, etc. The data returned follows the same form as above: count, min, mean and max in addition to time.

#### As

The `as` component allows a query to specify what units of time it would like the data returned as. The default is milliseconds, but the user
can specify others (ns, us, ms, s) as per the Unix-compatible notation in the Time Reference table below.

For a sample source, here's the same data point with 4 different units of time. Obviously the resolution is only as good as the underlying source. The
archiver does not add additional time resolution, so if our source published in milliseconds, querying for data as micro- or nanoseconds would not return
more detailed information. The sample source here reported in nanoseconds.

**Also note that the nanosecond representation is returned in scientific notation. This is a known issue and will be fixed in an upcoming release**

```
smap> select data before now as s where uuid = "50e4113d-f58e-468f-b197-8b90a49d42e9";
{
  "Readings": [
    [
    1431290271.0,
    577
    ]
  ],
  "uuid": "50e4113d-f58e-468f-b197-8b90a49d42e9"
}

smap> select data before now as ms where uuid = "50e4113d-f58e-468f-b197-8b90a49d42e9";
{
  "Readings": [
    [
    1431290271944.0,
    577
    ]
  ],
  "uuid": "50e4113d-f58e-468f-b197-8b90a49d42e9"
}

smap> select data before now as us where uuid = "50e4113d-f58e-468f-b197-8b90a49d42e9";
{
  "Readings": [
    [
    1431290271944557.0,
    577
    ]
  ],
  "uuid": "50e4113d-f58e-468f-b197-8b90a49d42e9"
}

smap> select data before now as ns where uuid = "50e4113d-f58e-468f-b197-8b90a49d42e9";
{
  "Readings": [
    [
    1.431290271944557e+18,
    577
    ]
  ],
  "uuid": "50e4113d-f58e-468f-b197-8b90a49d42e9"
}

```


#### Limit

The `limit` is optional, and has two components: **limit** and **streamlimit**. **limit** controls the number of points returned per stream,
and **streamlimit** controls the number of streams returned. For the **before** and **after** queries, **limit** will always be 1, so it only
makes sense to use **streamlimit** in those cases. The exact syntax looks like

<p class="message">
<b>limit</b> number <b>streamlimit</b> number
</p>

where `number` is some positive integer. Both the **limit** and **streamlimit** components are optional and can be specified independently, together
or not at all.

#### Time Reference

Data can be retrieved for some time region using a range query (`in`) or relative to some point in time (`before`, `after`). These reference times
must be a UNIX-style timestamp, the **now** keyword, or a quoted time string.

Time references use the following abbreviations:

| Unit | Abbreviation | Unix support | Conversion to Seconds |
|:----:|:------------:|:-------------:|--------------------- |
| nanoseconds  | ns | yes |1 second = 1e9 nanoseconds |
| microseconds | us | yes |1 second = 1e6 microseconds |
| milliseconds | ms | yes |1 second = 1000 milliseconds |
| seconds | s | yes |1 second = 1 second |
| minutes | m | no  | 1 minute = 60 seconds |
| hours   | h | no  | 1 hour = 60 minutes |
| days    | d | no  | 1 day = 24 hours |

Time reference options:

* Unix-style timestamp: Unix/POSIX/Epoch time is defined as the number of seconds since 00:00:00 1 January 1970, UTC (Coordinated Universal Time), not
counting leap seconds. In Python, the current Unix time (in seconds) can be found with

    ```python
    import time
    # Python actually returns the milliseconds as a decimal,
    # so we use int to coerce to seconds only
    print int(time.time())
    ```

    Giles includes support for Unix-style timestamps in units other than seconds. By suffixing timestamps with one of the unit abbreviations
    specified above (that have Unix support), we can introduce a finer resolution to our data queries. The following timestamps are all equivalent.

    * `1429655468s`
    * `1429655468000ms`
    * `1429655468000000us`
    * `1429655468000000000ns`

    Specifying a timestamp without units will default to seconds.

* The **now** keyword: uses the current local time as perceived by the server. The **now** time can be adjusted using *relative time references*,
  described below.

* Quoted time strings: Giles supports timestrings enclosed in double quotes that adhere to one of the following formats:

  * `1/2/2006`
  * `1/2/2006 03:04:05 PM MST`
  * `1/2/2006 15:04:05 MST`
  * `1-2-2006` rather than `1/2/2006` is also supported

    These time strings follow the [canonical Go reference time](http://golang.org/pkg/time/#Parse), which is defined to be

    ```
    Mon Jan 2 15:04:05 -0700 MST 2006
    ```
* Relative time references: the above time references are *absolute*, meaning that they define a specific point in time. Using relative time references,
  these absolute times can be altered. The most common form of this is specifying offsets of **now**.

    Relative time references in Giles take the form of `number``unit` where `number` is a positive or negative integer and `unit` is one of the
    abbreviations defined in the table above (not limited to those marked with Unix support). Relative time references can be chained.

    For example, to specify 10 minutes before now, we could use `now -10m`. To specify 15 minutes and 30 seconds after midnight March 13th 2010,
    we could use `"3/13/2010" +15m +30s`

#### Examples

Retrieve the last 15 minutes of data for streams `26955ca2-e87b-11e4-af77-0cc47a0f7eea` and `344783b6-e87b-11e4-af77-0cc47a0f7eea`

```bash
smap> select data in (now -15m, now) where uuid = "344783b6-e87b-11e4-af77-0cc47a0f7eea" or uuid = "26955ca2-e87b-11e4-af77-0cc47a0f7eea";
```

Retrieve a week of data for all streams from Soda Hall

```bash
smap> select data in ("1/1/2015", "1/7/2015") where Metadata/Location/Building = "Soda Hall";
```

Retrieve the most recent data point for all temperature sensors

```bash
smap> select data before now where Metadata/Type = "Sensor" and Metadata/Sensor = "Temperature";
```

### Set Query

<p class="message">
<b>set</b> set-list <b>where</b> where-clause
</p>

The `set` command applies tags to a set of streams identified by a where-clause. `set-list` is a comma-separated list
of tag names and values, e.g.

```bash
smap> set Metadata/NewTag = "New Value" where not has Metadata/NewTag
```

Unless Giles is configured to ignore API keys, a `set` command will only apply tags to streams that match the where clause
AND have the same API key as the query invoker.

### Delete Query

<p class="message">
<b>delete</b> tag-list <b>where</b> where-clause
<b>delete data in</b> (start-reference, end-reference) <b>where</b> where-clause
<b>delete where</b> where-clause
</p>

Currently, Giles only supports delete queries on metadata, not timeseries data. A delete query is applied to all documents that match the provided where-clause.
`tag-list` is a comma-separated list of tag names. If provided, the delete query will remove those tags from all matched documents. If `tag-list` is ommitted,
the delete query will remove **every document** that matches the where clause.

Example of removing tags from a set of documents

```bash
smap> delete Metadata/System, Metadata/OtherTag  where Metadata/System = "Botched Value";
```

Example of removing set of documents

```bash
smap> delete where Path like "/oldsensordeployment/.*"
```

Example of removing data ranges

```
smap> delete data in (now, now -5min) where Path = "a/b/c";
```