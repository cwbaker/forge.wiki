
## Prototypes

Prototypes define the actions taken to build a target when it is outdated.  They can also provide hooks into target creation from buildfiles, dependencies being added, and cleaning a target if simply deleting the built file is not sufficient.

Prototypes are to targets as classes are to objects in languages like C++, C#, and Java.  If you're familiar with dynamic, prototype based languages like Lua or JavaScript then Forge's prototypes really are prototypes being used to define target behavior.

The relationship between a prototype and a target is implemented using Lua's prototype based inheritance so the analogy with classes and objects in C++ and Java isn't strictly true.  The prototype based inheritance is thus more like prototypes in Javascript or Self languages.

Create a prototype by calling `forge:TargetPrototype()` and passing the name of the target prototype.  Functions are then defined on the returned target prototype to specify the actions to take when targets using that prototype are visited in a traversal.

Two functions, `create()` and `depend()`, have special meaning.  These two functions are used outside of a traversal to dispatch calls made to the target prototype to create a target and to the target to add dependencies.

The `create()` function is called whenever a target for that target prototype is created by calling the target prototype table returned from `build.TargetPrototype()`.  The first parameter to this function is the settings at the top of the settings stack and all subsequent arguments are forwarded from the call. 

The `depend()` function is called whenever a call is made on a target for that target prototype.  This is typically used to capture the use of calls of the form *target* **{** *dependencies* **}** used to add dependencies or further define a target.  The first parameter to this function is the target and all subsequent arguments are forwarded from the call.

Other functions defined on a prototype are used when making traversals over the dependency graph.  The `forge:visit()` function takes the name of a function to call when visiting a target in the graph.  Any targets that provide that function through their target prototypes are visited by having that function called. 

Not all targets have a prototype that defines their behavior.  Targets without prototypes are typically source files that aren't updated by the build system but do need to be tracked in order to determine when intermediate files that depend on them are outdated.

Using prototypes is the only way to associate functions with targets and have them saved and loaded to and from the dependency graph correctly.  The  serialization code does not save or load functions or closures.  The relationship between a target and its prototype relationship is serialized correctly and is maintained across a save and load of the dependency graph.

The `Directory` prototype is a good example of a simple target that overrides the default behaviour for create, build, and clean actions.

### Creating Prototypes

~~~lua
local Directory = forge:TargetPrototype( 'Directory' );

function Directory.create( toolset, identifier )
    local target = toolset:Target( toolset:interpolate(identifier), Directory );
    target:set_filename( target:path() );
    target:set_cleanable( true );
    return target;
end

function Directory.build( toolset, target )
    mkdir( target );
end

function Directory.clean( toolset, target )
end

return Directory;
~~~

The prototype is created with a call to `forge:TargetPrototype()` passing the name of the prototype to create.  Prototype names should be unique as it makes debugging and understanding a project's dependency graph easier.

The create action is called when the `Directory` prototype is used to create a target when a call such as `toolset:Directory(identifier)` is made.  The `toolset` and `identifier` arguments are forwarded through to `Directory.create()`.

The build action is called when running a build and the directory is determined to be outdated.  This simply uses the built-in `mkdir()` function to create a directory.  The `toolset` parameter is the same toolset that was used to create the directory target.  The `target` is the target that represents the directory that needs to be built.

The clean action is called when running the clean command.  The clean action here does nothing so that running the clean command will remove files generated during the build but not directories.

Directories don't often appear directly in buildfiles.  Usually they are implicitly created and added as ordering dependencies of other built files.  That way any directories that files will be built into are created before files are built to them.

The `Directory` prototype is returned at the end of the script.  This is the value that is returned from the `require()` call that is used to load the prototype often used as `toolset.Directory = require 'forge.Directory';`.

### File Prototypes

The `Copy` prototype provided by *Forge* is a very simple prototype that only defines a build action:

~~~lua
local Copy = forge:FilePrototype( 'Copy' );

function Copy.build( toolset, target )
    rm( target );
    cp( target, target:dependency() );
end

return Copy;
~~~

The `forge:FilePrototype()` is a special short-hand that provides a create function on the prototypes that it returns.  That create function creates a target in the same way as the directory example above adding the directory that contains the file as an ordering dependency.

### Create

~~~lua
function Target.create( toolset, identifier, target_prototype )
    local target = add_target( toolset, identifier, target_prototype, hash(toolset.settings) );
    target.settings = toolset.settings;
    return target;
end
~~~

### Depend

~~~lua
function Target.depend( toolset, target, dependencies )
    assert( type(dependencies) == 'table', 'Target.depend() parameter not a table as expected' );
    toolset:merge( target, dependencies );
    for _, value in forge:walk_tables(dependencies) do 
        local source_file = toolset:SourceFile( value );
        target:add_dependency( source_file );
    end
end
~~~

### Build

### Clean
