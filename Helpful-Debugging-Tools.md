## Helpful Tools
The following tools are helpful when testing development/deployment
All of these tools are located in the Tools folder in the master branch.
https://github.com/OtagoPolytechnic/ThingsNetworkDunedin/tree/master/Tools

### C#_FakeNode
A C# application that uses TTNCTL to eject user inputted data into the network, allowing you to emulate a real node.
This requires TTNCTL be setup/configured and located in the `Debug` folder.

### C#_NodeClient
A C# application that connects to the MQTT Handler and listens/collects any data that is broadcast to the given application you are listening for.

### GO_NodeClient
Same as above but in Go Form (So it can be run on linux).

### Python_NodeSender
Same as C#_FakeNode but in python form (So it can be run on linux).
