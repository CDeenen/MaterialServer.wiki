<img src="https://github.com/CDeenen/MaterialServer/blob/master/img/Status.jpg?raw=true" align="right">
The 'Status' section gives an overview of the current status of Material Server.

### Material Server Address
At the top, you can find 'Material Server Address' and 'Remote Material Server Address'. You will need to use this to connect to Foundry (configured in the module settings of the module you want to use).<br>
<br>
There is sometimes some confusion about the difference between the Foundry client and server, so I will try to explain the difference, in order to make sure the rest of this section is understood.<br>
When playing a game through Foundry, there is 1 server that everyone connects to. This server can be, for example, on the computer of one of the users, or remote on the Forge or other cloud service. All the players connect to this server through their browser, which is referred to as the Foundry client. The only exception is when the Foundry application is used, in which case the application is both the server and a client.<br>
<br>
If you're running Material Server on the same computer as the Foundry client (the browser), you should use 'Material Server Address'. This will be the case in the vast majority of cases.<br>
<b>It does not matter if the Foundry server is remote, it only cares about the client, which is your browser (or the Foundry app).</b><br>
<br>
Only when Material Server is running on a different computer (but still on the local network) than the Foundry client, you should use the remote address. This is not recommended, and does not work if the Foundry server is secured (if the server is secured, Material Server will work fine using 'localhost'). If you're unsure about this, just use the normal address. Even if you're sure that you need to use the remote address, and it doesn't seem to work, please do try the normal address.<br>
Even if you're using the Forge, or hosting the Foundry server in the cloud, in 99% of cases 'localhost:3001' works.

### Connection Status
The connection status section gives an overview of the compatible modules, and whether Material Server has connected to that module and/or the relevant device.<br>
<br>
The 'Foundry' column indicates if the Foundry module is connected (indicated by a green tick mark) or not (indicated by a red cross)<br>
The 'Device' column indicates if the device is connected (indicated by a green tick mark) or not (indicated by a red cross)<br>
<br>
The device for Material Deck is a Stream Deck, for Material Keys a Launchpad, and for Material Plane the Material Plane sensor.