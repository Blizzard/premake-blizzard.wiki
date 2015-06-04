Specifies Xcode-specific file settings. This is not common.

```lua
filter { 'files:**.mig' }
	xcode_filesettings {
		ATTRIBUTES = {
			'Client',
			'Server'
		}
	}
```

### Parameters ###

A table of key-value pairs. Keys must be strings; values can be of any type. There is no official documentation of valid keys and values.

The Xcode back-end emits these as members of a settings dictionary on a PBXBuildFile, similar to the following:

```
FFF9D3A9694E3B9926CE86C0 /* MachExceptionDef.mig in Sources */ = {
	isa = PBXBuildFile;
	fileRef = 0427364F1D55BD7354AA90AF /* MachExceptionDef.mig */;
	settings = {
		ATTRIBUTES = (
			Client,
			Server,
		);
	};
};
```

### Applies To ###

Solutions, projects, and configurations. One or more files should be selected by a filter prior to using this API.

### Availability ###

Premake 5.0.0 or later.