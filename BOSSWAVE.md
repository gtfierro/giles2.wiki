How to interface with Giles using BOSSWAVE.

This documentation assumes the base URI of the archiver to be `uri/s.giles/0/i.archiver`.

## Querying Data

Query requests are sent to `<base URI>/query` and have the structure

```go
type KeyValueQuery struct {
	Query string
	Nonce uint32
}
```

with PID 2.0.8.1 (GilesKeyValueQueryPID). `Query` contains the Giles query, and `Nonce` is a number *unique to your VK* to help distinguish between query responses.

Results of the query, for a query originating from a VK `3FSemV99-mKc0PSZ-bM_QNOiU0mbVYUuqwWpiQ38e2k=`, will be published on `<base URI>/3FSemV99-mKc0PSZ-bM_QNOiU0mbVYUuqwWpiQ38e2k,queries`. Note that the trailing `=` has been removed from the VK.

## Archiving Data

In contrast with sMAP drivers, in BOSSWAVE, a driver is not responsible for determining what its report destinations are. A driver only pushes data into the BW overlay network; an archiver instance discovers this data and archives it.

The archiver enacts a Metadata View over a set of namespaces, subscribing to all streams with an ArchiveRequest object (PO 2.0.8.0) on a `!meta/giles` Metadata tag. When this metadata object is attached to a URI, the archiver picks it up and subscribes to that stream.

### Archive Request

Each ArchiveRequest object corresponds to a single timeseries stream.

An ArchiveRequest (PO 2.0.8.0/32) is a MsgPack map with the following keys:
- URI (optional) `string`: the URI to subscribe to for data. If not provided, it uses the base URI of the persisted metadata message (e.g. if the message was published on `uri/a/b/c/!meta/giles` then the subscription would default to `uri/a/b/c`). The archiver will build a chain to this URI from the VK that published the metadata, so this cannot be used as a form of privilege escalation: the archiver will only subscribe to the stream if the VK requesting it to do so also did
- PO (optional) `int`: if provided, the archiver only examines POs of this type on the subscription. Else, it examines all POs.
- UUID (optional) `string`: if provided, then this is used as the stream UUID. Else, the archiver creates a new UUIDv3 from the namespace `"b26d2e62-333e-11e6-b557-0cc47a0f7eea"`, the URI, PO type and Value field.
- Value (required) `string`: this is an objectbuilder expression (see below) determining how to extract the value to be archived from published messages
- Time (optional) `string`: objectbuilder expression determining how to extract the value from the received message. If not included, it uses the time the message was received on the server
- TimeParse (optional) `string`: Golang time parse string (https://golang.org/pkg/time/#Parse)
- MetadataURI (optional) `string`: a base URI to scan for metadata. If value is `<uri>`, then the archiver scans `<uri>/!meta/+` for metadata key/value pairs.
- MetadataExpr (optional) `string`: objectbuilder expression to search for a key-value structure in a message for metadata