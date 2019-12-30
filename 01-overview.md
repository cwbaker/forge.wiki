
# Overview

- Forge is a Lua scriptable build tool that tracks dependencies between files, uses relative timestamps to determine which are out of date, and carries out actions to bring those files up to date

## Motivation/Philosophy

- Inspired by the [Quest for the Perfect Build System](http://gamesfromwithin.com/the-quest-for-the-perfect-build-system) blog posts from [Games from Within](http://gamesfromwithin.com/) by Noel Llopis.

- I setup builds with GNU Make initially.  This was okay but I ended up depending on a few Unix based tools that weren't readily available on Windows.

- I moved to Jam after reading the *Quest for the Perfect Build System*.  This was better, I didn't depend on any Unix based tools, but I found Jam forced me to setup a dependency anytime I wanted to do anything and I never really got used to its custom language.

- While learning Lua I developed the idea that a build system based on a dependency graph with Lua objects as nodes and the ability to make custom traversals over the graph calling different methods (e.g. `build`, `clean`, `document`, etc) to carry out different build actions.

- This appealed because, in both GNU Make and Jam, I'd spent a fair amount of effort adding phony targets and dependencies in order to implement cleaning and to generate documentation.

- That was the birth of the project, the other two guiding ideas at that point were that the build should be fast (i.e. less than two seconds for anything I was building) and easy to configure and customize.

- The ability to make custom traversals calling different methods hasn't really turned out to be all that exciting.  The feature is still there but has never been used to implement anything other than build and clean passes and the clean pass could be made automatically.

- I believe that the speed and simplicity goals are reasonably well met.  I certainly think that the Lua based domain language that has evolved has worked out very well.  I'd say it's well worth looking at and would be useful as a front-end to many build tools (e.g. *Premake* or something similar generating *Ninja* files or perhaps a Python equivalent in *Meson* to generate *Ninja* files).

- If you like simplicity, speed, customizable, and integrated tools then you might like to give *Forge* a go.

## Concepts/Glossary

- Targets are the nodes in the dependency graph.  Usually, though not always, targets represent files in the file system.

- Prototypes associate targets with the Lua functions that determine what happens when a target is created, when dependencies are added, and when a target is built.

- Elements provide the ability to generate targets from the Lua-based domain specific language used to define a dependency graph.  For example generating output filenames by pattern matching and substituting input filenames, grouping multiple targets for a single invocation of a tool, or grouping multiple targets within a directory for Java-style tools that build entire directories.

- Toolsets are sets of variables and prototypes that provide a configuration and a convenient, largely declarative domain language for specifying the dependency graph.

- Modules package prototypes and toolsets into resuable parts that add support for different compilers, platforms, and tools (e.g. Clang, GCC, Mingw, and Microsoft Visual C++, support for building Android and/or iOS apps, and other builds like generating parsers, building assets for video games).

- The root build script, *forge.lua*, marks the root directory of the project and is executed to load and configure the modules and toolsets available when defining the dependency graph and building the project.

- Buildfiles provide re-usable definitions of portions of the dependency graph using Lua's convenient syntactic sugar and the interface provided by the toolsets registered by the root build script.
