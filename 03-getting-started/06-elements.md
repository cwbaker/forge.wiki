 
## Elements

Elements provide pattern and group style features within the domain specific language used in buildfiles.

The basic form of an element is three nested functions.  The outer function defines and returns the element function, the element function typically accepts an identifier-like string and returns the dependency function, the dependency function accepts dependencies in the form of a Lua table.

In `forge:PatternElement()` the outer function optionally accepts a prototype or function to create targets, a replacement modifier, and pattern defaulting to `Toolset.File()`, `Toolset.interpolate()`, and a pattern that splits input strings into path, basename, and extension elements.

The element function accepts a replacement string that is passed through the replacement modifier (e.g. interpolated through `Toolset.interpolate()` by default) then returns the dependency function.

The dependency function accepts a table of dependencies that it walks to find input filenames for the targets to generate.  The output filenames are generated using Lua's `string.gsub()` on the root relative path to the source file with the pattern and replacement string generated previously.

Input paths are converted to root relative so that patterns can be used to generate object paths that are unique in the source tree while only needing to specify basenames with the buildfiles.  

For example when building the debug variant of the Forge executable from the buildfile *src/forge/forge/forge.forge* with GCC.  See *src/forge/lua/forge/cc/gcc.lua* and *src/forge/forge/forge.forge* for the full versions of the following abridged snippets:

The definition of `forge:PatternElement()` used to add pattern matching target generation to the buildfile domain language:

~~~lua
function forge:PatternElement( target_prototype, replacement_modifier, pattern )
    local target_prototype = target_prototype or forge.Toolset.File;
    local replacement_modifier = replacement_modifier or forge.Toolset.interpolate;
    local pattern = pattern or '(.-([^\\/]-))%.?([^%.\\/]*)$';
    return function( toolset, replacement )
        local targets = {};
        local replacement = replacement_modifier( toolset, replacement );
        return function( dependencies )
            local attributes = toolset:merge( {}, dependencies );
            for _, filename in forge:walk_tables(dependencies) do
                local source_file = toolset:SourceFile( filename );
                local identifier = root_relative( source_file ):gsub( pattern, replacement );
                local target = target_prototype( toolset, identifier );
                target:add_dependency( source_file );
                toolset:merge( target, attributes );
                table.insert( targets, target );
            end
            return targets;
        end
    end    
end
~~~

~~~lua
-- From src/forge/lua/forge/cc/gcc.lua
local Cxx = forge:FilePrototype( 'Cxx' );
toolset.Cxx = forge:PatternElement( Cxx, gcc.object_filename );
~~~

~~~lua
-- From src/forge/forge/forge.forge
forge:Cxx '${obj}/%1' {
    -- ...
    'Arguments.cpp',
    'Context.cpp',
    'Executor.cpp',
    -- ...
};
~~~

- `${obj}/%1` is replaced with *${obj}/%1.o* by `gcc.object_filename()`
- *Arguments.cpp* expands to *src/forge/forge/Arguments.cpp* by `root_relative()`
- `string.gsub()` gives *${obj}/Arguments.o* by replacing `%1` with basename
- `${obj}/Arguments.o` is interpolated to *obj/cc_debug_x86_64/Arguments.o* in `forge:FilePrototype()`

The same process is repeated for *Context.cpp*, *Executor.cpp*, and the other filenames listed in the buildfile.
