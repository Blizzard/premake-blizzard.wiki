Get the list of executables/dlls from a particular package.

```lua
function package:auto_bincopy(context)
```

### Example ###
```lua
local p = package.get('blz_concurrent')
if p then
   local bins = p.auto_bincopy(context)
end
```

### Parameters ###

context is the current premake 'context', typically 'cfg' or 'prj'.

### Applies To ###

'project' or 'config' configuration.

### Availability ###

Premake 5.0.0 or later.