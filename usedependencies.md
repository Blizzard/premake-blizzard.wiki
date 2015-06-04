Sets up both include and link dependencies to a set of packages.

```lua
usedependencies
{
    'Blizzard Standard Template Library'
}
```

here too you can use the filtering technique as is available in the [linkdependencies](linkdependencies), it will however only apply to the link portion of the import. Basically this keyword acts as if you called [includedependencies](includedependencies) and [linkdependencies](linkdependencies) individually.

### Parameters ###

A table of package names

### Applies To ###

Any configuration

### Availability ###

Premake 5.0.0 or later.