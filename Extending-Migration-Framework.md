This page contains a collection of short manuals on how to extend the Migration-Framework

# How to create a new Hypervisor

The base class for all hypervisors is the class `Hypervisor`.
So, in order to create a new hypervisor you have to include the header and derive the new hypervisor class from the base class:
```
//File: src/my_hypervisor.hpp
#ifndef MY_HYPERVISOR_HPP
#define MY_HYPERVISOR_HPP

#include "hypervisor.hpp"

class My_hypervisor :
	public Hypervisor
{
//...
};
#endif
```

The Hypervisor class defines some pure virtual methods which the custom hypervisor should override.
If the hypervisor cannot implement all methods, it should implement it by just throwing an exception:
```
//File: src/my_hypervisor.hpp
#ifndef MY_HYPERVISOR_HPP
#define MY_HYPERVISOR_HPP

#include "hypervisor.hpp"

class My_hypervisor :
	public Hypervisor
{
    void start(const fast::msg::migfra::Start &task, fast::msg::migfra::Time_measurement &time_measurement) override;
};
#endif
```

(note the `override` behind the method signature, which tells the compile that this function should be virtual and should override a virtual method from the base class)

```
//File:
void My_hypervisor::start(const fast::msg::migfra::Start &task, fast::msg::migfra::Time_measurement &time_measurement)
{
    (void) task; (void) time_measurement;
    throw std::runtime_error("My_hypervisor has no support for starting.");
}
```

The `(void)` casts are just there to suppress unused parameter warnings.
See, `Dummy_hypervisor` for a very simple hypervisor that does not do anything and `Libvirt_hypervisor` as the most complete example.
 

If the new hypervisor is ready and implemented it is time to integrate it into the Migration-Framework.
Therefor, the new hypervisor has to be included in the `Task_handler`, which manages the initilization and implements the main loop.
So, go to `src/task_handler.cpp` and add `#include "my_hypervisor.hpp"` at the top next to the other hypervisor includes.
Then go to the method `void Task_handler::load(const YAML::Node &node)` which implements parsing of the config file and initialization of the hypervisor.
Here, you have to search for a big if construct starting with `if (type == "libvirt") {` and you have to add something like this:
```
    } else if (type == "my") {
        hypervisor = std::make_shared<My_hypervisor>();
    }
```
See the libvirt part here for a more complex initilization of a hypervisor, which also parses hypervisor options from the config file.
The config file will be generated from `src/migfra.conf.in` and can be found in `build/migfra.conf` after building.


# How to add a Task

# How to add more options to a Task

# How to create a new