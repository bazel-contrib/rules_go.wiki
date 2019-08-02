## Overview

Users of Bazel rules_go should be able to edit Go code with the full support of editors and IDEs the same way that users of the Go command (`go build`, etc.) are able to.

Editor features require deep integration with the underlying build system. For example, "Go To Definition" involves discovering which package a file belongs to, then loading type information for that package and its dependencies. Traditionally, this work has been done by small tools like [godef](https://github.com/rogpeppe/godef) which have hard-coded assumptions about the underlying build system that do not apply to Bazel. The Go tools team has built a new tooling framework around the Language Server Protocol which should enable better integration for all editors, regardless of the build system in use. See Rebecca Stambler's GopherCon 2019 talk [go pls stop breaking my editor](https://github.com/gophercon/2019-talks/raw/master/RebeccaStambler-GoPleaseStopBreakingMyEditor/slides.pdf) for a more thorough overview.

The new framework consists of the following layers:

* **Editor:** starts and runs the LSP server as a separate process. Sends messages as the user edits a file or runs commands.
* **[gopls](https://godoc.org/golang.org/x/tools/gopls):** LSP server. Implements user commands such as "Go To Definition". Highlights errors and lint warnings. Keeps metadata such as file locations and type information in memory.
* **[golang.org/x/tools/go/packages](https://godoc.org/golang.org/x/tools/go/packages):** Framework for loading metadata about Go packages. Clients ask for a specific set of information about a set of packages, named by command line arguments understood by the underlying build system.
* **gopackagesdriver:** An optional tool invoked by `golang.org/x/tools/go/packages`. If present, calls to `packages.Load` will be delegated to this tool. Requests and responses are encoded as JSON, passed over stdin and stdout.
* **Build system:** The system used to build or collect metadata about the code being edited. For example, Bazel, Buck, or the Go command.

This document is a design for a new gopackagesdriver binary that integrates Bazel+rules_go with golang.org/x/tools/go/packages. Once in place, tools built on `go/packages` will work with Bazel.

## Driver Interface

The driver must be built and installed in `PATH` or named explicitly with the `GOPACKAGESDRIVER` environment variable.

The configuration is passed to the driver as a JSON [`packages.driverRequest`](https://github.com/golang/tools/blob/e9bb7d36c0606a2c422dffe30db7d628ebeb9302/go/packages/external.go#L31) object written on stdin.

```go
// driverRequest is used to provide the portion of Load's Config that is needed by a driver.
type driverRequest struct {
	Mode LoadMode `json:"mode"`
	// Env specifies the environment the underlying build system should be run in.
	Env []string `json:"env"`
	// BuildFlags are flags that should be passed to the underlying build system.
	BuildFlags []string `json:"build_flags"`
	// Tests specifies whether the patterns should also return test packages.
	Tests bool `json:"tests"`
	// Overlay maps file paths (relative to the driver's working directory) to the byte contents
	// of overlay files.
	Overlay map[string][]byte `json:"overlay"`
}
```

The list of targets is passed to the driver as a list of command line arguments in the syntax of the underlying build system. For example, a target might be `@com_github_pkg_errors//:go_default_library` for Bazel.

The command line arguments may also include queries that start with `file=`. For such a query, the driver should return the package that includes the given source file.

The driver should print results on stdout as a JSON [`packages.driverResponse`](https://github.com/golang/tools/blob/e9bb7d36c0606a2c422dffe30db7d628ebeb9302/go/packages/packages.go#L177) object.

```go
// driverResponse contains the results for a driver query.
type driverResponse struct {
	// Sizes, if not nil, is the types.Sizes to use when type checking.
	Sizes *types.StdSizes

	// Roots is the set of package IDs that make up the root packages.
	// We have to encode this separately because when we encode a single package
	// we cannot know if it is one of the roots as that requires knowledge of the
	// graph it is part of.
	Roots []string `json:",omitempty"`

	// Packages is the full set of packages in the graph.
	// The packages are not connected into a graph.
	// The Imports if populated will be stubs that only have their ID set.
	// Imports will be connected and then type and syntax information added in a
	// later pass (see refine).
	Packages []*Package
}
```

The response must include all packages that were matched by command-line arguments. If package dependencies were requested, the response must include transitive dependencies as well (but only directly matched packages should appear in the `Roots` list). Note that the `ID` field of each `Package` is specific to the underlying build system. For Bazel, it will be a Bazel label.

The driver should not exit with a non-zero status unless there was an error that prevented it from collecting data on any packages (for example, `bazel` was not installed). Instead, errors should be returned through the `Package.Errors` field for each package.

## Driver Implementation

The driver will be a `go_binary` at `@io_bazel_rules_go//go/tools/gopackagesdriver`.

It will invoke `bazel` with the command line arguments it was invoked with (though special handling will be needed for standard library packages and `file=` queries, see below). Bazel+rules_go will build a .json file for each package. 

### Standard library

### file= query

### Overlays
