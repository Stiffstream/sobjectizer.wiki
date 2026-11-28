This page describes support of C++20 coroutines since v5.8.7.

# Special namespace so_5::cpp_coro

Almost all stuff related to C++20 coroutines is collected in the `so_5::cpp_coro` namespace introduced in v5.8.7. Almost all that stuff is available after inclusion of the `so_5/all.hpp` header file.

For example, the `so_5::cpp_coro` namespace contains `tast_t<T>` template that has to be used for all coroutines that should be executed under the control of SObjectizer.

# A "scheduler" abstraction

SObjectizer has an important requirement: the resumption of a coroutine should happen in an appropriate context only.

SObjectizer guarantees for agents that when an agent is bound to a dispatcher then all agent's event-handlers are invoked in the context of that dispatcher. Same guarantee should be provided for coroutines too: if an agent uses `co_await` in its async event-handler then resumption after `so_await` should happen in the context of agent's dispatcher.

A new abstraction was introduced in v5.8.7: a "scheduler" for coroutines. It's represented as the `scheduler_t` interface in `so_5::cpp_coro` namespace. The "scheduler" for coroutines plays almost the same role as the "dispatcher" for ordinary agents.

SObjectizer provides a "scheduler" for agents automatically. It means that no additional actions are required if we want to use coroutines in async event-handlers. But if someone needs to use coroutines outside of agents (with mchains, for example) then it's necessary to create and provide a "scheduler" by hand. For example, an instance of `this_thread_scheduler_t` could be used for binding coroutines to the current thread.

## The current "scheduler"

It's required to set the current "scheduler" for the current thread if we want to use a coroutine (for example, by calling an async `select` version). It could looks like that:

```cpp
so_5::wrapped_env_t sobj; // SObjectizer Environment to be used.
so_5::cpp_coro::this_thread_scheduler_t scheduler{ sobj.environment() }; // The scheduler.
so_5::cpp_coro::current_scheduler_setter_t current_scheduler{ scheduler }; // The setter.
````

We create an instance of "scheduler" and set this scheduler as the current one for the current thread. This scheduler will be treated as the current while an instance of `current_scheduler_setter_t` lives.

When the current scheduler is set we can safely call async `select`, for example.

SObjectizer automatically sets the current scheduler for agents, so there is no need to do it manually. Because of that an async `select` can be called in async event-handled without using `current_scheduler_setter_t`.

# An async version of the "select" function

The async version of `select` function was introduced in SObjectizer-5.8.7.

The async `select` is a twin of the old synchronous one, but lives in the `so_5::cpp_coro` namespace. The main difference is a possibility to use async message-handlers for incoming messages:

```cpp
co_await so_5::cpp_coro::select(
  so_5::from_all().handle_n(1),
  so_5::receive_case(some_channel,
    // Ordinary synchronous message-handler.
    [](so_5::mhood_t<first_msg> cmd) {...},
    // An async message-handler for an incoming message.
    [](so_5::mhood_t<second_msg> cmd) -> so_5::cpp_coro::task_t<void> {...}));
```

An async message-handler can run other coroutines, for example, a nested async `select`:

```cpp
co_await so_5::cpp_coro::select(
  so_5::from_all().handle_n(1),
  so_5::receive_case(some_channel,
    // Ordinary synchronous message-handler.
    [](so_5::mhood_t<first_msg> cmd) {...},
    // An async message-handler for an incoming message.
    [](so_5::mhood_t<second_msg> cmd) -> so_5::cpp_coro::task_t<void> {
      // A nested call to async `select`.
      co_await so_5::cpp_coro::select(...);
      ...
    }));
