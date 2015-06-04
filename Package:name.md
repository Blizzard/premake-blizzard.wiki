get the name of a package

### Example ###
```lua
local p = package.get('blz_concurrent')
if p then
    print(p.name)
end
```

### Availability ###

Premake 5.0.0 or later.