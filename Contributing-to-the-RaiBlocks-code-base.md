# About the code base

RaiBlocks is written in C++11 and supports Linux, macOS and Windows. To simplify writing cross platform code, we use Boost, including the async IO library (asio)

## Qt GUI

To build the GUI, set the RAIBLOCKS_GUI flag in CMakeLists.txt. This can be set via the command line, or by using `ccmake` or the CMake GUI.

The desktop wallet uses Qt5, but without the MOC compiler. Hence, you cannot use the signals and slots mechanism.

# Run tests

It's a good idea to run tests and fix any issues before committing.

To run tests, configure with test networks:

    cmake -DACTIVE_NETWORK=rai_test_network [...]

or use ccmake or the CMake GUI to change the network.

# Code standard

Set up your editor to use tabs, not spaces. Use spaces for alignment. That way, you can use any tab size you want for you editor, but it will still look correct for other people.

# GitHub

## Squash commits


