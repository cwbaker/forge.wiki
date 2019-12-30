
# Functions

## File System Functions

### `cp` ( *source*, *destination* )

Copy a source file to a destination file.

### `exists` ( *path* )

Check whether or not the file or directory at path exists.  Returns true if 
path refers to an existing file or directory otherwise false.

### `find` ( *path* )

Recursively list the contents of path and any descended directories. If path
is relative then it is treated as being relative to the current working 
directory.  The directory passed in is assumed to be a directory and its 
contents returned as an iterator.  Glob patterns are not used - any filtering
based on pattern matching must be done by the caller as each entry in the 
directory tree is returned.

### `is_directory` ( *path* )

Check whether or not path is a directory.  Returns true if path is a directory
otherwise false.

### `is_file` ( *path* )

Check whether path is a file.  Returns true if path is a file otherwise false.

### `ls` ( *path* )

List the contents of path (which is assumed to be a directory).  If path is 
relative then it is treated as being relative to the current working 
directory.  The directory passed in is assumed to be a directory and its 
contents returned as an iterator.  Glob patterns are not used - any filtering
based on pattern matching must be done by the caller as each entry in the 
directory is returned.

### `mkdir` ( *path* )

Make the directory path.  If path is relative it is treated as being relative
to the current working directory.  Any intermediate directories specified in
the directory passed in that do not already exist are also created.

### `rm` ( *path* )

Remove a file.

### `rmdir` ( *path* )

Recursively remove a directory.  Recursively removes a directory and all of
its content.  Be careful!

### `touch` ( *path* )

Update the timestamp of the file at *path* to the current time.

## System Functions

### `execute` ( *command*, *arguments*, *filter* )

Executes *command* passing *arguments* as the command line and optionally using *filter* to process the output. 

The command will be executed in a thread and processing of any jobs that can be performed in parallel continues.  Returns the value returned by command when it exits.  The *filter* parameter is optional and can be nil to pass the output through to the console unchanged.

### `forge_hooks_library` ()

Returns the currently set Forge hooks library.

### `getenv` ( *name* )

Get the value of an environment attribute.  If the environment attribute doesn't exist then this function returns nil.

### `hash` ( *table* )

Calculate the order independent hash of the fields in *table*.

### `operating_system` ()

Return a string that identifies the operating system that the build tool is being run on - "linux", windows", or "macos".

### `print` ( *text* )

Print *text* to stdout.

### `set_forge_hooks_library` ( *forge_hooks_library* )

Set the path to the *Forge* hooks library.  The default is *libforge_hooks.so* on Linux, *forge_hooks.dylib* on macOS, and *forge_hooks.dll* on Windows all within the same directory as the running *Forge* executable.

Pass an empty string in *forge_hooks_library* to disable the use of hooking open calls to trace dependencies when executing external processes.

### `sleep` ( *duration* )

Do nothing for *duration* milliseconds.

### `ticks` ()

Return the number of ticks elapsed since *Forge* was started.

## Path and String Functions

### `absolute` ( *path*, [*working_directory*] )

Convert path into an absolute path by prepending *working_directory* or the 
current working directory if *working_directory* is not specified.  If the 
path is already absolute then it is returned unchanged.

### `basename` ( *path* )

Return the basename of *path* (everything except for the extension of which 
the dot "." is considered part, i.e. the dot "." is not returned as part of 
the basename).

### `branch` ( *path* )

Return all but the last element of *path*.

### `extension` ( *path* )

Return the extension of *path* (including the dot ".").

### `home` ( [*path*] )

Convert path into a directory relative to the current user's home directory.
If path is omitted then the current user's home directory is returned.

### `initial` ( [*path*] )

Convert path into a directory relative to the directory that the build tool
was invoked from.  If path is omitted then the initial directory is returned.

### `is_absolute` ( *path* )

Check whether or path is absolute.  Returns true if *path* is absolute 
otherwise false.

### `is_relative` ( *path* )

