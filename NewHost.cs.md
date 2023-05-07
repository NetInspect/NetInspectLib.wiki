## Class: Host
The Host class represents a network host with an IP address, MAC address, and a list of ports. . This class can be used to store information about a network host and its open ports for network scanning and analysis.

### Properties:
The Host class has the following public properties:

* `Hostname`: the hostname of the host, if available.
* `IPAddress`: the IP address of the host.
* `MacAddress`: the MAC address of the host, if available.
* `Ports`: a list of Port objects representing the open ports on the host.

### Constructors:
* `public Host(string ipAddress, string? hostname = null, string? macAddress = null)`: creates a new Host object with the specified IP address, hostname, and MAC address. This constructor takes the IP address as a string, and then tries to parse it with `IPAddress.Parse`.
* `public Host(IPAddress ipAddress, string? hostname = null, string? macAddress = null)`: creates a new Host object with the specified IP address, hostname, and MAC address. This constructor takes the IP address object directly as a parameter.
### Methods:
* `AddPort(int portNumber, string? portName = null)`: Adds a new Port object to the Ports list with the specified port number and port name (optional).
* `AddPort(Port port)`: Adds an existing Port object to the Ports list.

### Example Usage:
```csharp
// Creating a new host with IP address and MAC address
Host host = new Host("192.168.0.1", "00-00-00-00-00-00");

// Adding a new port to the host
host.AddPort(80, "HTTP");

// Getting the IP address of the host
IPAddress ipAddress = host.IPAddress;

// Getting the MAC address of the host
string? macAddress = host.MacAddress;

// Getting the list of ports of the host
List<Port> ports = host.Ports;
```
