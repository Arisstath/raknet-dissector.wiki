## Setup on Windows
Before compiling Sala, you must set up the compilation environment properly.

1. Install [Go](https://golang.org/dl/) (version >=1.12).
2. Install [Qt](https://www.qt.io/qt-5-12). Specifically, get version 5.12.* with MinGW, 64-bit. The open source version of Qt is free and suitable for Sala.
3. Open a terminal by going to Start Menu -> Qt -> Qt 5.12.* (MinGW * 64-bit).
4. Install therecipe's Qt bindings by running this in a terminal: `go get github.com/therecipe/qt/cmd/...`.
5. Run `qtsetup check`, ensuring that `QT_VERSION` is the same your installed Qt version (e.g. `5.12.2`) and `QT_DIR` points at the Qt installation directory (this directory should contain `MaintenanceTool.exe` among other things).
6. Run `qtsetup` to install the Qt bindings for Go. The "test" phase may fail at `examples/widgets/textedit`. This is normal, because the test case targets a different Qt version.
7. Download the Sala source using Go in a terminal: `go get -d -u -v github.com/gskartwii/roblox-dissector/...`.

## Compiling the source after setup
1. Open a terminal by going to Start Menu -> Qt -> Qt 5.12.* (MinGW * 64-bit).
2. Change directory to `%GOPATH%\src\github.com\gskartwii\roblox-dissector`.
3. Run `qtdeploy -p 8 build windows`.
4. Execute Sala by running `deploy\windows\roblox-dissector.exe` in the terminal (or by opening it from Explorer).

### Notes about compilation flags
After the first compilation, you may use `qtdeploy -p 8 -fast build windows` for faster *debug* builds. Always use the former command for builds that should run outside your build environment. When using the `-fast` flag, Sala **must** be executed using from the MinGW terminal; otherwise Windows won't be able to find the Qt DLLs. However, without `-fast`, `qtdeploy` will bundle the DLLs in the same directory as the executable.

You may also want to use an additional compilation flag for WinDivert support: `-tags=divert`. In that case, you must download the [WinDivert binary packages](https://reqrypt.org/windivert.html) (the A option will most likely work). You must also download the appropriate dependencies: `go get -d -u -v -tags=divert github.com/gskartwii/roblox-dissector/...` When compiling for the first time, copy `x64\WinDivert.dll` to `%GOPATH%\src\github.com\gskartwii\windivert-go\` and rename it to `libwindivert.dll`. After each compilation, copy `x64\WinDivert.dll` and `x64\WinDivert64.sys` to `%GOPATH%\src\github.com\gskartwii\deploy\windows\` (without renaming them). Between compilations, you may need to run `sc stop windivert` as an administrator in order to unlock WinDivert64.sys.