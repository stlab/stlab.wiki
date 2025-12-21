This page is a place to collect my thoughts on the direction of the libraries and organize them into a plan. I'm actively looking for more maintainers and more formal support from another Adobe employee(s).

# Infrastructure

I've been working on stlab/cpp-library as way to simplify maintenance of the library. The features of cpp-library that are used in the 2.2.0 release are auto-version tagging from the github release tag, and auto dependency tracking for cmake install to support package managers. The next steps are:

## Unit Test Library

Migrate from Boost Test to doctest which is faster and has better integration with CMake and VSCode via the Test Mate extension.

## Documentation

As much as it pains me, Hyde hasn't panned out, so the plan is to move to Doxygen. Here is an example of Doxygen [documentation built with cpp-library](https://stlab.github.io/stlab-copy-on-write/). The documentation is automatically built and deployed with every release.

The migration will happen in a couple of phases.

### Move non 

# Micro Libraries
# C++20 Support (coroutines)
## Futures
## Channels
# Chains or Sender/Receivers