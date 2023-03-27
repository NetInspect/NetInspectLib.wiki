# Types Namespace
Namespace containing custom "Type" classes

## Class: Host
The Host class represents a network host with an IP address, MAC address, and a list of ports. It provides methods to add ports, get IP address, MAC address, and ports.

### Properties:
* `ipAdress`: A private property of type IPAddress representing the IP address of the host.
* `macAddress`: A private nullable property of type string representing the MAC address of the host.
* `ports`: A private property of type List<Port> representing the list of ports of the host.
### Constructors:
* `public Host(string _ipAdress, string? _macAddress = null)`: Initializes a new instance of the Host class with the specified IP address and MAC address.
* `public Host(IPAddress _ipAdress, string? _macAddress = null)`: Initializes a new instance of the Host class with the specified IP address and MAC address.
### Methods:
* `public void AddPort(int portNumber, string portName)`: Adds a new port to the list of ports of the host with the specified port number and port name.
* `public IPAddress GetIPAddress()`: Returns the IP address of the host.
* `public string? GetMacAddress()`: Returns the MAC address of the host.
* `public void SetMacAddress(string _macAddress)`: Sets the MAC address of the host to the specified value.
* `public List<Port> GetPorts()`: Returns the list of ports of the host.
### Example Usage:
```csharp
// Creating a new host with IP address and MAC address
Host host = new Host("192.168.0.1", "00-00-00-00-00-00");

// Adding a new port to the host
host.AddPort(80, "HTTP");

// Getting the IP address of the host
IPAddress ipAddress = host.GetIPAddress();

// Getting the MAC address of the host
string? macAddress = host.GetMacAddress();

// Setting a new MAC address for the host
host.SetMacAddress("11-11-11-11-11-11");

// Getting the list of ports of the host
List<Port> ports = host.GetPorts();
```

***
## Class: Port
The Port class represents a network port, which is a communication endpoint in a computer network. A port is identified by a number, and it can have an optional name.

### Properties
* `Number` (int): The number of the port.
* `Name` (string): The name of the port, or an empty string if the port does not have a name.
### Methods
* `Port(int number, string? name = null)`: The constructor method for the Port class. It creates a new instance of the Port class with the specified port number and name (if provided). If the name is not provided, the constructor tries to look it up in a dictionary of well-known port numbers and names.
### Fields
* `knownPorts (Dictionary<int, string>)`: A dictionary that maps well-known port numbers to their names.
### Example usage
```csharp
Port port1 = new Port(80);         // creates a new port object with port number 80 (HTTP)
Port port2 = new Port(22, "SSH");  // creates a new port object with port number 22 and name "SSH"
Port port3 = new Port(1234);       // creates a new port object with port number 1234 and no name
```

***
## Class Route
The `Route` class represents a sequence of `Hop`s in a journey. It has a list of Hops and a counter for the number of hops in the list.

### Properties
* `hopNum` (private, get/set): An integer value representing the current number of hops in the Route. This value is incremented every time a Hop is added to the Route.
* `hops` (public, readonly): A list of Hops representing the sequence of stops in the journey.
### Constructors
* `Route()`: Initializes a new instance of the Route class. It sets the hopNum counter to 0 and initializes an empty list of Hops.
### Methods
* `AddHop(string address, string time)`: Adds a new Hop to the Route. It creates a new Hop object with the provided address and time parameters, increments the hopNum counter, and adds the new Hop to the hops list.
### Example usage
```csharp
Route route = new Route();
route.AddHop(/*Ip Address*/, /*Time in MS*/);
route.AddHop(/*Ip Address*/, /*Time in MS*/);
route.AddHop(/*Ip Address*/, /*Time in MS*/);

foreach (var hop in route.hops)
{
    Console.WriteLine($"{hop.number} {hop.address} {hop.time}");
}
```

***
## Class Hop
The Hop class represents a single hop in a network route, containing information about the hop number, its IP address, and the time taken to reach it.

### Fields:
* `number` (int): Represents the hop number in the network route.
* `address` (string): Represents the IP address of the hop.
* `time` (string): Represents the time taken to reach the hop.

### Constructor:
* `Hop(int number, string address, string time)`: Initializes a new instance of the Hop class with the specified hop number, IP address, and time.

### Example Usage:
```csharp
Hop hop1 = new Hop(1, "192.168.0.1", "10ms");
Console.WriteLine($"Hop {hop1.number}: {hop1.address} - {hop1.time}");
// Output: Hop 1: 192.168.0.1 - 10ms
```

***
## Class: Connection
Connection class represents a network connection between two endpoints.

### Properties
* `LocalEndPoint`: A read-only property that returns the local endpoint of the connection. It is of type IPEndPoint.
* `RemoteEndPoint`: A read-only property that returns the remote endpoint of the connection. It is of type IPEndPoint.
* `State`: A read-only property that returns the state of the connection. It is of type TcpState.
* `ProcessName`: A read-only property that returns the name of the process that is associated with the connection. It is of type string.

Constructor:
* `Connection(IPEndPoint localEndPoint, IPEndPoint remoteEndPoint, TcpState state, string processName)`: A constructor that creates a new instance of the Connection class with the specified local endpoint, remote endpoint, connection state, and process name.