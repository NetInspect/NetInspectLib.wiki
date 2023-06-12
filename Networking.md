# Networking Namespace
Namespace containing Networking related classes

## IPHelper Class

The `IPHelper` class provides utility methods for working with network IP addresses and network adapter information in Windows.

### Methods
`public static extern int GetAdaptersInfo(IntPtr pAdapterInfo, ref uint pOutBufLen)`

This method is used to retrieve information about network adapters installed on the local computer. It is declared as an external method and makes use of the iphlpapi.dll library.
* pAdapterInfo: A pointer to a buffer that receives the adapter information.
* pOutBufLen: A pointer to a variable that specifies the size of the buffer pointed to by pAdapterInfo. When the function returns, this variable contains the size of the buffer that was required to hold the adapter information.

`public static IPAddress GetNetworkAddress(IPAddress address, IPAddress subnetMask)`

This method returns the network address given an IP address and a subnet mask.
* address: The IP address.
* subnetMask: The subnet mask.

`public static IPAddress GetMask(int cidr)`

This method returns the subnet mask given the number of bits in CIDR notation.
* cidr: The number of bits in CIDR notation.

`public static IPAddress GetAddress(IPAddress netAddr, int cidr, int host)`
This method returns an IP address given a network address, the number of bits in CIDR notation, and the host number.
* netAddr: The network address.
* cidr: The number of bits in CIDR notation.
* host: The host number.

### Constants

`public const int ERROR_BUFFER_OVERFLOW = 111;`
This constant indicates that the buffer passed to GetAdaptersInfo is not large enough to hold the adapter information.

`public const int NO_ERROR = 0;`
This constant indicates that the operation was successful.

`public const int MAX_ADAPTER_NAME_LENGTH = 256;`
This constant specifies the maximum length of a network adapter name.

`public const int MAX_ADAPTER_DESCRIPTION_LENGTH = 128;`
This constant specifies the maximum length of a network adapter description.

`public const int MAX_ADAPTER_ADDRESS_LENGTH = 8;`
This constant specifies the maximum length of a network adapter address.

### Structs

`public struct IP_ADAPTER_INFO`
This struct contains information about a network adapter.
* `Next`: A pointer to the next adapter in a linked list of adapters.
* `ComboIndex`: The combination of the adapter's index and type.
* `AdapterName`: The name of the adapter.
* `Description`: A description of the adapter.
* `AddressLength`: The length of the adapter's address.
* `Address`: The adapter's address.
* `Index`: The adapter's index.
* `Type`: The adapter's type.
* `DhcpEnabled`: Whether DHCP is enabled for the adapter.
* `CurrentIpAddress`: A pointer to the adapter's current IP address.
* `IpAddressList`: A linked list of the adapter's IP addresses.
* `GatewayList`: A linked list of the adapter's gateways.
* `DhcpServer`: The IP address of the DHCP server for the adapter.
* `HaveWins`: Whether the adapter has WINS.
* `PrimaryWinsServer`: The IP address of the primary WINS server for the adapter.
* `SecondaryWinsServer`: The IP address of the secondary WINS server for the adapter.
* `LeaseObtained`: The time at which the adapter obtained its DHCP lease.
* `LeaseExpires`: The time at which the adapter's DHCP lease expires.

`public struct IP_ADDR_STRING`
This struct contains information about an IP address.
* `Next`: A pointer to the next IP address in a linked list of IP addresses.
* `IpAddress`: The IP address.
* `IpMask`: The IP mask

### Fields

* ERROR_BUFFER_OVERFLOW: This constant has a value of 111, which is a Win32 error code indicating that a buffer supplied to a function was not large enough to accommodate the data requested.
* NO_ERROR: This constant has a value of 0 and is used to indicate that a function has completed successfully.
* MAX_ADAPTER_NAME_LENGTH: This constant has a value of 256 and represents the maximum length of a network adapter name.
* MAX_ADAPTER_DESCRIPTION_LENGTH: This constant has a value of 128 and represents the maximum length of a network adapter description.
* MAX_ADAPTER_ADDRESS_LENGTH: This constant has a value of 8 and represents the maximum length of a network adapter hardware address.

***
## PortUtility Class
This class provides a method to get the process ID of the application that is listening on a specific port.

### Fields

