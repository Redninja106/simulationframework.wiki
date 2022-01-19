# Table of contents

## The Simulation
Every simulation inherits from the `Simulation` class and overrides the `OnInitialize()` and `OnRender()` methods to add functionality. A blank simulation (that is, one that doesn't do anything) would look as such:
```cs
using SimulationFramework;

class MySimulation : Simulation
{
    public override void OnInitialize(AppConfig config)
    {
    }

    public override void OnRender(ICanvas canvas)
    {
    }
}
```

## The Environment
The simulation class implements the basic app loop, but is platform agnostic. It relies on the `ISimulationEnvironment` interface to provide it events and components for functionality such a graphics, input, and time. The `Simulation.Run` method, used to start the simulation, requires an environment. However, there are SimulationFramework-provided environments such as `SimulationFramework.Desktop`. 

SimulationFramework-provided environments all follow the same pattern. They each use an extension method on `Simulation` to wrap `Simulation.Run` and inject its own environment. And so to run a simulation in a desktop window, all that is needed is:
```cs
using SimulationFramework.Desktop;

// create the simulation
using MySimulation mySim = new MySimulation();
// run the simulation
mySim.RunWindowed("Hello, World!", 1280, 720);
```
That's all the code needed to run the a simulation.

## AngleMode
Every simulation has an `AngleMode` which can be configured using `AppConfig.SetAngleMode()`. The `AngleMode` value of `Simulation.Current` effects how all SimulationFramework APIs handle angles. 

To do your own unit conversion based of the current `AngleMode`, use `Simulation.ConvertToCurrrentAngleMode()` and `Simulation.ConvertFromCurrentAngleMode()`.
