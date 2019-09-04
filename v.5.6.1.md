**NOTE. This page is under construction!**

This page describes changes and new features of v.5.6.0.

# Extensible-select is added

There was a problem with `select()` function in the previous versions of SObjectizer: `select()` or `prepare_select()` required that list of mchains to listen was known at the compile time. For example, this code was OK:
```cpp
void wait_for_ack(so_5::mchain_t ch1, so_5::mchain_t ch2, so_5::mchain_t ch3) {
   so_5::select(so_5::from_all().handle_n(1),
      case_(ch1, [](ack) {...}),
      case_(ch2, [](ack) {...}),
      case_(ch3, [](ack) {...}));
   ...
}
```
but that was imposible:
```cpp
void wait_for_ack(const std::vector<so_5::mchain_t> & chains) {
   ? // How to pass a case for every chain from chains to select()?
}
```
*Extensible-select* is introduced in v.5.6.1. That feature allows to solve the problem shown above that way:
```cpp
void wait_for_ack(const std::vector<so_5::mchain_t> & chains) {
   auto sel = so_5::make_extensible_select(so_5::from_all().handle_n(1));
   for(auto & ch : chains)
      so_5::add_select_cases(sel, case_(ch, [](ack) {...}));
   so_5::select(sel);
}
```
**NOTE.** Extensible-select object returned by `make_extensible_select` is thread-safe. It means that `add_select_cases` can be called from the different threads at the same time. But if that object is passed to `select()` function it can't be modified or passed to another call to `select()` until the first `select()` finishes its work.