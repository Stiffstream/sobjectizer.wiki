# SObjectizer-5.8 Documentation

This page contains documentation for SObjectizer v.5.8

# Obtaining And Building

The actual information about obtaining and building SObjectizer can be found in [README.md](https://github.com/Stiffstream/sobjectizer/blob/v.5.8.0/README.md). Please look to that file for detailed information.

# What's New?

[v.5.8.1](v.5.8.1), [v.5.8.0](v.5.8.0)

# Tutorials

* [SObjectizer-5.8 Basics](SO-5.8-Tutorials-Basics)
* [Let's look under the SObjectizer's hood](SO-5.8-Tutorials-Under-The-Hood)
* [Writing own tricky thread-pool dispatcher](SO-5.8-Tutorials-TrickyThreadPool-Intro)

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
* [Cooperations Of Agents](SO-5.8-InDepth-Coops)
* [Messages Of Arbitrary Types](SO-5.8-InDepth-User-Type-Msg)
* [Message Holder](SO-5.8-InDepth-Message-Holder)
* [Send Functions](SO-5.8-InDepth-Send-Functions)
* [Timers](SO-5.8-InDepth-Timers)
* [Mutable Messages](SO-5.8-InDepth-Mutable-Msg)
* [Dispatchers](SO-5.8-InDepth-Dispatchers)
* [Agents Priorities](SO-5.8-InDepth-Agent-Priorities)
* [Exceptions](SO-5.8-InDepth-Exceptions)
* [Message Chains](SO-5.8-InDepth-Message-Chains)
* [Message Limits](SO-5.8-InDepth-Message-Limits)
* [Environment Infrastructures](SO-5.8-InDepth-Environment-Infrastructures)
* [Run-Time Monitoring](SO-5.8-InDepth-Runtime-Monitoring)
* [Message Delivery Filters](SO-5.8-InDepth-Delivery-Filters)
* [Message Delivery Tracing](SO-5.8-InDepth-Message-Delivery-Tracing)
* [Deadletter Handlers](SO-5.8-InDepth-Deadletter-Handlers)
* [Enveloped Messages](SO-5.8-InDepth-Enveloped-Messages)
* [Event Queue Hooks](SO-5.8-InDepth-Event-Queue-Hooks)
* [Stop Guards](SO-5.8-InDepth-Stop-Guards)
* [Custom Worker Threads](SO-5.8-InDepth-Custom-Worker-Threads)
* [Custom Direct Mbox](SO-5.8-InDepth-Custom-Direct-Mbox)
* [Message Sinks](SO-5.8-InDepth-Message-Sinks)
* [Unique Subscribers Mbox](SO-5.8-InDepth-Unique-Subscribers-Mbox)
* [Locks Factory](SO-5.8-InDepth-Locks-Factory)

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
