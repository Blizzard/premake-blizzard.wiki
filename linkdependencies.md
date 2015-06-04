Setup library dependencies to a set of packages.

The simple form will just import any lib that is part of a package.
```lua
linkdependencies
{
    'Blizzard Standard Template Library'
}
```

The complex form allows you to filter for specific libraries.
```lua
linkdependencies
{
    ['DirectX SDK'] = { 'd3d9', 'd3dx9' }
}
```

Both forms can be combined in a single table
```lua
linkdependencies
{
    'Blizzard Standard Template Library',
    ['DirectX SDK'] = { 'd3d9', 'd3dx9' }
}
```

More is explained about that [here](Packages#using-packages)

### Parameters ###

A list of package names, or a table of tables...

### Applies To ###

Any configuration

### Availability ###

Premake 5.0.0 or later.