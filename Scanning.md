# Scanning Namespace

Namespace containing classes related to scanning 

## Port Scan Class
The PortScan class allows scanning multiple hosts and their ports to discover open ports/services on a network.

### Properties
* Results: A list of Host objects representing the scan results.

### Methods
* `DoPortScan(string networkMask, string portRange)`: This method initiates the scan by taking a network mask and a range of ports as input. It first performs a host discovery using the ICMP protocol, then scans each discovered host for open ports using the TCP protocol. The method returns a boolean indicating whether the scan was successful or not.

* `ScanHost(Host host, IEnumerable<int> ports)`
This method takes a `Host` object and a list of ports to scan as input. It uses multi-threading to scan each port in the list simultaneously. The method returns the `Host` object with its open ports added to its list of ports.

* `ScanPort(Host host, int portNum)`
This method takes a `Host` object and a port number to scan as input. It uses the TCP protocol to attempt to connect to the specified port on the specified host. If the connection is successful, the method returns a `Port` object representing the open port. Otherwise, it returns `null`.

* `CheckPortStatus(string address, int port, int timeoutMilliseconds)`: Checks whether a port is open on a given IP address within the specified timeout in milliseconds.

* `ParsePortRange(string portRange)`
This method takes a string representing a range of ports as input and returns a list of integers representing the individual ports to scan. The input string can be in the format of a single port number or a range of port numbers separated by a hyphen (-) or a comma (,). If the input string is null or empty, the method returns a list of integers representing the ports from 1 to 1024. If the input string cannot be parsed, the method returns an empty list.

### Example Usage

```csharp
PortScan scanner = new PortScan();
await scanner.DoPortScan("192.168.1.0/24", "1-1024");
List<Host> hosts = scanner.results;
foreach (Host host in hosts)
{
    Console.WriteLine($"Host: {host.GetIPAddress()}");
    foreach (Port port in host.GetPorts())
    {
        Console.WriteLine($"  Port: {port.Number}");
    }
}

```
The example above demonstrates how to use the PortScan class to scan a single IP address and a range of ports. 

***
## UDP Scan Class
The UDPScan class is a C# class that implements a simple port scanning utility that uses the User Datagram Protocol (UDP) to determine whether a port on a target host is open or not. The class uses ICMP scanning to identify the live hosts on the network and then scans each live host for open UDP ports in the range 1-1024. The results are stored in a list of Host objects that contain a list of Port objects representing the open ports on each host.

### Public Methods and Properties
The UDPScan class has the following public methods and properties:

`List<Host> results { get; }`
* This is a read-only property that returns the list of Host objects containing the results of the UDP port scans.

`UDPScan()`
* This is the constructor for the UDPScan class. It initializes the results list.

`async Task<bool> DoUDPScan(string networkMask)`
* This method performs the UDP port scan on the specified network. It first performs an ICMP scan to identify the live hosts on the network. For each live host, it scans for open UDP ports in the range 1-1024 using the ScanHost method. The results are stored in the results list. The method returns a Task<bool> that resolves to true once the scan is complete.

### Private Methods
The UDPScan class has the following private methods:

`private Host ScanHost(Host host)`
* This method performs the UDP port scan on the specified Host object. It creates a new thread for each port in the range 1-1024 and calls the ScanPort method for each thread. It then waits for all threads to complete before updating the Host object with the open port information. The method returns the updated Host object.

`private Port? ScanPort(Host host, int portNum)`
* This method performs the actual UDP port scan on the specified Host object and port number. It creates a new UdpClient object and sets the send and receive timeouts to 500 milliseconds. It then sends a UDP packet to the specified host and port containing the string "Is this port open". If a response is received within the timeout period, the port is considered open and a new Port object is created with the port number and returned. If no response is received, the port is considered closed and null is returned.

### Usage
To use the UDPScan class, simply create a new instance of the class and call the DoUDPScan method, passing in the network mask for the network you wish to scan. The method is asynchronous, so you can use the await keyword to wait for the scan to complete before accessing the results property. For example:
```csharp
UDPScan udpScan = new UDPScan();
Task<bool> scan = udpScan.DoUDPScan("192.168.1.0/24");
bool success = await scan;
if (success)
{
    foreach (var host in udpScan.results)
    {
        Console.WriteLine(host.GetIPAddress());
        foreach (var port in host.GetPorts())
        {
            Console.WriteLine($"\t{port.Number} \t: {port.Name}");
        }
    }
}
```