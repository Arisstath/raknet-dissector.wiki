## No packets are showing up!
- Ensure that the capture was started before Roblox was opened.
- Try choosing another interface.
- If capturing Roblox Studio traffic, make sure you're using the loopback interface.
- Go to Help -> About Sala and check that you're using Npcap.

## Yellow packets are showing up in the packet list
A few yellow packets may appear under normal circumstances. If *most* of the packets are yellow and you're certain it's not a Internet connection problem, open a GitHub issue.

## Red packets are showing up in the packet list
Red packets usually indicate a bug in Sala. Please open a GitHub issue.

## WinDivert says: Access is denied!
Run Sala as an administrator when using WinDivert.

## WinDivert says: "WinDivert disabled at compile time, sorry!"
Try a different version of Sala. If you compiled it yourself, make sure you're passing `-tags=divert` to `qtdeploy`.

## When trying to compile, I get an error saying "Failed to remove deploy directory"
Make sure Sala is closed first. Also, stop WinDivert by using the following command: `sc stop windivert`.

## When trying to compile the Qt bindings/Sala, I get an error about QAbstractAnimation
This is an error originating in the Qt bindings. Make sure you're using Qt version 5.12 and running in the MinGW 64-bit command prompt that was installed along with it. Note that `go get` and `go build` don't work with the bindings. Instead, you should use `go get -d` (download without compiling) and `qtdeploy`.

## When using WinDivert, I get error 277 in Roblox (or the game never stops loading)
Check if this error appears when not using WinDivert. If not, please report a bug.

## Sala or Roblox crashed!
Please report a bug on the [issue tracker](https://github.com/Gskartwii/roblox-dissector/issues).