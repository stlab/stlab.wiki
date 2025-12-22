This page is a place to collect my thoughts on the direction of the libraries and organize them into a plan. I'm actively looking for more maintainers and more formal support from another Adobe employee(s).

# Infrastructure

I've been working on stlab/cpp-library as a way to simplify the library's maintenance. The features of the cpp-library used in the 2.2.0 release are auto-version tagging from GitHub release tags and auto dependency tracking for CMake installs to support package managers. The following steps are:

## Unit Test Library

Migrate from Boost Test to doctest, which is faster and has better integration with CMake and VSCode via the Test Mate extension.

## Documentation

As much as it pains me, Hyde hasn't panned out, so the plan is to move to Doxygen. Here is an example of Doxygen [documentation built with cpp-library](https://stlab.github.io/stlab-copy-on-write/). The documentation is automatically built and deployed with every release.

The migration will happen in phases:

- Move non-documentation pages out of the repo. The repo currently contains the library documentation, a set of ["Tips"](https://stlab.cc/tips/), and an archive of the old [stlab wiki](https://stlab.cc/legacy/). These should get moved back to stlab.github.io or to sean-parent.github.io (TBD).
- Migrate the out-of-line library documentation to Doxygen-style inline documentation. I'll try to recover some of the older docs at the same time.
- Enable doxygen.

## Final transition to cpp-library.

# Micro Libraries

The core idea of the cpp-library is to make it easier to support a collection of micro-libraries instead of umbrella libraries. I've pulled out copy-on-write and enum-ops. The forest library will be the next library to be extracted. It was migrated from ASL to STLab but was never removed from ASL. The library's documentation is now split across the two umbrella libraries.

Beyond that, I'll continue to extract components into stand-alone libraries. I'm currently collaborating on what may become a standard proposal for std::common_return_type<>. To vet the change, I'll likely update some of the type-traits related operations (many in ASL) and factor those out at the same time.

# ASL

All of this work also applies to ASL, except that ASL already uses Doxygen. As libraries are factored out of ASL, they will be in the stlab namespace and shimmed into the adobe namespace in the ASL umbrella. See how copy-on-write and enum-ops are handled.

# C++20 Support

Soon (fingers-crossed), the restrictions imposed internally at Adobe to support C++17 will be removed. At that time, the libraries will start to require C++20 as they are updated.

The current `future<>` support for coroutines has some potential issues with how the coroutine handle is managed. This will require some careful review. The channels' coroutine support is rudimentary. Channels intended to enable something like Go's channels with goroutines. They need significant rework and may involve breaking API changes (see section on Chains).

# Chains or Sender

Futures were designed around a partially structured concurrency model. The intention is that continuations are used when the next step is not known, when the async operation has started. i.e., Update a document while waiting for input on the following change. But futures are also used in systems where a fully structured concurrency model would make more sense. There is a cost to attaching a continuation to an operation that is already in flight. Having a lazy model in a fully structured context has some significant benefits. This could be done either through a Sender library (standardized in C++26) or through a library built on my work on chains. This would be a significant addition to the library.

# Rust migration

There is an outstanding draft PR to implement the portable default executor in Rust. Most of the core functionality of the concurrency libraries should be implemented in Rust to improve safety. There are a couple of issues here:

- Rust WASM currently doesn't have full threading support. Some libraries build on Emscripten to enable a non-standard threading model, but this will require some investigation to have a fully portable approach. The portable executor is currently used heavily in WASM products.
- The Rust/C++ interop story is a little complex. This can be mitigated relatively easily by providing a C interface to the underlying capabilities (similar to how libdispatch is used), but it will require some investigation and prototyping.

There is a need in the Rust community for a concurrency library that sits on the platform library when available, so the Rust library should be available as a stand-alone Rust crate for use in a Rust application.
