The official API Reference can be found [here](https://github.com/premake/premake-core/wiki/Project-API), which will give you the majority of available Premake keywords. And since Premake is entirely based on Lua you can also use the full Lua API as well as some [additional](https://github.com/premake/premake-core/wiki/Lua-Library-Additions) Lua functions that Premake adds.

Apart from those APIs, our blizzard module adds some other Project APIs to support our package management system.

---

* [import](import)
* [includedependencies](includedependencies)
* [linkdependencies](linkdependencies)
* [usedependencies](usedependencies)
* [bindirdependencies](bindirdependencies)
* [copybindependencies](copybindependencies)
* [importlibfilter](importlibfilter)
* [prebakefiles](prebakefiles)

---

* [package.get](package_get)
* [package.current](package_current)
* [package:name](package_name)
* [package:id](package_id)			
* [package:variants](package_variants)
* [package:auto_includes](package_auto_includes)
* [package:auto_links](package_auto_links)
* [package:auto_libdirs](package_auto_libdirs)
* [package:auto_bindirs](package_auto_bindirs)
* [package:auto_bincopy](package_auto_bincopy)
* [package:auto_binpath](package_auto_binpath)
* [package:auto_includepath](package_auto_includepath)

---

* [cache.folders](cache_folders)
* [cache.location_override](cache_location_override)
* [cache.package_hostname](cache_package_hostname)

---

* [bnet.build_custom_variant](bnet_build_custom_variant)
* [bnet.build_dir](bnet_build_dir)
* [bnet.obj_dir](bnet_obj_dir)
* [bnet.lib_dir](bnet_lib_dir)
* [bnet.bin_dir](bnet_bin_dir)
* [bnet.projects_dir](bnet_projects_dir)

---

The following APIs are specific to the xcode back-end and are not related to package management. Some of these may in the future be generalized to be recognized by other back-ends, such as the gmake back-end, by removing the xcode_ prefix.

* [xcode_settings](xcode_settings)
* [xcode_filesettings](xcode_filesettings)
* [xcode_resources](xcode_resources)
* [xcode_weaklinks](xcode_weaklinks)
* [xcode_frameworkdirs](xcode_frameworkdirs)
* [xcode_runpathdirs](xcode_runpathdirs)
