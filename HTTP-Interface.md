The Giles HTTP API offers the following endpoints:

* `/add/<key>`: sMAP messages are POSTed to this URL to archive the metadata and data attached for later access. Data posted here will
  also be forwarded to subscribed clients. A valid API key is needed to post data, unless Giles is configured to ignore API keys
* `/api/query`: sMAP queries POSTed to this URL are evaluated and then returned in the body of the response as a JSON object. Queries should be
  syntactically valid as per the query language specification below
* `/republish`: a sMAP where clause posted to this URL will subscribe that client to the set of streams that match the query clause

The default port for this interface is 8079, though this is configurable.

## <a name="datapub"></a>Data Publication

The majority of data is published to the sMAP archiver through the instantiation and execution of a sMAP driver, but this is not the only
way to send data to the archiver. Indeed, for some of the newer features supported by Giles but not yet by the Python sMAP client library distribution,
alternative methods of data publication are the only way to use some functionality.

Illustrated here are the JSON-versions of sMAP objects, though translations of these exist for other non-JSON/HTTP interfaces.

```javascript
{
    "/sensor0": {                           // At the top level of a sMAP object is the Path
        "Metadata": {                       // Metadata describes attributes of the data source, and is specified
            "Location": {                   //  as nested dictionaries. Here, "Berkeley" is under the key
                "City": "Berkeley"          //  Metadata/Location/City
            },
            "SourceName": "Test Source"     // Metadata/SourceName is how the plotter identifies a stream of data
        },
        "Properties": {                         // Properties describe attributes of the stream. These MUST be
            "Timezone": "America/Los_Angeles",  //  kept consistent, because they affect how the stream is stored.
            "ReadingType": "double",        // If a "numeric" stream, designates the class of number permitted
            "UnitofMeasure": "Watt",        // Units of measure for the stream
            "UnitofTime": "ms",             // Units of time used in the timestamp
            "StreamType": "numeric"         // Describes type of data in Readings: "numeric" or "object"
        },
        "Readings": [                       // This is an array of (timestamp, value) tuples. Timestamps should be
            [                               //  consistent with Properties/UnitofTime
                1351043674000,              // A timestamp
                0                           // A numeric value
            ],
            [                               // Readings can contain more than one tuple
                1351043675000,
                1
            ]
        ],
        "uuid": "d24325e6-1d7d-11e2-ad69-a7c2fa8dba61" // The globally unique identifier for this stream
    }
}
```

Each sMAP object sent to the archiver MUST contain at least the top-level `Path`, which contains a dictionary with the `Readings` and `uuid`
keys, e.g.

```json
{
    "/sensor0": {
        "Readings": [
            [
                1351043674000,
                0
            ]
        ],
        "uuid": "d24325e6-1d7d-11e2-ad69-a7c2fa8dba61"
    }
}
```

Typically, the first object sent to the archiver for a new stream "initializes" the stream by sending all of the Metadata and Properties at once,
and then just sending the minimal object above for updates to the Readings. Metadata/Properties can be changed by including the updates for
those keys/values in the sent object, much like the "initial" object. For example, if we wanted to update the Metadata for the above stream
to change the city from Berkeley to Mendocino, we would send the following object

```json
{
    "/sensor0": {
        "Metadata": {
            "Location": {
                "City": "Mendocino"
            }
        },
        "Readings": [
            [
                1351043674000,
                0
            ]
        ],
        "uuid": "d24325e6-1d7d-11e2-ad69-a7c2fa8dba61"
    }
}
```

For the HTTP interface, each of these JSON objects would be sent as the body of a HTTP POST request sent to the `/add/<key>` resource of a running
archiver.

In Python, using the [`requests`](http://docs.python-requests.org/en/latest/) library, this would look like

```python
import requests
import json
archiverurl = "http://localhost:8079/add/apikey"
smapMsg = {
    "/sensor0": {
        "Readings": [
            [
                1351043674000,
                0
            ]
        ],
        "uuid": "d24325e6-1d7d-11e2-ad69-a7c2fa8dba61"
    }
}
requests.post(archiverurl, data=json.dumps(smapMsg))
```

It is good practice to include the `Content-Type: application/json` HTTP header, though many libraries will add this automatically.