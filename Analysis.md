# Analysis Namespace
Namespace containing classes related to Network Analysis

## Traffic Analysis Class
The TrafficAnalysis class provides a way to monitor network traffic on a specific network adapter by periodically updating statistics on the total number of bytes sent and received, as well as active connections on that adapter. The class exposes an event TrafficUpdated that can be subscribed to receive updates when the statistics are refreshed.

### Properties
* `TrafficUpdated`: An event that is raised whenever the traffic statistics are updated.
### Methods
* `TrafficAnalysis(string adapterName)`: Constructor that initializes a new instance of the TrafficAnalysis class with the name of the adapter to monitor.
* `void Start()`: Starts the periodic update of traffic statistics.
* `void Stop()`: Stops the periodic update of traffic statistics.
### Fields
* `_adapterName`: A string field that holds the name of the adapter being monitored.
* `_timer`: A System.Timers.Timer field used to schedule the periodic update of traffic statistics.
### Event Arguments
* `TrafficEventArgs`: An event argument class that contains the statistics for the total number of bytes sent and received, as well as a list of active connections on the adapter.
### Private Methods
* `void TimerElapsed(object sender, ElapsedEventArgs e)`: A method that is called by the timer when it elapses. This method gets the current traffic statistics and raises the TrafficUpdated event with a new instance of TrafficEventArgs containing the updated statistics.
* `long GetTotalBytesSent()`: A method that returns the total number of bytes sent through the monitored adapter.
* `long GetTotalBytesReceived()`: A method that returns the total number of bytes received through the monitored adapter.
* `List<Connection> GetActiveConnections()`: A method that returns a list of all the active TCP connections on the monitored adapter.
* `NetworkInterface GetAdapter()`: A method that returns the NetworkInterface instance representing the adapter being monitored.
* `string GetProcessNameByPort(int port)`: A method that returns the name of the process that is using a given port. If the port is not currently in use, the method returns "-".
### Example Usage
```csharp
internal class Program
{
    private static void Main(string[] args)
    {
        var traffic = new TrafficAnalysis("Wi-Fi 2"); // Replace "Wi-Fi 2" with the name of your adapter.
        traffic.TrafficUpdated += TrafficUpdated;
        traffic.Start();

        Console.WriteLine("Press any key to stop...");
        Console.ReadKey();

        traffic.Stop();
    }

    private static void TrafficUpdated(object sender, TrafficEventArgs e)
    {
        Console.Clear();
        Console.WriteLine($"Bytes sent: {e.BytesSent}");
        Console.WriteLine($"Bytes received: {e.BytesReceived}");
        Console.WriteLine($"First 5 Active connections:");
        foreach (var connection in e.ActiveConnections.Take(5))
        {
            Console.WriteLine($"\tLocal Endpoint: {connection.LocalEndPoint}");
            Console.WriteLine($"\tRemote Endpoint: {connection.RemoteEndPoint}");
            Console.WriteLine($"\tState: {connection.State}");
            Console.WriteLine($"\tProcess: {connection.ProcessName}");
        }
    }
}
```