This page describes changes and new features of v.5.7.0.

# Changes for the select() function

There is a set of significant changes for the `select()` function in v.5.7.0 and those changes break compatibility with the previous versions of SObjectizer-5. Switching to v.5.7.0 will require rewriting code where `select()` is used.

## There is no more case_() function, receive_case() should be used instead

Helper function `case_()` that describes receive-case for `select()` was removed. The similar function but with new name `receive_case()` is introduced in v.5.7.0. Because of that fragments like that:

```cpp
select(from_all().handle_n(1),
   case_(ch1, ...),
   case_(ch2, ...),
   case_(ch3, ...));
```
should be rewritten that way:

```cpp
select(from_all().handle_n(1),
   receive_case(ch1, ...),
   receive_case(ch2, ...),
   receive_case(ch3, ...));
```

## select() now supports sending of messages

## select() returns mchain_select_result_t instead of mchain_receive_result_t

**TO BE WRITTEN!**

