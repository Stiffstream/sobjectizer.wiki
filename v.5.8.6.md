This page describes changes and new features of v.5.8.6.

Building via MxxRu is no longer supported. The only build tool is CMake.

There is a new CMake option `SOBJECTIZER_SANITIZE` that accepts values `OFF` (the default), `thread` and `address`. If `SOBJECTIZER_SANITIZE` is not `OFF` then the project will be built with the corresponding sanitizer. Please note that sanitizers are supported for GCC and clang only.

The `#pragma once` is no longer used in SObjectizer's header files. Those pragmas have been replaced by old traditional way with `#if !defined` and `#define` instruction to avoid potential problems with `#pragma once` (which isn't standard unfortunately).
