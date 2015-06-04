Blizzard's version of premake adds package management to the system. It allows us to pull packages from a shared global repository during a premake project generation step. For this a set of keywords were added to the premake API that allows you to specify package versions to be used and organize dependencies.

## Using packages
Using a package start with importing a particular version that you'd like to use for the project.

```lua
    import
    {
        ['Blizzard Standard Template Library'] = '0.1',
        ['blz_concurrent'] = '1.0',
    }
```

Because this is a lua table, which is simple a hashmap, the order is not guaranteed to be the order in which you declare packages. In general the order isn't all that important, so this is not a big problem, however when order is required you can achieve this by having multiple import blocks like so.

```lua
    import { ['sc2_config'] = '0.1' }
    import
    {
        ['Blizzard Standard Template Library'] = '0.1',
        ['blz_concurrent'] = '1.0',
    }
```

this will force the sc2_config package to be imported and initialized first, before the other two packages.

Once imported you can start using the package in a project. For example you can use

```lua
    includedependencies
    {
        'Blizzard Standard Template Library'
    }
```

to a project, to tell premake that you depend on a particular package's "include" folder. Premake will then download appropriate configurations for the imported package and search for it's include folders, which it will then add to the include paths of your project.

Similarly you can add dependencies to a package its libraries, or if a package builds from source setup a link dependency in the project by using the linkdependencies keyword.

```lua
    linkdependencies
    {
        'Blizzard Standard Template Library'
    }
```

or if you want to use the shortcut, and do both at the same time

```lua
    usedependencies
    {
        'Blizzard Standard Template Library'
    }
```

You can also set up filters for libs, the easy way to do this is by using the following syntax

```lua
    linkdependencies
    {
        ['DirectX SDK'] = { 'd3d9', 'd3dx9' }
    }
```

The above basically says, link against the DirectX SDK, but only to the d3d9 and d3dx9 libraries. Not that the strings in the filter table are actual 'regex' expressions, so in the above case if there are any other libraries in the DirectX SDK package that contain the words 'd3d9' or 'd3dx9' it will also match and hence link against those libraries. This can be easy prevented for example by using '^d3d9.lib' instead. In addition to a table of strings, you can also provide a table of callbacks, like so:

```lua
    function filterDirectX(link)
       return string.match(link, 'd3d9')
    end

    linkdependencies
    {
        ['DirectX SDK'] = { filterDirectX }
    }
```

And last but not least, you can provide a global import filter too, which is useful if you have multiple projects all depending on the same package that all require the same filter.

```lua
    local not_protobuf_lite = function(link)
        return string.match(link, 'libprotobuf') and not string.match(link, 'libprotobuf%-lite')
    end
 
    importlibfilter
    {
        ["libunwind"] = {'*', 'unwind%-x86_64'}, --on linux these special libs need to link last
        ["Blizzard Protocol Buffers"] = { not_protobuf_lite }, --only need this lib
    }
```

## Creating a package
If your package needs to execute some premake script on import you can include a premake5-package.lua script in the root of your package archive. Only the premake5-package.lua in the 'noarch' or 'universal' package archive will be executed, since those are the only two imported during an 'import'.

Each premake5-package.lua is loaded and expected to return a function that the package manager can execute at the right time. A well-formed premake5-package.lua has at least the following bit of code in it.

```lua
    return function(operation)
        if operation == 'project' then 
        end
    end
```

The operation argument specifies at what stage the package is being used, currently 'operation' will only ever be 'project', which is called during an 'import'. 

Whatever you put inside of the if statement is entirely up to you, but you have the entire premake API to your disposal, so something as simple as 

```lua
    return function(operation)
        if operation == 'project' then 
            package.current.links = { 'mypackage' }

            project 'mypackage'
                kind 'StaticLib'
                files { '**.cpp' }
        end
    end
```

will create a package that builds itself when you import it, and the 'package.current.links' directive tells the package manager that this package is producing a library that I can depend on. 

Now there is some additional things to make sure the project gets put in the right folder etc, so just for reference here is the full script for 'blz'

```lua
    local blz_project = function()
        package.current.links = { 'blz' }

        project 'blz'
            kind 'StaticLib'

            targetdir ( bnet.lib_dir )
            objdir ( path.join(bnet.obj_dir, 'blz') )
            location ( path.join(bnet.projects_dir, 'packages') )

            warnings 'Off'

            includedirs { 'include' }

            files { 'include/**.h', 'src/**.cpp' }
    end

    local cwd = os.getcwd()
    return function(operation)
        if operation == 'project' then
            os.chdir(cwd)
            blz_project()
        end
    end
```

Some of the 'cruft' here is definitely a work in progress and may be simplified in the future. In particular the os.chdir, etc is just somewhat silly but currently very important.

### advanced package thingies..
By default the package manager relies on a particular layout. header files are expected in the 'include' folder of  package, libraries can be found in the 'libs' folder, and dlls and exes in the 'bin' folder. But sometime a package just doesn't follow any of those standards. So in order to tell the package manager that you have a layout that is entirely not according to the expected standards you can override it with the following directives.

```lua
        package.current.links = { 'blz' }
```

We've already seen this one in our package that we build from source, we needed it because there is not 'lib' folder for such a package, but we still want to export a particular link dependency. Obviously for a package that does have libs, but in a completely different folder you can specify the libraries explicitly with the same directive.

```lua
        package.current.includes = { 'foo', 'bar' }
```

Say for example your package has a foo and bar folder, and both contain header files that should be easy to include. Instead of reorganizing your folder structure you can simply override the default behavior of the package manager, and explicitly reference the include folders that needs to be exported. When a user now uses an 'includedepenendies' with your package in it, that user now gets the foo and bar folders added to its include paths, instead of the 'include' folder.

```lua
        package.current.bindirs = { 'foo', 'bar' }
```

Same applies to the 'bin' folder.

