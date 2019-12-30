
## Toolset

### Toolset:create( settings )

### Toolset:clone( settings_to_apply )

### Toolset:inherit( settings )

### Toolset:append( values, value )

Append values from *value* to *values*.

### Toolset:merge( destination, source )

Merge fields with string keys from *source* to *destination*.

### Toolset:defaults( destination, source )

Set fields in that aren't set in *destination* to values in *source*.

### Toolset:copy_settings( destination, source )

### Toolset:interpolate( template, variables )

GNU Make like string substitution.

### Toolset:dependencies_filter( target )

Add dependencies detected by the injected build hooks library to *target*.

### Toolset:filenames_filter( target )

Add dependencies detected by the injected build hooks library to *target*.

### Toolset:platform_matches( ... )

### Toolset:obj_directory( target )

Convert a target into the object directory that it should build to.

### Toolset:cpdir( destination, source, settings )

Recursively copy files from *source* to *destination*.

### Toolset:which( filename, paths )

Find first existing file named *filename* in *paths*.

The *filename* variable is interpolated and any variables referenced with the `${}` syntax are expanded.  See `Toolset:interpolate()` for details.

Searching is not performed when *filename* is absolute path.  In this case *filename* is returned immediately only if it names an existing file.

The *paths* variable can be a string containing a `:` or `;` delimited list of paths or a table containing those paths.  If *paths* is nil then its default value is set to that returned by `os.getenv('PATH')`.

Returns the first file named *filename* that exists at a directory listed in *paths* or nothing if no existing file is found.

### Toolset:configure( module, identifier )

### Toolset:all( dependencies )

Get the *all* target for the current working directory adding any targets that are passed in as dependencies.

### Toolset:File( identifier, target_prototype )

The *File* target prototype defines a generated file.  It doesn't generally 
appear in buildfiles but is used by the build system to expand other targets
during the "load", "static_depend", and "depend" passes.

### Toolset:SourceFile( identifier )

The *SourceFile* target prototype defines a source file that must exist.  It 
doesn't generally appear in buildfiles but is used by the build system to 
expand other targets during the "load", "static_depend", and "depend" passes.

The *HeaderFile* target prototype defines a header file (or source file that 
doesn't need to exist).  It doesn't generally appear in buildfiles but is used
by the build system to expand other targets during the "load", 
"static_depend", and "depend" passes.

### Toolset:SourceDirectory( identifier )

### Toolset.Target( identifier, [target_prototype] )

### Toolset.Directory( identifier )

### Toolset.Copy( pattern )

### Toolset.CopyDirectory( identifier )

return Toolset;
