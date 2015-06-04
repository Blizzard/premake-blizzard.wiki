Blizzard's version of premake adds package management to the system. It allows us to pull packages from a shared global repository during a premake project generation step. For this a set of keywords were added to the premake API that allows you to specify package versions to be used and organize dependencies.

## Using packages
Using a package start with importing a particular version that you'd like to use for the project.

    import
    {
        ['Blizzard Standard Template Library'] = '0.1',
        ['blz_concurrent'] = '1.0',
    }

Because this is a lua table, which is simple a hashmap, the order is not guaranteed to be the order in which you declare packages. In general the order isn't all that important, so this is not a big problem, however when order is required you can achieve this by having multiple import blocks like so.

    import { ['sc2_config'] = '0.1' }
    import
    {
        ['Blizzard Standard Template Library'] = '0.1',
        ['blz_concurrent'] = '1.0',
    }

this will force the sc2_config package to be imported and initialized first, before the other two packages.

Once imported you can start using the package in a project. For example you can use

    includedependencies
    {
        'Blizzard Standard Template Library'
    }

to a project, to tell premake that you depend on a particular package's "include" folder. Premake will then download appropriate configurations for the imported package and search for it's include folders, which it will then add to the include paths of your project.

Similarly you can add dependencies to a package its libraries, or if a package builds from source setup a link dependency in the project by using the linkdependencies keyword.

    linkdependencies
    {
        'Blizzard Standard Template Library'
    }

or if you want to use the shortcut, and do both at the same time

    usedependencies
    {
        'Blizzard Standard Template Library'
    }


