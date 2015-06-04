The official API Reference can be found [here](https://github.com/premake/premake-core/wiki/Project-API), which will give you the majority of available Premake keywords. And since Premake is entirely based on Lua you can also use the full Lua API as well as some [additional](https://github.com/premake/premake-core/wiki/Lua-Library-Additions) Lua functions that Premake adds.

Apart from those API's, our blizzard module adds some other Project API's to support our package management system.

---

* import
* includedependencies
* linkdependencies
* usedependencies
* bindirdependencies
* copybindependencies
* importlibfilter
* prebakefiles

---

* package.get
* package.current
* package:name
* package:id				
* package:variants		
* package:auto_includes	
* package:auto_links		
* package:auto_libdirs	
* package:auto_bindirs	
* package:auto_bincopy	
* package:auto_binpath	
* package:auto_includepath

---

* cache.folders
* cache.location_override
* cache.package_hostname

---

* xcode_settings
* xcode_filesettings
* xcode_resources
* xcode_weaklinks
* xcode_frameworkdirs
* xcode_runpathdirs
