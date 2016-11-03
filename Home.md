Welcome to the chatapp wiki!

In this application I want to show how to chatting in asp.net using SignalR. I show how to do a public and private chat. The chatting data will store in the database.

##  What is SignalR?

ASP.NET SignalR is a library that simplifies the process of adding real-time web functionality to applications. SignalR connected clients instantly as it becomes available and the server wait for a client to request new data. 

##  How SignalR Works?

SignalR is an abstraction over some of the transports that are required to do real-time work between client and server. A SignalR connection starts as HTTP, and is then promoted to a WebSocket connection if it is available. WebSocket is the ideal transport for SignalR, since it makes the most efficient use of server memory, has the lowest latency, and has the most underlying features (such as full duplex communication between client and server), but it also has the most stringent requirements: WebSocket requires the server to be using Windows Server 2012 or Windows 8, and .NET Framework 4.5. If these requirements are not met, SignalR will attempt to use other transports to make its connections. SignalR is a technology that used a real-time work between client and server. It used WebSocket for a ideal transport, it makes the most efficient use of server memory. WebSocket has the full duplex communication between client and server. But WebSocket requires the server to be using Windows Server 2012 or Windows 8, and .NET Framework 4.5. SignalR connection starts as HTTP, and is then promoted to a WebSocket connection if it is available. If these requirements are not met, SignalR will attempt to use other transports to make its connections. 