```

Async message-handler can be used for handling incoming messages only (it means that async message-handler could only be specified in `receive_case`, but not in `send_case`).

## There is no async version of "receive" function

Only async `select` was introduced in SObjectizer-5.8.7. It's because there is an opinion that `select` could easily replace `receive` in almost all scenarios.

If you have a need in the async version of `receive` please open an issue and share your use case with us.

# C++20 coroutines and agents

## Support of C++20 coroutines has to be enabled explicitly

There is no support for C++20 coroutines for agents by default, this support has to be turned on manually:

```cpp
class my_agent_with_coros : public so_5::agent_t {
public:
  my_agent_with_coros(context_t ctx)
    : so_5::agent_t{ ctx + so_5::enable_cpp_coro() }
```

Without the `so_5::enable_cpp_coro()` call an agent will be unable to make subscriptions for async event-handlers.

The motivation for the introduction of `so_5::enable_cpp_coro` is simple: an agent with coroutines requires some more internal data (like a separate demand queue and storage for the current-top-level-task). That additional data increases memory consumption and leads to some degradation of message delivery speed (this is described in another section).

Many agents don't use coroutines so there is no need for such additional data. So this data will be created and bound to the agent only if `so_5::enable_cpp_coro` is called.

## An async event-handler should return "so_5::cpp_coro::task_t<void>"

An async event-handler of an agent should return `so_5::cpp_coro::task_t<void>`, just like an async message-handler in the async `select` function. The `so_5::cpp_coro::task_t<void>` as the return value tells the SObjectizer that the event-handler is asynchronous.

The subscription is made the usual way, nothing was changed here:

```cpp
void my_agent_with_coros::so_define_agent() {
  so_subscribe_self()
    // A method as an event-handler.
    .event(&my_agent_with_coros::evt_async_event)
    // A lambda as an event-handler.
    .event([this](mhood_t<some_msg> cmd) -> so_5::cpp_coro::task_t<void> {
      ...
    });
  ...
}
so_5::cpp_coro::task_t<void> my_agent_with_coros::evt_async_event(
  mhood_t<another_msg> cmd) {
  ...
}
```
## All event-handlers of an agent will wait while an async event-handler completes

Let's see a simple example:

```cpp
class demo : public so_5::agen_t {
  // An async event-handler.
  so_5::cpp_coro::task_t<void> evt_a(msg_a) {
    co_await ...;
  }
  // Sync handlers.
  void evt_b(msg_b) {...}
  void evt_c(msg_c) {...}

  void so_define_agent() override {
    so_subscribe_self()
      .event(&demo::evt_a)
      .event(&demo::evt_b)
      .event(&demo::evt_c)
      ;
  }
  void so_evt_start() override {
    so_5::send<msg_a>(*this, ...);
    so_5::send<msg_b>(*this, ...);
    so_5::send<msg_c>(*this, ...);
  }
  ...
};
```

Three messages, A, B and C, will be sent by the agent to itself at the start. When `so_evt_start` completes the event-queue of the agent will hold three demands (one for every message).

The demand for A message will be extracted and executed first. But because `evt_a` is an async event-handler the handler could be suspended by an internal `co_await`. When this happens the dispatcher gets a possibility to continue handling the pending demands. But the demands for B and C messages won't be affected. They will wait until `evt_a` is resumed and completed.

## How does SObjectizer handle async event-handlers?

The key aspect of SObjectizer-5.8.7 is separation between dispatchers and async event-handlers. The dispatchers know almost nothing about coroutines and do not care about them, the dispatchers see only synchronous demand handlers.

It became possible because of two tricks used during the development of v5.8.7.

### Automatic serving of an async event-handler by tho synchronous demand handlers

SObjectizer executes an async event-handler by using two hidden synchronous demand handlers.

The first of those handlers is the starter. It's called when an agent receives the subscribed message. The starter creates a coroutine for the async event-handler in an initially suspended state. Then stores this coroutine inside the agent (this coroutine is called current-top-level-task).

It means that an agent either has current-top-level-task (an async event-handler has been invoked but not finished yet) or doesn't (all started async event-handlers have finished).

As told earlier the starter creates a coroutine in suspended state and stores it as current-top-level-task. This coroutine is suspended because `so_5::cpp_coro::task_t` implements the lazy start. The starter also calls the `resume` method for the current-top-level-task for the first resumption of it -- this is the actual start of async event-handler.

After the completion of `resume` the starter checks the coroutine status. If the coroutine is completed (e.g. `std::coroutine_handle::done` returns `true`) then the starter drops the current-top-level-task and completes the async event-handler.

But if the current-top-level-task is not completed, then the starter finishes its work.

In both cases the dispatcher sees the completion of the current demand handler (the starter). That allows the dispatcher to continue to serve other pending demands.

Let's assume that a user writes something like that:

```cpp
class my_agent : public so_5::agent_t
{
  // The async event-handler written by the user.
  so_5::cpp_coro::task_t<void> my_async_handler(mhood_t<msg>) {...}

