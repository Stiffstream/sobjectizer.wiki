This page describes changes and new features of v.5.7.0.

# Changes for the select() function

There is a set of significant changes for the `select()` function in v.5.7.0 and those changes break compatibility with the previous versions of SObjectizer-5. Switching to v.5.7.0 will require rewriting code where `select()` is used.

## There is no more case_() function, receive_case() should be used instead

Helper function `case_()` that describes receive-case for `select()` was removed. The similar function but with new name `receive_case()` is introduced in v.5.7.0. Because of that fragments like that:

```cpp
using namespace so_5;

select(from_all().handle_n(1),
   case_(ch1, ...),
   case_(ch2, ...),
   case_(ch3, ...));
```
should be rewritten that way:

```cpp
using namespace so_5;

select(from_all().handle_n(1),
   receive_case(ch1, ...),
   receive_case(ch2, ...),
   receive_case(ch3, ...));
```

## select() now supports sending of messages

Since v.5.7.0 SObjectizer's `select()` supports sending of messages. For example:

```cpp
using namespace so_5;

select(from_all().handle_n(1),
   send_case(ch1, message_holder_t<outgoing_msg>::make(...), []{...}),
   receive_case(ch2, [](mhood_t<incoming_msg> cmd) {...}));
```
This call to `select()` performs sending a message of type `outgoing_msg` into `ch1` or receiving a message of type `incoming_msg` from `ch2`.

SObjectizer's `select()` can handle sending to several chains:

```cpp
using namespace so_5;

select(from_all().handle_n(3),
   send_case(ch1, message_holder_t<first_message>::make(...), []{...}),
   send_case(ch2, message_holder_t<second_message>::make(...), []{...}),
   send_case(ch3, message_holder_t<third_message>::make(...), []{...}));
```
This call to `select()` returns only when all three messages are sent to the corresponding chains (or if some chain is closed).

Note that modificators like `empty_timeout()`, `no_wait_on_empty()` and `total_time()` are supported for `select()` with `send_case()`:
```cpp
using namespace so_5;

// Return immediately if all chains are full.
select(from_all().handle_n(3).no_wait_on_empty(),
   send_case(ch1, message_holder_t<first_message>::make(...), []{...}),
   send_case(ch2, message_holder_t<second_message>::make(...), []{...}),
   send_case(ch3, message_holder_t<third_message>::make(...), []{...}));

// Wait no more than 3s.
select(from_all().handle_n(3).total_time(3s),
   send_case(ch1, message_holder_t<first_message>::make(...), []{...}),
   send_case(ch2, message_holder_t<second_message>::make(...), []{...}),
   send_case(ch3, message_holder_t<third_message>::make(...), []{...}));
```
Usage of `no_wait_on_empty()` or `empty_timeout()` for send-cases may look contradictory but those names are kept for compatibility reasons.

## select() returns mchain_select_result_t instead of mchain_receive_result_t

**TO BE WRITTEN!**

