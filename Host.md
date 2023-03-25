# Class: Host
The Host class represents a network host with an IP address, MAC address, and a list of ports. It provides methods to add ports, get IP address, MAC address, and ports.

## Properties:
* `ipAdress`: A private property of type IPAddress representing the IP address of the host.
* `macAddress`: A private nullable property of type string representing the MAC address of the host.
* `ports`: A private property of type List<Port> representing the list of ports of the host.
## Constructors:
* `public Host(string _ipAdress, string? _macAddress = null)`: Initializes a new instance of the Host class with the specified IP address and MAC address.
* `public Host(IPAddress _ipAdress, string? _macAddress = null)`: Initializes a new instance of the Host class with the specified IP address and MAC address.
## Methods:
* `public void AddPort(int portNumber, string portName)`: Adds a new port to the list of ports of the host with the specified port number and port name.
* `public IPAddress GetIPAddress()`: Returns the IP address of the host.
* `public string? GetMacAddress()`: Returns the MAC address of the host.
* `public void SetMacAddress(string _macAddress)`: Sets the MAC address of the host to the specified value.
* `public List<Port> GetPorts()`: Returns the list of ports of the host.
## Example Usage:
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
``