This page describes changes and new features of v.5.7.3.

# Procedures for closing a mchain have been changed

Method `abstract_message_chain_t::close(close_mode)` is deprecated in v.5.7.3. It will be removed in some next major branch (5.8 probably). A new method that accepts two parameters is introduced. Now, a mchain has to be closed one of the following ways:

```cpp
auto ch1 = create_mchain(env);
auto ch2 = create_mchain(env);
...
// Close mchain and enable exceptions from 'close'.
ch1->close(so_5::exceptions_enabled, so_5::mchain_props::close_mode_t::retain_content);

// Close mchain with termination if 'close' throws.
ch2->close(so_5::terminate_if_throws, so_5::mchain_props::close_mode_t::retain_content);
```

The same changes were performed with helper functions like `close_drop_content` and `close_retain_content`: old versions are deprecated and new ones have been introduced:

```cpp
auto ch1 = create_mchain(env);
auto ch2 = create_mchain(env);
...
// Close mchain and enable exceptions from 'close'.
so_5::close_retain_content(so_5::exceptions_enabled, ch1);

// Close mchain with termination if 'close' throws.
so_5::close_drop_content(so_5::terminate_if_throws, ch2);
```

The motivation behind this change is simple. The experience shows that `close` is often called in contexts like destructors and catch-blocks. Usually, we don't expect exceptions here, but mchain's close can throw, it's a throwing method. So it's good to specify our expectations explicitly. It means that:

```cpp
some_class::~some_class()
{
  comm_ch_.close(so_5::terminate_if_throws, so_5::mchain_props::close_mode_t::drop_content);
}
```

tells about exception safety much more than:

```cpp
some_class::~some_class()
{
  comm_ch_.close(so_5::mchain_props::close_mode_t::drop_content);
}
```

# A possibility to provide own threads to SObjectizer's dispatchers is introduced

Version 5.7.3 introduces two new interfaces `so_5::disp::abstract_work_thread_t` and `so_5::disp::abstract_work_thread_factory_t` that allows to introduce own threads to SObjectizer.

Before v.5.7.3 SObjectizer used `std::thread` for making worker threads for dispatchers. There wasn't a way to use custom worker thread with standard SObjectizer dispatchers. Since v.5.7.3 it can be done that way:

* a user writes own implementation of worker thread via inheriting from `so_5::disp::abstract_work_thread_t` and implementing its pure virtual methods;
* a user writes own thread factory via inheriting from `so_5::disp::abstract_work_thread_factory_t` and implementing its pure virtual methods;
* a user creates an instance of his/her own thread factory and specifies it to the params of a particular dispatcher or to the params of the whole SObjectizer Environment;
* SObjectizer will use the specified factory for making new instances of worker threads.

