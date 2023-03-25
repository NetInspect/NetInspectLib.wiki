# Traceroute Class

The Traceroute class is a C# class that performs a traceroute to a specified hostname with a specified maximum number of hops. It implements the IEnumerable interface to allow enumeration of the individual hops in the traceroute.

## Public Properties
`route` (Route): The Route object that contains the list of hops in the traceroute.
## Public Methods
`DoTraceroute(string hostname, int maxHops)`: Performs a traceroute to the specified hostname with the specified maximum number of hops. Returns a boolean indicating whether the traceroute was successful. If successful, the list of hops is stored in the route property of the Traceroute object.
## Public Interfaces
`IEnumerable`: Provides an enumerator that iterates through the hops in the traceroute.

## Example Usage
```csharp
Traceroute traceroute = new Traceroute();

if (traceroute.DoTraceroute("example.com", 30))
{
    foreach (var hop in traceroute)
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