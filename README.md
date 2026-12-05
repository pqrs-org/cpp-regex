[![Build Status](https://github.com/pqrs-org/cpp-regex/workflows/CI/badge.svg)](https://github.com/pqrs-org/cpp-regex/actions)
[![License](https://img.shields.io/badge/license-Boost%20Software%20License-blue.svg)](https://github.com/pqrs-org/cpp-regex/blob/main/LICENSE.md)

# cpp-regex

Utilities of `std::regex`.

## Requirements

cpp-regex depends the following classes.

- [pqrs::hash](https://github.com/pqrs-org/cpp-hash)
- [pqrs::json](https://github.com/pqrs-org/cpp-json)

## Install

Copy `include/pqrs` and `vendor/vendor/include` directories into your include directory.

## Refreshing vendored dependencies

Run the following command from the repository root.

```shell
make -C vendor update
```
