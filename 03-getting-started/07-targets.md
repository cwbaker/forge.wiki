## Targets

Targets and their dependencies are the nodes and edges in the dependency graph.  Most targets have a one-to-one relationship with files but they can also represent directories, groups of targets that are useful to build together (e.g. the *all* targets in the root and other directories, multiple files that are built by a single invocation of a tool, etc).

Targets are created by passing an identifier to one of the target creation functions `forge:SourceFile()`, `forge:File()`, or `forge:Target()` to create targets representing source files, intermediate files, or targets that determine their filename after creation or don't bind to files at all.

Targets exist in a hierarchical namespace with the same semantics as operating system paths.  Targets have an identifier, a parent, and zero or more children.  Targets are referred to via `/` delimited paths by using `.` and `..` to refer to the current target and parent target respectively.

The identifier used to create a target is considered a relative path to the target to create.  The relative paths is considered relative to Forge's notion of the current working directory set to the path of the file currently being executed by Forge (e.g. the root build script of the currently executing buildfile).

The hierarchical namespace is similar but not identical to the hierarchy of directories and files on disk.  Targets are able to be bound to files on disk in quite separate locations from their location in the target namespace or even not bound to files at all.

Referring to a target with the same identifier always returns the same target.  This allows late binding in the case of depending targets that refer to their dependencies before those dependencies are fully defined.

Anonymous targets can be created using the `anonymous()` function to generate a unique identifier for the target instead of passing a specific identifier.

The order in which targets are built is specified implicitly by the dependencies between targets.  Dependencies of each target are built before the target itself.  Cyclic dependencies are lazily detected at build-time and generate a warning (but not an error).

Target paths and system paths always use `/` as a delimiter.  Convert paths to native paths prior to passing them to external tools if needed with the `native()` function.
