Table of Contents
=================

   * [How To Run SObjectizer's Environment?](#how-to-run-sobjectizers-environment)
      * [Running SObjectizer's Environment via so_5::launch](#running-sobjectizers-environment-via-so_5launch)
      * [Running SObjectizer's Environment via so_5::wrapped_env_t](#running-sobjectizers-environment-via-so_5wrapped_env_t)
   * [How To Stop SObjectizer's Environment?](#how-to-stop-sobjectizers-environment)
      * [Autoshutdown Mode](#autoshutdown-mode)
      * [Call to so_5::environment_t::stop() method](#call-to-so_5environment_tstop-method)
      * [Call to so_5::wrapped_env_t::stop methods](#call-to-so_5wrapped_env_tstop-methods)

Created by [gh-md-toc](https://github.com/ekalinin/github-markdown-toc)

# How To Run SObjectizer's Environment?

## Running SObjectizer's Environment via so_5::launch

Running SObjectizer's Environment with default Environment's params:

```cpp
#include <so_5/all.hpp>

int main() {
    so_5::launch([](so_5::environment_t & env) {
            ... // Some initialization actions.
        });
    ...
}
```

Running SObjectizer's Environment with modified Environment's params:

```cpp
#include <so_5/all.hpp>

int main() {
    so_5::launch([](so_5::environment_t & env) {
            ... // Some initialization actions.
        },
        [](so_5::environment_params_t & params) {
            ... // Parameters' tuning.
        });
    ...
}
```

In that case the second lambda will be executed first and only then SObjectizer's Environment will be started with the first lambda as an initial action.

## Running SObjectizer's Environment via so_5::wrapped_env_t

Running SObjectizer's Environment with default parameters and without any initial actions:

```cpp
#include <so_5/all.hpp>

int main() {
    so_5::wrapped_env_t sobj; // SObjectizer is started on separate thread here.
    ... // Some actions.
    return 0; // SObjectizer will be stopped automatically here.
}
```

Running SObjectizer's Environment with default parameters and with an initial action:

```cpp
#include <so_5/all.hpp>

int main() {
    so_5::wrapped_env_t sobj{
        [](so_5::environment_t & env) {
            ... // Some initial actions.
            }}; // SObjectizer is started on separate thread here.
    ... // Some actions.
    return 0; // SObjectizer will be stopped automatically here.
}
```

Running SObjectizer's Environment with modified parameters but without any initial actions:

```cpp
#include <so_5/all.hpp>

so_5::environment_params_t make_params() {
    so_5::environment_params_t result;
    ... // Parameters' tuning.
    return result;
}

int main() {
    so_5::wrapped_env_t sobj{ make_params() }; // SObjectizer is started on separate thread here.
    ... // Some actions.
    return 0; // SObjectizer will be stopped automatically here.
}
```

Running SObjectizer's Environment with parameters tuning and an initial action:

```cpp
#include <so_5/all.hpp>

int main() {
    so_5::wrapped_env_t sobj{
        [](so_5::environment_t & env) {
            ... // Some initial actions.
        },
        [](so_5::environment_params_t & env) {
            ... // Parameters' tuning.
        }}; // SObjectizer is started on separate thread here.
    ... // Some actions.
    return 0; // SObjectizer will be stopped automatically here.
}
```

# How To Stop SObjectizer's Environment?

## Autoshutdown Mode

By default SObjectizer's Environment uses autoshutdown mode. In this mode Environment automatically shuts down when there is no more live and working cooperations.

*NOTE.* Autoshutdown mode can be turned off by using `so_5::environment_params_t::disable_autoshutdown()` method.

## Call to so_5::environment_t::stop() method

Call to `so_t::environment_t::stop()` sends a shutdown signal to SObjectizer's Environment. Environment then deregisters all working coops, waits for completeness of deregistration process (it can take some time) and finishes its work.

An example of shutting the Environment down from an agent:

```cpp
class demo_agent : public so_5::agent_t {
    ...
    void on_some_event(mhood_t<some_msg> cmd) {
        ...
        if(some_final_condition())
            // Finish work of SObjectizer.
            so_environment().stop();
    }
};
```

## Call to so_5::wrapped_env_t::stop methods

If `so_5::wrapped_env_t` is used for running SObjectizer's Environment then `stop()` and `stop_then_join()` methods of `wrapped_env_t` can be used for stopping SObjectizer.

An example of using `wrapped_env_t::stop()` method:

```cpp
int main() {
    so_5::wrapped_env_t sobj{ ... }; // SObjectizer is started on separate thread.
    ... // Some work on the main work thread.
    // Send a shutdown signal to SObjectizer.
    sobj.stop();
    ... // Continue some work on the main thread.
            // SObjectizer performs shutdown actions in parallel.
    // Wait complete shutdown of SObjectizer.
    sobj.join(); // Now SObjectizer is stopped.
    ...
}
```

An example of using `wrapped_env_t::stop_then_join()` method:

```cpp
int main() {
    so_5::wrapped_env_t sobj{ ... }; // SObjectizer is started on separate thread.
    ... // Some work on the main work thread.
    // Send a shutdown signal to SObjectizer.
    // And wait for completeness of SObjectizer's shutdown.
    sobj.stop_then_join(); // Now SObjectizer is stopped.
    ...
}
```

*NOTE.*  `wrapped_env_t::stop_then_join()` is automatically called in `wrapped_env_t`'s destructor.
