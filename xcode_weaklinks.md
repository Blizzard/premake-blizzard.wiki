Specifies a set of dynamic libraries as optional.

```lua
links {
	'libMyWeakLib.dylib', -- set the link order
	'libMyNormalLib.dylib'
}
xcode_weaklinks {
	'libMyWeakLib.dylib' -- mark MyWeakLib as optional
}
```

### Parameters ###

A list of libraries; see the links command for details.

Note: This command does _not_ add new libraries to the links list. In order to provide the user with control over the link order, all libraries must be specified both as links _and_ as xcode_weaklinks.

### Applies To ###

Solutions, projects, and configurations.

### Availability ###

Premake 5.0.0 or later.