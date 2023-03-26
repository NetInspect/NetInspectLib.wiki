# Scanning Namespace

Namespace containing classes related to scanning 

## Port Scan Class
The PortScan class allows scanning multiple hosts and their ports in parallel using asynchronous programming to improve performance. The class consists of the following public methods and properties:

### Properties
* results: A list of Host objects representing the scan results.

### Methods
* `DoPortScan(string ipAddress, string portRange)`: Initiates a port scan on the specified IP address or range of IP addresses and ports. Returns a boolean value indicating whether the operation was successful.

* `ResolveAddresses(string input)`: Resolves the input to a list of IP addresses. The input can be a single IP address or a subnet in CIDR notation.

* `ParsePortRange(string portRange)`: Parses the port range string and returns a list of integers representing the ports to be scanned.

* `CheckPortStatus(string address, int port, int timeoutMilliseconds)`: Checks whether a port is open on a given IP address within the specified timeout in milliseconds.

* `PingIPAddress(string ipAddress)`: Pings the specified IP address to check if it is reachable.

### Example Usage

```csharp
PortScan portScan = new PortScan();

string targetIp = "192.168.1.12";
string targetPort = "1-1024";

var results = await portScan.DoPortScan(targetIp ,targetPort);
foreach (var host in portScan.results)
{
  Console.WriteLine(host.GetIPAddress());
  foreach (var port in host.GetPorts())
  {
     Console.WriteLine($"\t{port.Number} \t: {port.Name}");
  }
}
```
The example above demonstrates how to use the PortScan class to scan a single IP address and a range of ports. 