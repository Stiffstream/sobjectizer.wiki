# Introduction

All SObjectizer's dipatchers use two kinds of event queues: multi-producer/single-consumer and multi-producer/multi-consumer queues. Those queues require synchronization for protection of queues' data from access from different threads. Synchronization objects are necessary not only for data protection but also for notification of consumers about appearance of new events (a customer sleeps when event queue is empty and must be awakened on arrival of new event). Until v.5.5.10 combined locking scheme with spinlock and mutex/condition_variable was used. This locking scheme works as described below.

There is a busy waiting part:

* event producer acquires spinlock and stores new event into the queue. Then event producer releases spinlock;
* consumer thread does an busy waiting loop. On each iteration consumer acquires spinlock and checks queue. If queue is empty then consumer releases spinlock and calls std::this_thread::yield method.

Busy waiting works great when message passing is intensive. But if there are some pauses in generation of events then locking scheme switches to usage of mutex and condition variable:

* consumer thread breaks busy waiting loop, acquires mutex and goes to sleep on conditon variable;
* event producer acquires spinlock and see that event queue is empty and consumer is sleeping on condition variable. Producer stores new event into the queue, then acquires mutex and sets up condition variable;
* consumer thread wakes up and returns to event processing with busy waiting loop for new events.

There is a time limit for busy waiting. If there is no new events during some time then consumer thread switches from busy waiting on spinlock to ordinary waiting on mutex/condition_variable. This time limit was one millisecond.

This scheme was implemented as combined_lock abstraction and was used in all dispatchers util v.5.5.10.

Locking with combined_lock is efficient if application is working under the heavy load. But not effiecient on some specific load profiles.

Lets imagine active agent which initiates several periodic messages. All actions are performed by that agent only on arrival of periodic messages. All other time agent do nothing and its working thread is sleeping on empty event queue.

If an application uses just one such active agent the overhead cost of busy waiting is relative small and could be ignored. But if there are several dozens of such agents the overhead cost could be relative high: 3-4% of CPU usage even if application do nothing and all working threads just do busy waiting periodically. Situation could be more dramatic if there are several such application on the same server.

# Locks Factories

To solve this problem v.5.5.10 introduces concept of lock factoris for MPSC queues and v.5.5.11 expands this concept for MPMC queues. An user can specify lock factory during the creation of a dispatcher. Dispatcher will use a lock created by that factory.

There are two lock factories:

* *combined_lock_factory* which creates combined_lock (described above);
* *simple_lock_factory* which creates very simple lock with mutex and condition_variable without any complex schemes with busy waiting or something else.

The combined_lock_factory is still used by default. If this locking scheme is not appropriate for your application it is possible to specify different locking factory (or to specify combined_lock_factory with different busy waiting time).

To specify lock factory it is necessary to use disp_params_t object and the corresponding `make_dispatcher` functions for dispatcher creation. Since v.5.5.11 there are appropriate definitions of disp_params_t types is the dispatcher's namespaces.

There are also namespaces queue_traits with definitions of lock factory functions and other queue-related stuff in dispatchers' namespaces (like `so_5::disp::one_thread::queue_traits` or `so_5::disp::prio_one_thread::strictly_ordered::queue_traits`). Technicaly speaking those queue_traits namespaces are just an alias for `so_5::disp::mpsc_queue_traits` or `so_5::disp::mpmc_queue_traits` namespace.

Because of that the preparation of `disp_params_t` for a dispatcher look similar for different dispatcher types. For example that is for `so_5::disp::one_thread` dispatcher:

```cpp
auto one_thread_disp = so_5::disp::one_thread::make_dispatcher(
  env,
  "file_handler",
  so_5::disp::one_thread::disp_params_t{}.tune_queue_params(
    []( so_5::disp::one_thread::queue_traits::queue_params_t & p ) {
      p.lock_factory( so_5::disp::one_thread::queue_traits::simple_lock_factory();
    } ) );
```

And this is for `so_5::disp::active_obj` dispatcher:

