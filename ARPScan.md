# ARP Scan Class

The `ARPScan` class provides a method for performing an ARP (Address Resolution Protocol) scan on a network specified by a subnet mask. The ARP scan is used to find the MAC (Media Access Control) addresses of devices connected to the network.

The class contains a constructor which initializes a List of Host objects.

The `DoARPScan` method takes a `networkMask` parameter as input, which should be a string in the format "IP Address/CIDR". The CIDR (Classless Inter-Domain Routing) notation specifies the number of bits in the network prefix. For example, a network with a subnet mask of 255.255.255.0 has a CIDR of 24, because there are 24 bits in the network prefix.

The `DoARPScan` method uses the `IPHelper` class to calculate the network address and the number of hosts in the network. It then creates a list of Thread objects and starts a thread for each host in the network (excluding the network and broadcast addresses).

Each thread calls the `SendArpRequestAsync` method, passing in the IP address of the host. This method sends an ARP request to the host and returns a string array containing the IP address and MAC address if the host responds to the request. If the host does not respond, the method returns null.

The `IPv4Comparer` class is an internal class that implements the `IComparer<string[]>` interface. It is used to sort the results of the ARP scan by IP address. The Compare method compares two string arrays representing IP addresses using the `IPAddressToUInt32` method, which converts an IP address in string format to an unsigned integer.

Finally, the `DoARPScan` method adds each host found to the results list if it is not already in the list, and returns a `Task<bool>` object indicating whether the scan was successful. If an exception occurs during the scan, the method catches the exception and returns false.

## Example Usage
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
