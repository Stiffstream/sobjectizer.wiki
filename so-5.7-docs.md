# SObjectizer-5.7 Documentation

This page contains documentation for SObjectizer v.5.7

# Obtaining And Building

The actual information about obtaining and building SObjectizer can be found in [README.md](https://github.com/Stiffstream/sobjectizer/blob/v.5.7.0/README.md). Please look to that file for detailed information.

# What's New?

[v.5.7.5](v.5.7.5), [v.5.7.4](v.5.7.4), [v.5.7.3](v.5.7.3), [v.5.7.2](v.5.7.2), [v.5.7.1](v.5.7.1), [v.5.7.0](v.5.7.0)

# Tutorials

* [SObjectizer-5.7 Basics](SO-5.7-Tutorials-Basics)
* [Let's look under the SObjectizer's hood](SO-5.7-Tutorials-Under-The-Hood)
* [Writing own tricky thread-pool dispatcher](SO-5.7-Tutorials-TrickyThreadPool-Intro)

In-Depth serie:

* [Agent States](SO-5.7-InDepth-Agent-States)
* [Cooperations Of Agents](SO-5.7-InDepth-Coops)
* [Messages Of Arbitrary Types](SO-5.7-InDepth-User-Type-Msg)
* [Message Holder](SO-5.7-InDepth-Message-Holder)
* [Send Functions](SO-5.7-InDepth-Send-Functions)
* [Timers](SO-5.7-InDepth-Timers)
* [Mutable Messages](SO-5.7-InDepth-Mutable-Msg)
* [Dispatchers](SO-5.7-InDepth-Dispatchers)
* [Agents Priorities](SO-5.7-InDepth-Agent-Priorities)
* [Exceptions](SO-5.7-InDepth-Exceptions)
* [Message Chains](SO-5.7-InDepth-Message-Chains)
* [Message Limits](SO-5.7-InDepth-Message-Limits)
* [Environment Infrastructures](SO-5.7-InDepth-Environment-Infrastructures)
* [Run-Time Monitoring](SO-5.7-InDepth-Runtime-Monitoring)
* [Message Delivery Filters](SO-5.7-InDepth-Delivery-Filters)
* [Message Delivery Tracing](SO-5.7-InDepth-Message-Delivery-Tracing)
* [Deadletter Handlers](SO-5.7-InDepth-Deadletter-Handlers)
* [Enveloped Messages](SO-5.7-InDepth-Enveloped-Messages)
* [Event Queue Hooks](SO-5.7-InDepth-Event-Queue-Hooks)
* [Stop Guards](SO-5.7-InDepth-Stop-Guards)
* [Custom Worker Threads](SO-5.7-InDepth-Custom-Worker-Threads)
* [Custom Direct Mbox](SO-5.7-InDepth-Custom-Direct-Mbox)

Experimental feature(s):

* [Testing](SO-5.7-Experimental-Testing)

# API Reference Manual

If you need an API Reference Manual then you can build it by yourself using the [Doxygen](https://doxygen.nl/) tool:

```sh
git clone https://github.com/Stiffstream/sobjectizer
cd sobjectizer/doxygen
doxygen
cd ../dev/doc/html
index.html
```

Or you can find an already generated documentation [here](https://stiffstream.com/en/docs/sobjectizer/so_5-7/index.html).



