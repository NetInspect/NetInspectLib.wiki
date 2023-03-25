# ICMP Scan Class

The ICMPScan class provides functionality to perform an ICMP scan on a network using a specified network mask. It implements the DoICMPScan method to perform the scan and returns a list of Host objects representing the active hosts in the network.

## Properties
* activeIPs: A ConcurrentBag<string> that stores the active IP addresses found during the scan.
* results: A List<Host> that stores the results of the scan as a list of Host objects.
## Methods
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

## Example Usage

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