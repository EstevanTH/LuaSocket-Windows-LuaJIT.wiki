# OBS Studio

In OBS Studio (x86-64 variant), I suggest the following locations:

- `<installation_directory>\bin\64bit\lua\ltn12.lua`
- `<installation_directory>\bin\64bit\lua\mime.lua`
- `<installation_directory>\bin\64bit\lua\socket.lua`
- `<installation_directory>\bin\64bit\mime\core.dll`
- `<installation_directory>\bin\64bit\socket\core.dll`
- `<installation_directory>\bin\64bit\socket\ftp.lua`
- `<installation_directory>\bin\64bit\socket\http.lua`
- `<installation_directory>\bin\64bit\socket\smtp.lua`
- `<installation_directory>\bin\64bit\socket\tp.lua`
- `<installation_directory>\bin\64bit\socket\url.lua`

To sum up:

- Lua scripts that do not belong in a subdirectory are located in `<installation_directory>\bin\64bit\lua\`.
- The whole subdirectories are relocated at the upper level in `<installation_directory>\bin\64bit\`.