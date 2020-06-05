# How to view captured packets

There are two ways to inspect captured packets. Firstly, you can open a PCAP file to view packets captured by an external program (such as Wireshark). Secondly, you can start a live capture within Sala, which will capture packets and allow them to viewed at the same time as the Roblox connection is in progress. These functions are solely for viewing packets; they won't allow you to insert, modify or drop any packets or perform other MitM operations.

## NB! How to get packets to show up

When capturing packets, be it with Sala live capture or an external program, it is important to start capturing packets **before** starting Roblox. Sala depends on the very first packets of the session getting captured. These packets (especially ID_NEW_SCHEMA) contain data that is vital to meaningfully decoding the rest. If the very beginning of the session is not captured, the packet list may show up empty in Sala.

## Capturing packets with Sala

1. Start Sala
2. Go to Capture -> From live interface... (or press Ctrl+L).
3. Choose the correct interface. If you're not sure which one to pick, you can try each of them separately to see which one yields packets.
![image](https://user-images.githubusercontent.com/6651822/83861465-4a48bc80-a729-11ea-972a-08b5c12c27c0.png)
4. Click "Capture".
5. Click "Play" on a Roblox game.
6. Wait for the game to load, and do the actions you wish to capture.
7. Click the Stop button (or press Ctrl+T) in Sala.
8. You can now view the packets:
![image](https://user-images.githubusercontent.com/6651822/83861643-85e38680-a729-11ea-9321-f4f845adda1f.png)

## Capturing packets with Wireshark

1. Start Wireshark
2. Use the `udp` filter and choose your network interface from the given list (double click).
![image](https://user-images.githubusercontent.com/6651822/83860358-d78b1180-a727-11ea-8f9d-1cafed9b6e44.png)
3. Click "Play" on a Roblox game.
4. Wait for the game to load, and do the actions you wish to capture.
5. Click the Stop button in Wireshark.
6. Save the packets as a `pcap` file (not `pcapng`):
![image](https://user-images.githubusercontent.com/6651822/83860921-97785e80-a728-11ea-92f2-f49fd7d46673.png)
7. Start Sala.
8. Go to Capture -> From file... (or press Ctrl+O) and open the file that was saved from Wireshark.
9. You can now view the packets:
![image](https://user-images.githubusercontent.com/6651822/83861223-fe961300-a728-11ea-996f-71f14690b893.png)