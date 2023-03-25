# Class Route
The `Route` class represents a sequence of `Hop`s in a journey. It has a list of Hops and a counter for the number of hops in the list.

## Properties
* `hopNum` (private, get/set): An integer value representing the current number of hops in the Route. This value is incremented every time a Hop is added to the Route.
* `hops` (public, readonly): A list of Hops representing the sequence of stops in the journey.
## Constructors
* `Route()`: Initializes a new instance of the Route class. It sets the hopNum counter to 0 and initializes an empty list of Hops.
## Methods
* `AddHop(string address, string time)`: Adds a new Hop to the Route. It creates a new Hop object with the provided address and time parameters, increments the hopNum counter, and adds the new Hop to the hops list.
## Example usage
```csharp
Route route = new Route();
route.AddHop(/*Ip Address*/, /*Time in MS*/);
route.AddHop(/*Ip Address*/, /*Time in MS*/);
route.AddHop(/*Ip Address*/, /*Time in MS*/);

foreach (var hop in route.hops)
{
    Console.WriteLine($"{hop.number} {hop.address} {hop.time}");
}
```