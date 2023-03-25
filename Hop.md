# Class Hop
The Hop class represents a single hop in a network route, containing information about the hop number, its IP address, and the time taken to reach it.

## Fields:
* `number` (int): Represents the hop number in the network route.
* `address` (string): Represents the IP address of the hop.
* `time` (string): Represents the time taken to reach the hop.

## Constructor:
* `Hop(int number, string address, string time)`: Initializes a new instance of the Hop class with the specified hop number, IP address, and time.

Example Usage:
```csharp
Hop hop1 = new Hop(1, "192.168.0.1", "10ms");
Console.WriteLine($"Hop {hop1.number}: {hop1.address} - {hop1.time}");
// Output: Hop 1: 192.168.0.1 - 10ms
```