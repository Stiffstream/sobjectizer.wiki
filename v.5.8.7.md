This page describes changes and new features of v.5.8.7.

The main addition to SObjectizer in version 5.8.7 is the support for C++20 coroutines:

* a new namespace `so_5::cpp_coro` for coroutines related stuff;
* a new class template `so_5::cpp_coro::task_t<T>`;
* a new interface `so_5::cpp_coro::scheduler_t` and standard implementation of it in the form or `so_5::cpp_coro::this_thread_scheduler_t` class;
* an async version of `select` function: `so_5::cpp_coro::select` that accepts async message-handlers in `receive_case` clauses;
* agents can now use async event-handlers;
* a new method `so_5::agent_t::so_evt_async_start`.

More details can be found on the [this page](SO-5.8-CppCoroutines-Support).

**ATTENTION.** Since v.5.8.7 SObjectizer requires C++20 as the minimal C++ standard.

There is also a new `so_5::mchain_as_direct_mbox` functionality that allows to use a mchain as the direct_mbox for an agent.
