# Tips for effective use

## Learn the keyboard shorcuts
  - Ctrl+O: Open PCAP file
  - Ctrl+L: Start live capture
  - Ctrl+T: Stop capture
  - Ctrl+D: Browse DataModel
  - Ctrl+P: Toggle packet list updating

## Find the correct packets
For example, if you want to find ID_PHYSICS packets that were sent by the client, do the following:

- Click "Packet" on the top row to sort the list based on what type of packet was sent.
- Click "Direction" on the top row to sort the list based on if the packets were sent by the client or server.
- Scroll to the point where ID_PHYSICS from the client start:
![image](https://user-images.githubusercontent.com/6651822/83862212-4c5f4b00-a72a-11ea-8304-18d44c9bdae1.png)

## Inspect multiple packets at the same time
Right-click a packet in the list to open it in a new window.
![image](https://user-images.githubusercontent.com/6651822/83862343-79136280-a72a-11ea-9452-3577ab530694.png)  
This will be very useful if you want to make use of the schema while looking at an ID_DATA packet.
![image](https://user-images.githubusercontent.com/6651822/83862448-a06a2f80-a72a-11ea-8dd6-2e44958b7479.png)

## Help with WinDivert performance
If you just want to use WinDivert without looking at the packets, you can prevent the packet list view from updating by clicking the "pause" button on both tabs after Roblox has loaded. This will keep WinDivert running in the background without cluttering the displayed packet lists.

## Different colors in the packet list
Yellow packets are out-of-order or incomplete packets. When packets are duplicated on the network level or sent more than once by the client or server, the later versions may show up as yellow in the packet list. Large packets may also be split before being transmitted on the network. Incomplete split packets will appear yellow in Sala, until they are completely received and reconstructed. Yellow packets are common and normal.

Red packets are packets that are not supported by Sala, or malformed packets. If red packets appear in your packet list while capturing packets, it may indicate a bug in Sala.