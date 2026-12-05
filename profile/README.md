<p align="center"><img src="https://raw.githubusercontent.com/braid-services/.github/main/braid.svg" alt="" width="100%"></p>

### Goroutines, *braided* into a cluster.

braid is a set of Go modules for Erlang-style processes. [proc](https://github.com/braid-services/proc)
gives goroutines typed mailboxes and addresses: send a process a message, call
it for a reply, or watch for it to exit, within a node or across nodes over
gRPC. [actor](https://github.com/braid-services/actor) runs actors under
supervisors that restart them, and [protoc-gen-braid](https://github.com/braid-services/protoc-gen-braid)
generates their addresses and handlers from protobuf.

```sh
go get braid.services/proc braid.services/actor
```

**Pre-1.0**: nothing is tagged yet. [braid.services](https://braid.services) has the walkthrough and the roadmap.