`MIB_TCPROW_OWNER_PID`: a private nested struct that defines the layout of the TCP row information returned by the Win32 API call.
### Methods:

`GetProcessIdByPort(int port)`: a public static method that takes an integer port number as input and returns the process ID of the application that is listening on that port. The method internally calls the Win32 API function GetExtendedTcpTable to retrieve a list of all TCP connections with their respective process IDs. The method then iterates over the list to find the row that matches the specified port number and returns its process ID. If no matching row is found, the method returns -1.

`ParsePortRange(string portRange)`: a method that tries to parse the input of a range of ports. If left empty then the default range of `1-1024` will be used. Accepted input types include, the use of `-` or `,` for example, `80-100` or `80,100,22,21,443` 
***
## Traceroute Class

The Traceroute class is a C# class that performs a traceroute to a specified hostname with a specified maximum number of hops. It implements the IEnumerable interface to allow enumeration of the individual hops in the traceroute.

### Public Properties
`route` (Route): The Route object that contains the list of hops in the traceroute.
### Public Methods
`DoTraceroute(string hostname, int maxHops)`: Performs a traceroute to the specified hostname with the specified maximum number of hops. Returns a boolean indicating whether the traceroute was successful. If successful, the list of hops is stored in the route property of the Traceroute object.
### Public Interfaces
`IEnumerable`: Provides an enumerator that iterates through the hops in the traceroute.

### Example Usage
```csharp
Traceroute traceroute = new Traceroute();
Task<bool> trace = traceroute.DoTraceroute("www.google.com", 30);
bool success = await trace;
if (success)
{
    foreach (Hop hop in traceroute)
    {
        Console.WriteLine($"{hop.number} {hop.address} {hop.time}");
    }
}
else
{
    Console.WriteLine("Traceroute failed.");
}

```
This code creates a Traceroute object and calls the DoTraceroute method to perform a traceroute to example.com with a maximum of 30 hops. If the traceroute is successful, it then enumerates through the hops in the traceroute and prints them to the console. If the traceroute fails, it prints a message indicating the failure.

## DNS Scan Class
The DnsLookup class provides methods to perform DNS lookups and retrieve DNS records. It utilizes the [Google DNS-over-HTTPS API](
https://developers.google.com/speed/public-dns/docs/secure-transports) to query DNS information.

### Public Properties
DoDNSLookup(string DomainName, string queryType)
This method performs a DNS lookup for the specified domain or IP address and returns a list of DNS records.

#### Parameters:
`DomainName(string):` The domain name or host IP for the DNS lookup. It can also be an IP address for reverse lookup.
`queryType (string, optional):` The DNS record type to query. It can be one of the following: 

"A", "NS", "CNAME", "SOA", "PTR", "MX", "TXT", "AAAA", "OPT", "CAA", "ANY". 

#### Returns:
`Task<List<DnsRecord>>:` A task that represents the asynchronous operation. The result is a list of DnsRecord objects representing the DNS records.

#### DnsRecord Class
The DnsRecord class represents a DNS record with the following properties:

`Name (string):` The name of the record.
`Type (string):` The type of the record.
`TTL (int):` The time-to-live (TTL) value of the record.
`Data (string):` The data associated with the record.

The `type` yields int value and is converted using a switch case. For number references please see [IANA DNS parameters.](https://www.iana.org/assignments/dns-parameters/dns-parameters.xhtml#dns-parameters-4)

### Example Usage
```csharp
DnsLookup dnsLookup = new DnsLookup();
string domain = "example.com";
string queryType = "A"; // Query A records

List<DnsRecord> dnsRecords = await dnsLookup.DoDNSLookup(domain, queryType);

foreach (DnsRecord record in dnsRecords)
{
    Console.WriteLine($"Name: {record.A_Name}");
    Console.WriteLine($"Type: {record.A_RecordType}");
    Console.WriteLine($"TTL: {record.A_TTL}");
    Console.WriteLine($"Data: {record.A_Data}");
    Console.WriteLine();
}

```

## Whois Scan Class
The whois scan queries Iana's whois server by connecting via a TCP client. Using `streamwriter` and `streamreader` to grab the results to be able to fill in our frontend WPF output.

### Example Usage

```csharp
Whois whois = new Whois();
string result = whois.Lookup("Google.com");
Console.WriteLine(result);

```