```cpp
auto disp = so_5::disp::active_obj::make_dispatcher(
  env,
  "db_handler",
  // Additional params with specific options for queue's traits.
  so_5::disp::active_obj::disp_params_t{}.tune_queue_params(
    []( so_5::disp::active_obj::queue_traits::queue_params_t & p ) {
      p.lock_factory( so_5::disp::active_obj::queue_traits::simple_lock_factory() );
    } ) );
```

And this is for `so_5::disp::thread_pool` dispatcher:

```cpp
using namespace so_5::disp::thread_pool;
auto disp = make_dispatcher(
  env,
  "db_workers_pool",
  disp_params_t{}
    .thread_count( 16 )
    .tune_queue_params( []( queue_traits::queue_params_t & params ) {
        params.lock_factory( queue_traits::simple_lock_factory() );
      } ) );
```

Please note that lock_factory can be specified only at the moment of the creation of a dispatcher. Lock cannot be changed after the creation of a dispatcher.

Lock factory can be specified for the default dispatcher too. That dispatcher is created automatically by SObjectizer Environment. To specify lock factory for the default dispacher it is necessary to use `so_5::environment_params_t`:

```cpp
so_5::launch( []( so_5::environment_t & env ) { ... },
  []( so_5::environment_params_t & env_params ) {
    using namespace so_5::disp::one_thread;
    // Event queue for the default dispatcher must use mutex as lock.
    env_params.default_disp_params( disp_params_t{}.tune_queue_params(
      []( queue_traits::queue_params_t & queue_params ) {
        queue_params.lock_factory( queue_traits::simple_lock_factory() );
      } ) );
  } );
```

At mentioned above the combined_lock_factory is still used by default. Default waiting time for busy waiting is specified by `default_combined_lock_waiting_time()` function. In v.5.5.10 it is one millisecond. It is possible to set different waiting time by using `combined_lock_factory(duration)` function:

```cpp
auto one_thread_disp = so_5::disp::one_thread::make_dispatcher(
  env,
  "file_handler",
  so_5::disp::one_thread::disp_params_t{}.tune_queue_params(
    []( so_5::disp::one_thread::queue_traits::queue_params_t & p ) {
      p.lock_factory( so_5::disp::one_thread::queue_traits::combined_lock_factory(
        // Switch to mutex after 125us of busy waiting.
        std::chrono::microseconds{125}) );
    } ) );
```

# Default Locks Factory

Before version 5.5.18 it was possible to replace combined_lock_factory with simple_lock_factory only for one separate dispatcher. That is when creating dispatcher in its queue_traits simple_lock_factory is selected. Which was uncomfortable if the application created more than one dispatcher (or even more than ten): one had to remember to configure the queue_traits for each of them.

Even worse if the application uses ready-made library of agents inside of which its own dispatcher instances are created. Likely this library doesn’t provide an opportunity to configure queue_traits for its own dispatchers but uses the default parameters of queue_traits, i.e. combined_lock_factory will be used.

In version 5.5.18 this defect was fixed by adding the feature to set the default lock_factories for the whole SObjectizer Environment. That is if all application’s dispatchers in their queues should use only simple_lock_factory by default this can be configured via environment_params_t since version 5.5.18. For example:

```cpp
so_5::launch( []( so_5::environment_t & env ) {
      ... // Some initial actions.
   },
   []( so_5::environment_params_t & params ) {
      // Use simple_lock_factory for event queues by default.
      params.queue_locks_defaults_manager(
            so_5::make_defaults_manager_for_simple_locks() );
      ...
   } );
```

After that for dispatcher creation the following scenario is used:

1. If the developer set the specific lock_factory in queue_traits for dispatcher then this dispatcher will use the specified lock_factory. Global parameters of SObjectizer Environment are ignored.
2. Otherwise the lock_factory from SObjectizer Environment parameters will be used. In the example above it is simple_lock_factory.

Herewith the application doesn’t care where particular the dispatcher is created: in the application code or in the third-party library. If the lock_factory is not set explicitly when creating dispatcher then the lock_factory will be used by default.

If the developer didn’t set queue_locks_defaults_manager explicitly during SObjectizer Environment start then combined_lock_factory will be used by default.

