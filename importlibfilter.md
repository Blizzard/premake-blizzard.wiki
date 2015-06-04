Provide a global import filter, which is useful if you have multiple projects all depending on the same package that all require the same filter.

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

### Parameters ###

A table of package name / filters pairs.

### Applies To ###

global scope.

### Availability ###

Premake 5.0.0 or later.