  void so_define_agent() override {
    // Subscription of the async handler.
    so_subscribe_self(&my_agent::my_async_handler);
    ...
  }
};
```

It's pretty accurate to say that this code is transformed to something like that:

```cpp
class my_agent : public so_5::agent_t
{
  // The async event-handler written by the user.
  so_5::cpp_coro::task_t<void> my_async_handler(mhood_t<msg>) {...}

  void so_define_agent() override {
    // Subscription of the async handler.
    so_subscribe_self(
      // The code for the starter for my_async_handler created by SO-5.
      [this](so_5::message_t original_msg) {
        // Make the coroutine and obtain its handle.
        std::coroutine_handle<> coro_handle =
          so_5::impl::create_initially_suspended_coro(
            this,
            std::move(original_msg),
            &my_agent::my_async_handler);
        // Save the coroutine as the current one.
        this->so5_internals_store_current_top_level_task(coro_handle);
        // The first resume for the coroutine.
        coro_handle.resume();
        if(coro_handle.done()) {
          // Coroutine completed.
          this->so5_internals_drop_current_top_level_task();
        }
        // No more actions required. This is the end of the sync starter.
      }
    );
    ...
  }
};
```

The agent with a non-finished async event-handler will be marked as "suspended". It will stay with this status until a special `cpp_coro_resume` demand arrives for it.

When `cpp_coro_resume` demand arrives the second wrapper is used (we can call this wrapper "resumer"). The resumer calls `resume` for the current-top-level-task yet another time and checks the completion of the coroutine. If the coroutine is finished then the current-top-level-task is dropped and the agent is marked as "resumed".

If the current-top-level-task is not completed then the agent will hold its "suspended" status.

In either case the resumer finishes and the dispatcher sees the completion of the current demand handler and continues serving the demands.

### Local event-queues for agents with C++20 coroutines

A dispatcher in SObjectizer can serve multiple agents bound to it. Some dispatchers (like one_thread) bind several agents to the same worker thread. When an agent becomes "suspended" in an async event-handler the dispatcher should have a possibility to run demand handlers for other agents on the same worker thread.

To enable such behaviour agents with C++20 coroutines use their own local event-queues. It means that when an agent with coroutine receives a subscribed message and execution_demand is created this execution_demand will be stored in the agent's local event-queue, not in the original event-queue provided by the dispatcher.

If the local event-queue for the agent was empty then a special `wakeup` demand will be pushed to the actual dispatcher's event-queue. If the local queue wasn't empty then nothing happens because the `wakeup` demand is already in the dispatcher's queue and the agent has to wait while this `wakeup` demand will be extracted.

While the `wakeup` demand is in the dispatcher's queue several new messages may be received by the agent. All execution_demands for those messages will be stored in the local event-queue. So it may happen that the local event-queue holds, for example, 100 execution_demands while the `wakeup` demand waits its turn in the dispatcher's queue.

When the dispatcher extracts `wakeup` demand and calls the handler for it then execution_demands from the local event-queue are extracted and processed by the agent. This processing stops when non-finished current-top-level-task is detected. In such a case handling of the `wakeup` demand finishes and the dispatcher switches to handling other demands from its original event-queue.

![Agent with local event-queue](so-5.8-docs/tutorials/img/agent_with_local_queue.png)

If the agent becomes "suspended" because of non-finished current-top-level-task the demands from the agent's local event-queue won't be extracted until the special `cpp_coro_resume` demand arrives. The `cpp_coro_resume` could be seen as an analogue of the `wakeup` demand, but there is a difference: the `wakeup` demand is pushed to the dispatcher queue by the agent itself, the `cpp_coro_resume` is pushed by the scheduler for the agent when the scheduler decides that the current-top-level-task could be resumed.

### All event-handlers of agents with coroutines are treated as non-thread-safe

It's a consequence of the existence of the current-top-level-task. There could be just one that task started on a SObjectizer-related thread. Even if an agent is bound to the adv_thread_pool dispatcher. Even if async event-handlers of this agent were subscribed as thread-safe ones -- they will be treated as non-thread-safe anyway.

It means that there is no sense to bind agents with coroutines to the adv_thread_pool dispatcher.

### The limits for agent's local event-queue

An agent may collect a big amount of execution_demands in its local event-queue before the `wakeup` demand will be extracted and executed by the dispatcher. When the handler for `wakeup` demand starts the dispatcher thread will be blocked by serving execution_demands from the agent's local queue. It may lead to cases when demands for other agents bound to the same worker thread will wait too long.

To avoid such cases there is a limit for the number of execution_demands to be handled at once. By default it is 8. If eight demands are extracted but the local event-queue is still not empty then a new `wakeup` demand will be pushed to the original dispatcher queue and processing of the current `wakeup` demands completes. The remaining execution_demands from the local event-queue will wait for this next `wakeup` demand.

This value can be tuned in `so_5::enable_cpp_coro`:

```cpp
my_agent::my_agent(context_t ctx)
  : so_5::agent_t{ctx + so_5::enable_cpp_coro().sequential_limit(64)}
{...}
```

There is also a limit for the size of the local event-queue. By default it is a million demands. If this limit is exceeded then the whole application will be killed via `std::abort`.

This limit can also be tuned in `so_5::enable_cpp_coro`:

```cpp
my_agent::my_agent(context_t ctx)
  : so_5::agent_t{ctx + so_5::enable_cpp_coro().max_local_queue_size(1024)}
{...}
```

### Storing execution_demands in agent's local event-queue decreases the performance

Buffering of excution_demands in agent's local event-queue is not free: it's necessary to lock the local event-queue and store a demand here, then (if there is no `wakeup` demand yet) lock the original dispatcher queue and push the `wakeup` demand to it. This work with two queues may lead to noticeable performance degradation. In worst cases -- when the local event-queue is empty and there is no `wakeup` demand -- the price of serving demands may be two times higher than in usual agents without coroutines.

## Not all dispatchers could support agents with C++20 coroutines

Dispatchers do not see C++20 coroutines because SObjectizer hides the coroutines behind ordinary synchronous demand handlers. But the fact that an agent could be suspended for some time and the dispatcher starts handling demands for other agents may contradict the dispatcher's purpose.

For example, there is `prio_one_thread::strictly_ordered` dispatcher that guarantees that demands for low-priority agents will be handled only if all event-handlers of high-priority agents are completed.

If a high-priority agent is bound to such a dispatcher and its async event-handler is suspended then `prio_one_thread::strictly_ordered` dispatcher doesn't know about this suspension and will start handling demands for low-priority demands. Thus the guarantee will be broken.

To avoid such a problem every type of dispatcher has to tell if it supports suspension of agents in C++20 coroutines or not. A new method `does_support_cpp_coro_suspension` was added to the `disp_binder_t` interface. By default it returns `false` -- that means that the dispatcher is not compatible with agent suspension.

An attempt to bind an agent with enabled coroutines to a dispatcher that returns `false` from `does_support_cpp_coro_suspension` leads to an exception.

Most of the standard dispatchers from SObjectizer implement this method to return `true`. The only exception is the mentioned `prio_one_thread::strictly_ordered` dispatcher.

If you have your own dispatchers then you have to implement the `does_support_cpp_coro_suspension` during switching to SObjectizer-5.8.7. This is not mandatory, but without this modification your dispatcher would be incompatible with agents with async event-handlers.

## A new so_evt_async_start method in agent_t class

There is a new virtual method:

```cpp
so_5::cpp_coro::task_t<void> so_evt_async_start();
```

This method has a default empty implementation in `agent_t` -- that implementation contains only `co_return`.

This method is intended for cases when an agent has to start by launching a coroutine. It allows to avoid writing boilerplate code like that:

```cpp
class agent_with_async_start : public so_5::agent_t {
  // A special signal to run starting async event-handler.
  struct msg_async_start final : public so_5::signal_t {};
  ...
  void so_define_agent() override {
    so_subscribe_selt().event(&agent_with_async_start::evt_async_start);
    ...
  }
  void so_evt_start() override {
    // Send a signal to initiate the starting async event-handler.
    so_5::send<msg_async_start>(*this);
  }
  ...
  so_5::cpp_coro::task_t<void>
  evt_async_start(mhood_t<msg_async_start>) {
    ... // Only now can we do something useful.
  }
};
```

Instead of all of that `so_evt_async_start` can be used:

```cpp
class agent_with_async_start : public so_5::agent_t {
  ...
  so_5::cpp_coro::task_t<void> so_evt_async_start() override {
    ... // We can do what we need right now.
  }
};
```

If `so_5::enable_cpp_coro` is used for an agent then `so_evt_async_start` will be run automatically just after completion of `so_evt_start`.

It allows mixing starting actions in `so_evt_start` and `so_evt_async_start`. For example:

```cpp
class my_basic_agent : public so_5::agent_t {
  ...
  void so_evt_start() override {
    ... // Some initial synchronous actions.
  }
};

class my_agent_with_coro : public my_basic_agent {
public:
  my_agent_with_coro(context_t ctx)
    : my_basic_agent{ctx + so_5::enable_cpp_coro()}
  {...}

