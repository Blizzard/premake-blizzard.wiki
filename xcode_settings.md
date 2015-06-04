Specifies Xcode-specific build settings.

```lua
xcode_settings {
	MACOSX_DEPLOYMENT_TARGET = 10.7,
	LD_NO_PIE = true,
	INFOPLIST_FILE = '%{products_dir}/ProductResources/$(TARGET_NAME)Info.plist'
}
```

### Parameters ###

A table of key-value pairs. These pairs will be emitted as build settings on the active configuration. Refer to Apple's [Xcode Build Setting Reference](https://developer.apple.com/library/mac/documentation/DeveloperTools/Reference/XcodeBuildSettingRef/) for details.

Keys must be strings, which will be passed to Xcode unprocessed.

Values can be of any type. Strings that are paths will be converted to absolute paths. Boolean values will be converted to the strings `YES` or `NO`. Lists are properly handled.

Both keys and values are subject to token replacement.

### Applies To ###

Solutions, projects, and configurations.

### Availability ###

Premake 5.0.0 or later.