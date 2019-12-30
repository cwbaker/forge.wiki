## Dependency Graph

### Traversal

Targets and dependencies provide the dependency graph with structure, target prototypes associate actions and behavior with targets, and traversals provide the correct order for those actions to be carried out.

- Postorder traversal visits each target's dependencies before it visits that target.  This ordering ensures that dependencies are built before the targets that depend on them.

- Targets are guaranteed to only be visited once per traversal even if they are depended upon by more than one depending target.

- Cyclic references are quietly ignored.

### Binding

- The bind pass is a special case postorder traversal in which targets are bound to files and their dependencies.  Binding determines whether or not targets are outdated with respect to their dependencies.

- Targets can be bound to zero or more files.  It is usual for targets to only be bound to one file.

- Binding provides targets with timestamps, last write times, and determines whether the target has changed since the build system last checked by considering the file(s) that they are bound to and the targets that they depend on.

- Targets that aren't bound to files don't track last write time or changed status.  These targets exist solely to group other dependencies together in a convenient way.

- Targets that are bound to files that don't exist yet have their timestamp set to the latest possible time so that the target will always be newer than any targets that depend on it.

- Targets that are bound to existing directories and have no dependencies have their timestamp set to the earliest possible time so that targets that depend on them won't be considered outdated.  This behavior is to allow targets to depend on the directory that they will be generated into without being outdated based on the last write time of the directory.

- Targets that are bound existing files or directories with dependencies have their timestamp and last write time set to the last write time of the file.  Any targets that depend on this target will be outdated if they are older than this target.  Additionally if the last write time of the file or directory has changed from the last time the build system checked the target is marked as having changed.

- Targets that are bound to multiple files have their timestamp set to the latest last write time of any of the files and their last write time set to the earliest last write time of any of the files.  This combination covers the range of time represented by this target and interacts correctly with the outdated calculation and timestamp propagation that follows.

- Targets are bound to their dependencies after they have been bound to files.

- Binding a target to its dependencies sets the timestamp of the target to be the latest timestamp of any of its dependencies and its last write time.

- Targets that are bound to files are marked as being outdated if any of their dependencies have timestamps newer than the last write time of the target.  Targets that aren't bound to files are considered to be outdated if any of their dependencies are outdated.

### Execution

Be aware that the `execute()` function suspends execution of the Lua coroutine that it is called on and that this can lead to race conditions in the Lua scripts in much the same way that it does in other environments.

Take particular care when calling `execute()` to populate a shared structure during a preorder pass. The preorder traversal will generate multiple coroutines and those coroutines will run be scheduled to run according to the sequence and timings of the `execute()` calls.

When `execute()` is called as part of a postorder traversal to execute commands to build external files and the dependencies are expressed correctly then there should be no problems with race conditions.  Dependency based ordering and barriers ensure that races don't occur in during a traversal.

## Loading and Saving

The dependency graph can be saved and loaded to and from binary or XML files.  This is useful for caching implied dependencies to speed up incremental builds.  For example it is quite time consuming to scan C++ source files and headers for extra dependencies implied by include directives but once it has been done that graph can be saved to a file and reloaded again to recreate the same dependencies.  Only the C++ source files and headers that have changed since the graph was last saved need to be scanned again.

The boolean, numeric, string, and table values stored in Lua tables are saved and reloaded as part of the cache.  This includes correctly persisting cyclic relationships between tables.

Function and closure values are *not* saved.  This is generally not a problem because functions and closures are defined in target prototypes and the target prototype relationship of each target is preserved across a save and a load.

## Errors

Errors are reported by calling the `error()` function and passing a string that describes the error that has occured.  This displays the error message on the console and causes the current processing to fail.

Errors that occur while visiting a target mark the target and any dependent targets as failing.  The dependent targets are not visited (although an error message is displayed for each dependent target that is not visited).  Processing of other targets that aren't part of the same dependency chain continues.

## Debugging

Debugging the build system is possible by adding prints at appropriate places.  There are two functions, `forge:print_dependencies()` and `forge:print_namespace()`, that can be used to display the dependency graph and namespace respectively - this can be useful for tracking down why something is being built when it shouldn't and vice versa.

- It should be possible to debug Forge using ZeroBrane Studio but I need to specify the path to *mobdebug.lua* and statically link with the Lua socket library.
