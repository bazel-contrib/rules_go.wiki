# Go tool compatability

This is a list of all the capabilities of the go tool, and what they map to in the bazel world.
This is both a mapping for documentation and a list of things that still need to be done.

## Go commands, and what they do and what they map to

### build
_compile packages and dependencies_ `bazel build`

### clean
_remove object files_ `bazel clean` 
but not really needed

### doc
_show documentation for package or symbol_ **TODO**

### env
_print Go environment information_ Not needed?

### bug
_start a bug report_ Not sure if we want this

### fix
_run go tool fix on packages_ **TODO**

### fmt
_run gofmt on package sources_ **TODO**

### generate
_generate Go files by processing source_ Custom rules

### get
_download and install packages and dependencies_
Download is automatic, install is not needed, but automatic dependencies belong in gazelle

### install
_compile and install packages and dependencies_ Not really needed

### list
_list packages_ `bazel query`

### run
_compile and run Go program_ `bazel run`

### test
_test packages_ `bazel test`

### tool
_run specified go tool_ [See section below](#go-tools-and-what-they-map-to)

### version
_print Go version_ In theory you specified this in the config, not sure a query is needed.

### vet
_run go tool vet on packages_ `go_vet_test rule`

## Go tools and what they map to

### addr2line
Not sure we need this exposed

### api
Not sure we need this exposed

### asm
Used in go_library

### cgo
Used in go_library

### compile
Used in go_library

### cover
`bazel cover` but there are still open questions about controlling it and exposing the results.

### dist
Not sure we need this exposed

### doc
See [doc command](#doc)

### fix
See  [fix command](#fix)

### link
Used in go_binary/go_test

### nm
Not sure we need this exposed

### objdump
Not sure we need this exposed

### pack
Used in go_library

### pprof
Not sure we need this exposed

### trace
TODO

### vet
See [vet command](#vet)
