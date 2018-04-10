# Overview

The C++ node has traditionally used `bool` to communicate the result of a function, where false indicates success. This is in line with the convention of zero indicating success for integral error codes in C/C++.

Modern C++ support `std::error_code` which has several advantages over bool/int return codes:

* The error codes are type safe enums. Forgetting to associate an error message leads to a compile error.
* An error code have a descriptive error message attached to it. Instead of repeating error messages several places, you define it once.
* `std::error_code` works great with `std::expected`, a proposed standard for returning Rust-style "Either" values, i.e. either a value or an error code.
* Checking an error is no longer negated, making code more intuitive to read: `if (error) {...}`

# Defining error codes

## Common/shared errors
The file `errors.hpp` lists all the _common_ error codes, which are shared by all Node files. If you add a new common error code, also update `error.cpp` file with a descriptive message (you will get a compile error if you forget)

## File- or class specific errors
Each file or class can define their own error codes, at any level suitable for the use case at hand. For instance, the RPC file contains an error enum at the top of the header file, making the error codes available to all RPC-related classes. 

In other cases, it may make sense to put the error enum inside a class. These error codes will only be available to this specific class.

## Implementation details
There's a bit of setup needed to use error codes in a new module/file/class. This is a one-time job, after which adding new error codes is trivial.

### hpp file
The first step is to to include the error header:

```C++
#include <rai/lib/errors.hpp>
```

Next, define your error codes. In this example, we're adding RPC-related errors. The convention is to put file-level enums in the `rai` namespace, and prefix it with `error_<module name>`. This makes the use-site syntax readable:

```C++
namespace rai
{
enum class error_rpc
{
	unknown,
	control_disabled,
        ...
};
}
```

The final step in the header is to register the enum in the `std` namespace. This is one of few times where it's okay (and required) to do this. We also need to define a `make_error_code` for our enum.

Since this is a lot of boilerplate, a convenience macro is provided. 

Put this line at the end of the header file:

```C++
REGISTER_ERROR_ENUM (rai::error_rpc)
```

### cpp file

To associate error messages with our error codes, we need to implement std::error_category, as well as an implementation of `make_error_code`:

```C++
/** RPC handler errors */
class rpc_handler_error_category : public std::error_category
{
public:
    const char * name () const noexcept override
    {
        return "rpc_handler";
    }

    std::string message (int ev) const override
    {
        // Typesafe exchaustive switch
        switch (static_cast<rai::error_rpc> (ev))
        {
            case rai::error_rpc::unknown:
                return "Unknown error";
            case rai::error_rpc::control_disabled:
                return "RPC control is disabled";
        }
    }
};

/** Make error code for rpc_handler */
std::error_code rai::make_error_code (rai::error_rpc err)
{
    static rpc_handler_error_category error_category{};
    return { static_cast<int> (err), error_category };
}
```

Again, this is a one-time setup for the class or file, after which adding new error messages is just a new entry in the switch.

# Using std:error_code

Here's an example that uses both _common_ and _rpc specific_ error codes:

```C++
void rai::rpc_handler::account_create ()
{
    std::error_code ec;
    if (rpc.config.enable_control)
    {
        auto error (wallet.decode_hex (wallet_text));
        if (!error)
        {
            auto existing (node.wallets.items.find (wallet));
            if (existing != node.wallets.items.end ())
            {
                const bool generate_work = request.get<bool> ("work", true);
                rai::account new_key (existing->second->deterministic_insert (generate_work));
                if (!new_key.is_zero ())
                {
                    ...
                }
                else
                {
                    ec = make_error_code (error_common::wallet_locked);
                }
            }
            else
            {
                ec = make_error_code (error_common::wallet_not_found);
            }
        }
        else
        {
            ec = make_error_code (error_common::bad_wallet_number);
        }
    }
    else
    {
        ec = make_error_code (error_rpc::control_disabled);
    }

    // If there's an error, send an error response
    check_error (response, ec);
}
```

Notice how we're not repeating error strings, but rather uses the message associated with the error code. This ensures that error messages are consistent across the system.

Sometimes an error_code may be of an unknown types. For this, check the category:

```C++
std::error_code ec = process ();

// Is it a block_store error?
if (error.category() == rai::blockstore_error_category::category())
{
    switch (error.value())
    {
        ...
    }
}
```

# Using std::expected

Below is an example of using std::expected with std::error_code. 

We return either an `account_info` object or a `std::error_code`

```C++
expected<rai::account_info, std::error_code> rai::block_store::account_get ()
{
    expected<rai::account_info, std::error_code> res;
    
    if (something_bad)
    {
        res = make_unexpected (make_error_code (error::missing_account));
    }
    else
    {
        rai::account_info info (node->get_account_info ());
        res = info;
    }
    
    return res;
}
```

Later on, let's call account_get and get either an account or an error:

```C++
auto info (store.account_get ());
if (info)
{
    // Success, use account info
    std::cout << "Head: " << info->head << std::endl;
}
else
{
    // Failure, print error message
    std::err << info.error ().message () << std::endl;
}
```