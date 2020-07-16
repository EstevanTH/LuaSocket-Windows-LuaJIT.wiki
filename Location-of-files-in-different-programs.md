# OBS Studio

In [OBS Studio](https://obsproject.com/docs/scripting.html) (x86-64 variant), I suggest the following locations:

- `<installation_directory>\bin\64bit\lua\ltn12.lua`
- `<installation_directory>\bin\64bit\lua\mime.lua`
- `<installation_directory>\bin\64bit\lua\socket.lua`
- `<installation_directory>\bin\64bit\lua\socket\ftp.lua`
- `<installation_directory>\bin\64bit\lua\socket\headers.lua`
- `<installation_directory>\bin\64bit\lua\socket\http.lua`
- `<installation_directory>\bin\64bit\lua\socket\smtp.lua`
- `<installation_directory>\bin\64bit\lua\socket\tp.lua`
- `<installation_directory>\bin\64bit\lua\socket\url.lua`
- `<installation_directory>\bin\64bit\mime\core.dll`
- `<installation_directory>\bin\64bit\socket\core.dll`

To sum up:

- `.lua` files are located in `<installation_directory>\bin\64bit\lua\` and their subdirectories.
- `.dll` files are located in `<installation_directory>\bin\64bit\` subdirectories.

# Garry's Mod

Unfortunately, standard Lua binary modules cannot be loaded in [Garry's Mod](https://wiki.facepunch.com/gmod/) because it uses an alternate Lua binary module implementation.

**This LuaSocket build does not work in Garry's Mod!** Please see [the `HTTP()` function](https://wiki.facepunch.com/gmod/Global.HTTP) and [the `http` library](https://wiki.facepunch.com/gmod/http) instead.

The `.lua` files still can be loaded, but they will error as the `.dll` modules they depend on fail to load. Here are the modifications I had to do in order to make them load properly (just for reference):

The module inclusion does not support the hierarchical structure. Files need to be renamed & placed like so:

- `<installation_directory>\garrysmod\lua\includes\modules\ltn12.lua`
- `<installation_directory>\garrysmod\lua\includes\modules\mime.lua`
- `<installation_directory>\garrysmod\lua\includes\modules\socket.lua`
- `<installation_directory>\garrysmod\lua\includes\modules\socket.ftp.lua`
- `<installation_directory>\garrysmod\lua\includes\modules\socket.headers.lua`
- `<installation_directory>\garrysmod\lua\includes\modules\socket.http.lua`
- `<installation_directory>\garrysmod\lua\includes\modules\socket.smtp.lua`
- `<installation_directory>\garrysmod\lua\includes\modules\socket.tp.lua`
- `<installation_directory>\garrysmod\lua\includes\modules\socket.url.lua`
- `<installation_directory>\garrysmod\lua\bin\gmsv_mime.core_win32.dll` (prefix for a server-side Lua binary module)
- `<installation_directory>\garrysmod\lua\bin\gmsv_socket.core_win32.dll` (prefix for a server-side Lua binary module)

In addition, all `.lua` files must have their inclusion of built-in Lua modules edited like so:

- Replace `require("table")` with `_G["table"]`
- Replace `require("string")` with `_G["string"]`
- Replace `require("math")` with `_G["math"]`
- Replace `require("coroutine")` with `_G["coroutine"]`
- Replace `require("os")` with `_G["os"]`