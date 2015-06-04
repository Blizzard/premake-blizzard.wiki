Specifies runtime library search paths for the executable.

```lua
xcode_runpathdirs {
	'@exexcutable_path/../libraries'
}
```

### Parameters ###

A list of search paths. These paths are used by the executable to locate shared libraries at runtime.

### Applies To ###

Project configurations.

### Availability ###

Premake 5.0.0 or later.