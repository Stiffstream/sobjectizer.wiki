# SObjectizer-5.8 Documentation

This page contains documentation for SObjectizer v.5.8

# Obtaining And Building

The actual information about obtaining and building SObjectizer can be found in [README.md](https://github.com/Stiffstream/sobjectizer/blob/v.5.8.0/README.md). Please look to that file for detailed information.

# What's New?

[v.5.8.7](v.5.8.7), [v.5.8.6](v.5.8.6), [v.5.8.5](v.5.8.5), [v.5.8.4](v.5.8.4), [v.5.8.3](v.5.8.3), [v.5.8.2](v.5.8.2), [v.5.8.1](v.5.8.1), [v.5.8.0](v.5.8.0)

# Tutorials

* [SObjectizer-5.8 Basics](SO-5.8-Tutorials-Basics)
* [Let's look under the SObjectizer's hood](SO-5.8-Tutorials-Under-The-Hood)
* [Writing own tricky thread-pool dispatcher](SO-5.8-Tutorials-TrickyThreadPool-Intro)

Since v.5.8.7 SObjectizer supports C++20 coroutines. [This page](SO-5.8-CppCoroutines-Support) contains the main description on this topic.

ByExample serie:

* [Minimal Ping-Pong](SO-5.8-ByExample-Minimal-Ping-Pong)
* [Periodic Hello World](SO-5.8-ByExample-Periodic-Hello)
* [Change State](SO-5.8-ByExample-Change-State)
* [Subscriptions](SO-5.8-ByExample-Subscriptions)
* [Cooperation Notifications](SO-5.8-ByExample-Cooperation-Notifications)
* [Coop User Resources](SO-5.8-ByExample-Coop-User-Resources)
* [Many Timers](SO-5.8-ByExample-Many-Timers)
* [Exception Reaction](SO-5.8-ByExample-Exception-Reaction)
* [Custom Error Logger](SO-5.8-ByExample-Custom-Error-Logger)
* [Custom Exception Logger](SO-5.8-ByExample-Custom-Exception-Logger)
* [Delivery Filters](SO-5.8-ByExample-Delivery-Filters)
* [Redirect And Transform](SO-5.8-ByExample-Redirect-And-Transform)
* [Queue Size Stats](SO-5.8-ByExample-Queue-Size-Stats)
* [Machine Control](SO-5.8-ByExample-Machine-Control)
* [Work Stealing](SO-5.8-ByExample-Work-Stealing)
* [News Board](SO-5.8-ByExample-News-Board)
* [Producer Consumer MChain](SO-5.8-ByExample-Producer-Consumer-MChain)

In-Depth serie:

* [Agent States](SO-5.8-InDepth-Agent-States)
* [Agents Priorities](SO-5.8-InDepth-Agent-Priorities)
* [Cooperations Of Agents](SO-5.8-InDepth-Coops)
* [Custom Direct Mbox](SO-5.8-InDepth-Custom-Direct-Mbox)
* [Custom Worker Threads](SO-5.8-InDepth-Custom-Worker-Threads)
* [Deadletter Handlers](SO-5.8-InDepth-Deadletter-Handlers)
* [Dispatchers](SO-5.8-InDepth-Dispatchers)
* [Enveloped Messages](SO-5.8-InDepth-Enveloped-Messages)
* [Environment Infrastructures](SO-5.8-InDepth-Environment-Infrastructures)
* [Event Queue Hooks](SO-5.8-InDepth-Event-Queue-Hooks)
* [Exceptions](SO-5.8-InDepth-Exceptions)
* [Locks Factory](SO-5.8-InDepth-Locks-Factory)
* [Message Chains](SO-5.8-InDepth-Message-Chains)
* [Message Delivery Filters](SO-5.8-InDepth-Delivery-Filters)
* [Message Delivery Tracing](SO-5.8-InDepth-Message-Delivery-Tracing)
* [Message Holder](SO-5.8-InDepth-Message-Holder)
* [Message Limits](SO-5.8-InDepth-Message-Limits)
* [Message Sinks](SO-5.8-InDepth-Message-Sinks)
* [Messages Of Arbitrary Types](SO-5.8-InDepth-User-Type-Msg)
* [Mutable Messages](SO-5.8-InDepth-Mutable-Msg)
* [Optional Agent Name](SO-5.8-InDepth-Optional-Agent-Name)
* [Run-Time Monitoring](SO-5.8-InDepth-Runtime-Monitoring)
* [Send Functions](SO-5.8-InDepth-Send-Functions)
* [Stop Guards](SO-5.8-InDepth-Stop-Guards)
* [Subscription Storage](SO-5.8-InDepth-Subscription-Storage)
* [Synchronous Mode For wrapped_env_t Constructor](SO-5.8-InDepth-Synchronous-WrappedEnv-Constructor)
* [Timers](SO-5.8-InDepth-Timers)
* [Unique Subscribers Mbox](SO-5.8-InDepth-Unique-Subscribers-Mbox)

Experimental feature(s):

* [Testing](SO-5.8-Experimental-Testing)

Some howtos...

* [Quick HowTos](SO-5.8-QuickHowTos)

# API Reference Manual

If you need an API Reference Manual then you can build it by yourself using the [Doxygen](https://doxygen.nl/) tool:

```sh
git clone https://github.com/Stiffstream/sobjectizer
cd sobjectizer/doxygen
doxygen
cd ../dev/doc/html
index.html
```

Or you can find an already generated documentation [here](https://stiffstream.com/en/docs/sobjectizer/so_5-8/index.html).
