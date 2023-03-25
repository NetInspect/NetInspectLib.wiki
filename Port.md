# Class: Port
The Port class represents a network port, which is a communication endpoint in a computer network. A port is identified by a number, and it can have an optional name.

## Properties
* `Number` (int): The number of the port.
* `Name` (string): The name of the port, or an empty string if the port does not have a name.
## Methods
* `Port(int number, string? name = null)`: The constructor method for the Port class. It creates a new instance of the Port class with the specified port number and name (if provided). If the name is not provided, the constructor tries to look it up in a dictionary of well-known port numbers and names.
## Fields
* `knownPorts (Dictionary<int, string>)`: A dictionary that maps well-known port numbers to their names.
## Example usage
```csharp
Port port1 = new Port(80);         // creates a new port object with port number 80 (HTTP)
Port port2 = new Port(22, "SSH");  // creates a new port object with port number 22 and name "SSH"
Port port3 = new Port(1234);       // creates a new port object with port number 1234 and no name

```