# Discovery Namespace

Namespace containing classes related to host discovery

## ICMP Scan Class

The ICMPScan class provides functionality to perform an ICMP scan on a network using a specified network mask. It implements the DoICMPScan method to perform the scan and returns a list of Host objects representing the active hosts in the network.

### Properties
* activeIPs: A ConcurrentBag<string> that stores the active IP addresses found during the scan.
* results: A List<Host> that stores the results of the scan as a list of Host objects.
### Methods
* ICMPScan(): A constructor that initializes the activeIPs property as a new instance of ConcurrentBag<string> and results property as an empty list of Host objects.

* ValidateNetworkMask(string networkMask): A private method that takes a networkMask string as input and returns a tuple containing an IPAddress and a subnetMask. This method validates the networkMask input and throws an exception if it's invalid. It is used by the DoICMPScan method to validate the input before performing the scan.

* DoICMPScan(string networkMask): A public async method that takes a networkMask string as input and performs the ICMP scan on the network. It returns true if the scan is successful, otherwise false. This method performs the following steps:

* * Validates the networkMask input using the ValidateNetworkMask method.
* * Calculates the number of hosts in the network and generates a list of Ping tasks to ping each host.
* * Waits for all Ping tasks to complete using the Task.WhenAll method.
* * Adds the successful ping results to the activeIPs property using the AddSuccessfulPingResults method.
* * Sorts the activeIPs and converts them into Host objects using the SortAndConvertActiveIPs method and sets the results property.
* * PingHostAsync(IPAddress ipAddress, byte[] subnetMaskBytes, int i): A private async method that takes an IPAddress, a subnetMaskBytes array, and an i index as input and returns a PingReply object. This method pings a host in the network using the specified IP address, subnet mask, and index.

* AddSuccessfulPingResults(PingReply[] pingResults): A private method that takes an array of PingReply objects as input and returns a ConcurrentBag<string> containing the IP addresses of the hosts that were successfully pinged.

* SortAndConvertActiveIPs(ConcurrentBag<string> activeIPs): A private method that takes a ConcurrentBag<string> of active IP addresses as input and returns a sorted list of Host objects. This method sorts the activeIPs by their version number and converts them into Host objects.

### Example Usage

```csharp
ICMPScan scanner = new ICMPScan();
Task<bool> scan = scanner.DoICMPScan("192.168.1.0/24");
bool success = await scan;
if (success)
{
    Console.WriteLine("ICMP Scan Host Count " + scanner.results.Count);
    foreach (var host in scanner.results)
    {
        Console.WriteLine(host.GetIPAddress());
    }
}
```

***
## ARP Scan Class

The `ARPScan` class provides a method for performing an ARP (Address Resolution Protocol) scan on a network specified by a subnet mask. The ARP scan is used to find the MAC (Media Access Control) addresses of devices connected to the network.

The class contains a constructor which initializes a List of Host objects.

The `DoARPScan` method takes a `networkMask` parameter as input, which should be a string in the format "IP Address/CIDR". The CIDR (Classless Inter-Domain Routing) notation specifies the number of bits in the network prefix. For example, a network with a subnet mask of 255.255.255.0 has a CIDR of 24, because there are 24 bits in the network prefix.

The `DoARPScan` method uses the `IPHelper` class to calculate the network address and the number of hosts in the network. It then creates a list of Thread objects and starts a thread for each host in the network (excluding the network and broadcast addresses).

Each thread calls the `SendArpRequestAsync` method, passing in the IP address of the host. This method sends an ARP request to the host and returns a string array containing the IP address and MAC address if the host responds to the request. If the host does not respond, the method returns null.

The `IPv4Comparer` class is an internal class that implements the `IComparer<string[]>` interface. It is used to sort the results of the ARP scan by IP address. The Compare method compares two string arrays representing IP addresses using the `IPAddressToUInt32` method, which converts an IP address in string format to an unsigned integer.

Finally, the `DoARPScan` method adds each host found to the results list if it is not already in the list, and returns a `Task<bool>` object indicating whether the scan was successful. If an exception occurs during the scan, the method catches the exception and returns false.

### Example Usage
```csharp
ARPScan arpScanner = new ARPScan();
Task<bool> arpScan = arpScanner.DoARPScan("192.168.1.0/24");
success = await arpScan;
if (success)
{
    Console.WriteLine("ARP Scan Host Count " + arpScanner.results.Count);
    foreach (var host in arpScanner.results)
    {
        Console.WriteLine($"{host.GetIPAddress()} \t: {host.GetMacAddress()}");
    }
}
```
