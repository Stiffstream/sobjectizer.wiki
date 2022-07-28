# SObjectizer-5.6 Documentation

This page contains documentation for SObjectizer v.5.6

# Obtaining And Building

The actual information about obtaining and building SObjectizer can be found in [README.md](https://github.com/Stiffstream/sobjectizer/blob/v.5.6.0.2/README.md). Please look to that file for detailed information.

# What's New?

[v.5.6.1](v.5.6.1), [v.5.6.0](v.5.6.0)

# Tutorials

* [SObjectizer-5.6 Basics](SO-5.6-Tutorials-Basics)
* [Let's look under the SObjectizer's hood](SO-5.6-Tutorials-Under-The-Hood)
* [Writing own tricky thread-pool dispatcher](SO-5.6-Tutorials-TrickyThreadPool-Intro)

In-Depth serie:

* [Agent States](SO-5.6-InDepth-Agent-States)
* [Messages Of Arbitrary Types](SO-5.6-InDepth-User-Type-Msg)
* [Send Functions](SO-5.6-InDepth-Send-Functions)
* [Timers](SO-5.6-InDepth-Timers)
* [Mutable Messages](SO-5.6-InDepth-Mutable-Msg)
* [Dispatchers](SO-5.6-InDepth-Dispatchers)
* [Agents Priorities](SO-5.6-InDepth-Agent-Priorities)
* [Exceptions](SO-5.6-InDepth-Exceptions)
* [Message Chains](SO-5.6-InDepth-Message-Chains)
* [Message Limits](SO-5.6-InDepth-Message-Limits)
* [Environment Infrastructures](SO-5.6-InDepth-Environment-Infrastructures)
* [Run-Time Monitoring](SO-5.6-InDepth-Runtime-Monitoring)
* [Message Delivery Filters](SO-5.6-InDepth-Delivery-Filters)
* [Message Delivery Tracing](SO-5.6-InDepth-Message-Delivery-Tracing)
* [Enveloped Messages](SO-5.6-InDepth-Enveloped-Messages)
* [Event Queue Hooks](SO-5.6-InDepth-Event-Queue-Hooks)

Experimental feature(s):

* [Testing](SO-5.6-Experimental-Testing)

# API Reference Manual

If you need an API Reference Manual then you can build it by yourself using the [Doxygen](https://doxygen.nl/) tool:

```sh
git clone https://github.com/Stiffstream/sobjectizer
cd sobjectizer/doxygen
doxygen
cd ../dev/doc/html
index.html
```

Or you can find an already generated documentation [here](https://stiffstream.com/en/docs/sobjectizer/so_5-6/index.html).