Check whether or path is relative.  Returns true if *path* is relative 
otherwise false.

### `leaf` ( *path* )

Return the last element of *path*.

### `lower` ( *value* )

Convert value to lower case.  Returns *value* converted to lower case letters.

### `native` ( *path* )

Return *path* converted into its native equivalent.

### `relative` ( *path*, [*working_directory*] )

Convert *path* to be relative to *working_directory* or relative to the 
current working directory if *working_directory* is not specified.  If 
*path* is already relative then it is returned unchanged.

### `root` ( [*path*] )

Convert *path* to be relative to the root directory.  That is the directory containing the `forge.lua` file that was found in when searching up from the initial directory.  If *path* is omitted then the root directory is returned.

### `upper` ( *value* )

Return *value* converted to upper case letters.

## Working Directory Functions

### `cd` ( *path* )

Change the current working directory to *path*.  If *path* is relative it is treated as being relative to the current working directory.

### `popd` ()

Pop the current working directory and restore the working directory to the working directory saved by the most recent call to `pushd()`.  If the current working directory is the only directory on the directory stack then this function silently does nothing.

### `pushd` ( *path* )

Push the current working directory (so that it can be returned to later by calling `popd()`) and set the new current working directory to *path*.  If *path* is relative it is treated as being relative to the current working directory.

### `pwd` ()

Return the current working directory.  This is Forge's internal current working directory which defaults to the directory containing the currently processed buildfile or the root build script.

## Graph Functions

### `add_target` ( [*id*], [*target_prototype*], [*table*] )

Create or return an existing target.

The *id* parameter specifies a target path that uniquely identifies the target to create or return.  If *id* specifies a relative path then it is considered relative to the current working directory.  If *id* is the empty string or nil then an anonymous target is created using a unique identifier to create a target in the current working directory.

The _target_prototype_ parameter specifies the target prototype to use when creating the target.  It is an error for the same target to be created with more than one target prototype.  If the _target_prototype_ parameter is omitted or nil then a target without any target prototype is created.

The _table_ parameter specifies the table to use to represent the target in the Lua virtual machine.  If the _table_ parameter is omitted or nil then an empty table is created and used.

### `add_target_prototype` ()

Add a target prototype for use in this dependency graph.

### `anonymous` ()

Generate an anonymous identifier that is unique within the current working directory.

### `buildfile` ( *path* )

Load a Forge buildfile from *path*.

### `clear` ()

Clear the dependency graph.  This removes all targets, target prototypes, and resets all anonymous counters.  The filename of the cache file is preserved so that the graph can still be saved without being loaded again (attempting to load a graph is the only way to set the filename that graph will be saved to).

### `current_buildfile` ()

Return a target that represents the currently processed buildfile.  Add this target as a dependency of another target to rebuild the dependending target when the buildfile changes.

### `find_target` ( *id* )

Find the target whose identifier matches *id*.  If *id* is a relative path then it is treated as being relative to the current working directory.

### `load_binary` ( *path* )

Load a previously saved dependency graph from *path*.

### `save_binary` ( *path* )

Save the current dependency graph to *path*.

### `postorder` ( *visitor*, [*target*] )

Perform a postorder traversal of targets calling the *visitor* function for each target visited.  Returns the number of visited targets that failed because they generated an error during their visitation.

### `print_dependencies` ( [*target*] )

Print the dependency tree of targets.  If *target* is nil then dependencies from the entire dependency graph are printed otherwise dependencies are recursively printed from *target*.

### `print_namespace` ()

Print the namespace of targets in the dependency graph.  If *target* is nil then the namespace of the entire dependency graph is printed otherwise only targets that are descended from *target* are printed.

### `wait` ()

Wait for all currently executing processes to finish.  Not generally outside of waiting for processes executed to read back configuration settings to complete before attempting to use those settings.

### `working_directory` ()

Return a target representing the current working directory.  Depend on this target to force a rebuild when the contents of the working directory change, e.g. when you're building based on directory scanning.
