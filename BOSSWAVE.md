How to interface with Giles using BOSSWAVE.

This documentation assumes the base URI of the archiver to be `uri/s.giles/0/i.archiver`.

## Configuring

The Giles configuration file contains the following fields to configure BOSSWAVE:

```ini
[BOSSWAVE]
Entityfile=path/to/myentityfile.ent
Namespace=service base uri
ListenNS=scratch.ns
Enabled=false
Address=localhost:28589
```

* `Entityfile`: relative path to the entity Giles will run as
* `Namespace`: The base service URI. If given as `scratch.ns`, then Giles will establish its URIs as `scratch.ns/s.giles/0/i.archiver/slot/query`, `scratch.ns/s.giles/0/i.archiver/signal/+`
* `ListenNS`: The namespace that this Giles instance subscribes to to listen for Archive Requests (see below). To subscribe to multiple namespaces, include this option several times.
* `Enabled`: if false, it won't run any of the BW code
* `Address`: address of the local BW router. Helpful if running this from inside a container

## Permissions

From its base URI, Giles needs permission to subscribe on the `query` slot and publish on all of its signals.
It also needs `C*` permissions on a namespace.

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
- InheritMetadata (optional, defaults to true), `bool`: if true, it inherits metadata from increasing URI prefixes
- MetadataURI (optional) `string`: a base URI to scan for metadata. If value is `<uri>`, then the archiver scans `<uri>/!meta/+` for metadata key/value pairs.
- MetadataExpr (optional) `string`: objectbuilder expression to search for a key-value structure in a message for metadata

### ObjectBuilder Expressions

You can think of objectbuilder expressions as format-agnostic JSON expressions.

Objectbuilder takes simple string expression and uses it to extract parts of
larger arrays, slices, maps, structs, or combinations thereof.


#### Syntax

Its just normal object syntax:

* `[i]`: return thing at index i
    * supports negative index: `[-1]` will return last item of list
* `[i:j]`: return slice of things between indices i and 
* `[:]`: return all things
* `key1`: (only works at top level): return value at key "key1"
* `.key2`: (only works when inside an object): return nested value at key "key2"

Examples:

* `[0][1]`: return the 2nd item of the list in the 1st item of the root list
* `key1.key2`: return the value of key2 from the nested struct/map/object at key1
* `key1[3]`: return the 4th item of the array at key1
* `key1[3].key3`: return the value of key3 from the 4th item of the array at key1
* `[:].key1`: return a list of values of key1 from every item in the root array

#### Usage

For now, this operates on `interface{}`s.


```go
package main

import (
    ob "github.com/gtfierro/giles2/objectbuilder"
    "fmt"
)

func main() {
    
    myObject := map[string]interface{}{"key1": []string{"a", "b"}},
    myExpression := "key1[0]"

    fmt.Println(ob.Eval(ob.Parse(myExpression), myObject))
    // -> "a"
}

```

## Tools to Help

https://github.com/gtfierro/savepoint is a convenient command line utility for attaching/removing/viewing archive requests on URIs.

You can try it out with

```bash
$ go get github.com/gtfierro/savepoint
$ go install github.com/gtfierro/savepoint
$ savepoint -h
```

https://github.com/gtfierro/giles2/tree/master/clients/bosswave is a command line utility for querying a BOSSWAVE Archiver

```bash
$ go get github.com/gtfierro/giles2/clients/gquery
$ go install github.com/gtfierro/giles2/clients/gquery
$ gquery query -a gabe.ns -q "select *"
$ # alternatively...
$ gquery iquery -a gabe.ns

```