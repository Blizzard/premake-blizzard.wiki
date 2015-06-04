Same as auto_bindirs, except it will return only the first entry as a string.

### Example ###
```lua
local p = package.get('blz_concurrent')
if p then
   local path = p.auto_binpath(context)
end
```

### Parameters ###

context is the current premake 'context', typically 'cfg' or 'prj'.

### Applies To ###

'project' or 'config' configuration.

### Availability ###

Premake 5.0.0 or later.