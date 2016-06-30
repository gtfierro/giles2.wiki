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
