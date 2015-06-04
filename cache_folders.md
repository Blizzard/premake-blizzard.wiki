Allows you to specify what search folders the package manager can use to search for local versions of a package. The package manager uses a first hit approach, and the order you specify is preserved.

### Example ###
```lua
cache.folders = { 'foo', 'bar' }
```

### Applies To ###

global scope, and should typically only be set once in your startup script.

### Availability ###

Premake 5.0.0 or later.