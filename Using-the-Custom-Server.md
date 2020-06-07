The custom server is still WIP! Bugs are to be expected; if you encounter any, please report them in the Issues section.

Note that, at the moment, the custom server only provides very basic functionality. Physics events aren't replicated, and the only functionality is for the client to simply look around a frozen version of the DataModel.

## Preparations

1. Dump a Studio schema.
2. Save the desired place file as RBXLX (binary RBXL is currently not supported).

## Using the server

1. Start Sala
2. Go to Peers -> Start server...
3. Choose the desired RBXLX and schema file. Port number should be 53640.
4. Start the server.
5. Open any place in Roblox Studio (a baseplate will do).
6. Go to the "Test" tab in Studio, and make sure that "Clients and Servers" has the following configuration:
![image](https://user-images.githubusercontent.com/6651822/83965904-b52bfc00-a8bf-11ea-920b-3f6be00780a3.png)
7. Click on "Start" under "Clients and Servers".
8. Roblox Studio should connect to the server and allow you to move the camera around using the keyboard. Controls:

```
	R move up
	F move down
		                         ^ move forward
		                         W
		         rotate left < A S D > rotate right
		                         v move backward
		                         ^ higher move speed
		                         I
		lower rotation speed < J K L > higher rotation speed
		                         v lower move speed
```