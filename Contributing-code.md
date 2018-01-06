# About the code base

RaiBlocks is written in C++11 and supports Linux, macOS and Windows.

## Libraries
To simplify writing cross platform code, we use Boost, including the async IO library (asio). Make sure you have the latest Boost version installed. On macOS, this is best accomplished via brew.

## Git submodules
* cryptopp: Provides the implementation for blake2, AES and other cryptographic schemes.
* phc-winner-argon2: When encrypting with AES, the password first goes through key derivation, and argon2 is our hash of choice for doing that.
* lmdb: The database library used for the ledger and wallet is lmdb, with local patches for Windows. This is very fast and portable key/value store.
* miniupnp: This library is used to do port mapping if the gateway supports it.

## Enabling the Qt Wallet

To build the GUI, set the RAIBLOCKS_GUI flag in cmake. This can be set via the command line, or by using `ccmake` or the CMake GUI.

The desktop wallet uses Qt5, but without the MOC compiler. Hence, you cannot use the signals and slots mechanism.

The majority of the Qt wallet code resides in the `qt` subproject, while the QApplication startup code resides in 'rai_wallet`

# Running tests

It's a good idea to run tests and fix any issues before committing.

To run tests, configure with test networks:

    cmake -DACTIVE_NETWORK=rai_test_network [...]

or use ccmake or the CMake GUI to change the network.

# Code standard

Set up your editor to use tabs, not spaces. Use spaces for alignment. That way, you can use any tab size you want for you editor, but it will still look correct for other people.

# GitHub

## Squash commits


