Get the list of 'bin' folders from a particular package.

```lua
function package:auto_bindirs(context)
```

### Example ###
```lua
local p = package.get('blz_concurrent')
if p then
   local bindirs = p.auto_bindirs(context)
end
```

### Parameters ###

context is the current premake 'context', typically 'cfg' or 'prj'.

### Applies To ###

'project' or 'config' configuration.

### Availability ###

Premake 5.0.0 or later.