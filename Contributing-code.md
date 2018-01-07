# About the code base

RaiBlocks is written in C++11 and supports Linux, macOS and Windows.

## Libraries
To simplify writing cross platform code, we use Boost, including the async IO library (asio) for networking. Make sure you have the latest Boost version installed. On macOS, this is best accomplished via brew.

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

There aren't many hard rules yet, but please do try to follow the style in the file you're editing. There are some guidelines however:

* Set up your editor to use tabs, not spaces. Use spaces for alignment. That way, you can use any tab size you want for you editor, but it will still look correct for other people.
* Open braces go on new lines.
* Spaces before open parenthesis.
* Use `auto` type inference for local variables if it's clear from the context what the type will be. Use you best judgement, sometimes adding explicit types can increase readability <sup>[1](#auto_readability)</sup>


# GitHub

## Fork and do all your work on a branch
RaiBlocks prefers the standard GitHub workflow. You create a fork of the RaiBlocks repository, make branches for features/issues, and commit and push these. 

## Squash commits
In the review process, you may get feedback, commit and push the changes, get more feedback, commit more changes, and son. 

This leads to a messy git history, and makes stuff like bisecting harder.

Once your PR is OK'ed, please squash all the commits into a one <sup>[4](#git_squash)</sup>

## Resolve conflicts

If time passes between your PR submission and the team accepting it, merge conflicts may occur due to new commits. In order for you PR to be accepted, you must resolve these conflicts.

The preferred process is to rebase your changes, resolve any conflicts, and push your changes again. <sup>[2](#git_rebase_conflicts)</sup> <sup>[3](#git_merge_conlicts)</sup>

# References
<a name="auto_readability">[1]</a> http://www.acodersjourney.com/2016/02/c-11-auto/

<a name="git_rebase_conflicts">[2]</a> https://help.github.com/articles/resolving-merge-conflicts-after-a-git-rebase/

<a name="git_merge_conflicts">[3]</a> https://help.github.com/articles/resolving-a-merge-conflict-using-the-command-line/

<a name="git_squash">[4]</a>  https://github.com/todotxt/todo.txt-android/wiki/Squash-All-Commits-Related-to-a-Single-Issue-into-a-Single-Commit