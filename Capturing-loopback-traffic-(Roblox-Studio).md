There are two ways to capture loopback traffic. Method number 1 is recommended if available.

## Method 1: Npcap Loopback Adapter
If Npcap is available on your operating system, you should use it for loopback captures. Simply follow the normal guide for [capturing packets](https://github.com/Gskartwii/roblox-dissector/wiki/Capturing-packets), choosing Npcap Loopback Adapter as the network interface.

## Method 2: Legacy RawCap
Download [RawCap](https://www.netresec.com/index.ashx?page=RawCap) and capture traffic from "Loopback Pseudo-Interface". Again, the capture must be started before creating a Test Server in Studio. Once the capture file has been produced, you can open it in Sala by going to Capture -> From RawCap file... (instead of "From file"). This method is only provided for legacy compatibility reasons and is no longer supported. It may be removed at any point.