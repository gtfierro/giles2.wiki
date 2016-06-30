Giles is a data archiver and query service that handles timeseries data with attached descriptive metadata.

Giles supports the following features:
- data archival with [BtrDB](https://github.com/SoftwareDefinedBuildings/btrdb)
- metadata storage with MongoDB
- sMAP-inspired query language supporting:
  - data ranges
  - statistical data summaries (via BtrDB)
  - adding/removing metadata
  - removing data chunks, data streams
  - discovery via metadata queries

Giles supports a wide array of application interfaces:
- JSON/HTTP
- JSON/WebSockets
- MsgPack/TCP
- [BOSSWAVE](https://github.com/immesys/bw2)

Giles can also be embedded in an application using its [exported API](https://godoc.org/github.com/gtfierro/giles2/archiver)