  void so_evt_start() override {
    // Do initial actions from the base class.
    my_basic_agent::so_evt_start();
    ... // Then initial actions from this class.
  }

  so_5::cpp_coro::task_t<void> so_evt_async_start() override {
    ... // Async initial actions.
  }
};

class my_derived_agent : public my_agent_with_coro {
  void so_evt_start() override {
    ... // Initial actions from this class.
    // Then initial actions from the base classes.
    so_evt_start();
  }
  ...
};
```

When an agent of type `my_derived_agent` is started then its `so_evt_start` will be called (and inherited `so_evt_start` method will be called from it). And only then the inherited `so_evt_async_start` will be invoked.

**NOTE.** The `so_evt_async_start` is called just after completion of `so_evt_start`. There is no chance that any of the event-handlers could be called between `so_evt_start` and `so_evt_async_start`.

**ATTENTION.** If `so_evt_start` throws then `so_evt_async_start` is not called at all. Even if `ignore_exception` is used as `exception_reaction` for the agent.

# Automatic wrapping of foreign coroutines in so_5::cpp_coro::task_t

Let's see what happens when we call a foreign coroutine in an async event- or message-handler:

```cpp
so_5::cpp_coro::task_t<void> my_agent::evt_some(some_msg cmd) { // (0)
  ...
  co_await some_3rd_party_lib::async_function(...); // (1)
  ... // (2)
}
```

SObjectizer-related coroutine is started at the point (0) as an async event-handler.

A call to foreign coroutine at the point (1) happens on the worker thread provided by SObjectizer for my_agent. But inside the `async_function` the execution can be switched to another working context that is controlled by some_3rd_party_lib. As a consequence SObjectizer-related coroutine may be resumed in a foreign context and we can find that at point (2) the my_agent is running on the context that is not related to the agent's dispatcher.

This breaks the guarantee provided by SObjectizer that event-handlers of agents are run only on worker threads provided by SObjectizer dispatchers.

To avoid such a breakage the SObjectizer-5.8.7 uses a special trick: the `so_5::cpp_coro::task_t::promise_type` has `await_transform` method. This method checks the Awaiter type and creates a special wrapper if the Awaiter is not SObjectizer-related.

It means that at the point (1) a special wrapper will be created around a coroutine async_function from some_3rd_party_lib. When the async_function resumes in the context controlled by some_3rd_party_lib then this special wrapper will be resumed in that context too. But this special wrapper doesn't wake up the evt_some coroutine right here. Instead it pushes `cpp_coro_resume` demand to the my_agent dispatcher.

When the `cpp_coro_resume` is extracted and run by the my_agent's dispatcher the evt_some is resumed at point (2). And this resumption happens in the appropriate context controlled by SObjectizer.

The same trick is applied also in a case of an async message-handler in the `select` function:

```cpp
co_await so_5::cpp_coro::select(so_5::from_all().handle_n(1),
  so_5::receive_case(ch,
    [](some_message cmd) -> so_5::cpp_coro::task_t<void> { // (0)
      ...
      co_await some_3rd_party_lib::async_function(...); // (1)
      ... // (2)
    }));
```

# Some coroutines-related actions are performed in noexcept contexts

Several important functions related to coroutines are `noexcept`. It means that an exception thrown in one of those functions will kill the whole application via `std::terminate`.

For example, `wakeup` and `cpp_coro_resume` demands are pushed to dispatchers queues in `noexcept` functions. There is a chance that a push attempt fails for some reason: if a dispatcher uses dynamic memory (like all standard dispatchers do) then the `std::bad_alloc` may be thrown. In such a case the normal work of the application can't be continued because if `wakeup` or `cpp_coro_resume` is lost, then the target agent will stop working and can't be removed from the SObjectizer Environment.

That is why such a decision was made: if such an important operation like pushing the `cpp_coro_resume` demand fails then the application has to be killed because otherwise it will become dysfunctional.
