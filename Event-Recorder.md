# Overview

The event recorder is a diagnostics tools that enables you to follow a block hash throughout the system. Other types of events may be added in the future.

## Usage

```
rai_node 
   --events 
   --hash <block hash> 
   --count <max entries per category> 
   --data_path <optional data path>
```

## Config

The optional "recorder" node in `config.json` configures the event recorder.

Sample with default values:
```
    "node": {
        "recorder": {
                "enabled": "false",
    		"record_transactions": "false",
                "record_stacktraces": "false"
        },
    ...
```

## Storage

Events are recorded in `events.ldb` in the same directory as `data.ldb`, which is controlled by --data_path unless you want to use default locations.

When the recorder is active, a large amount of data is produced in the event database, and nothing is ever deleted. To start a new diagnostics run, stop the process, delete the `events.ldb` file and start the node again.

The events database is not created if recording is turned off.

## Sample output

Checking a hash with no forks during bootstrap:
```
#rai_node --events --hash ed61ed73378277a483da720946484ee3954b0535315308a30deefc73b16252b2 --count 5

bootstrap_pull_receive
    #19977325, 08/30 13:47:36, endpoint: 5.9.31.82
confirm_req_in
    #11311144, 08/30 13:16:16, endpoint: 46.101.191.207
confirm_req_out
    #21602412, 08/30 13:54:02, endpoint: 77.15.180.45
    #21602408, 08/30 13:54:02, endpoint: 85.145.233.142
    #21602403, 08/30 13:54:02, endpoint: 18.207.125.92
    #21602402, 08/30 13:54:02, endpoint: 212.237.6.20
    356 more...
confirm_ack_in
    #21602866, 08/30 13:54:02, endpoint: 18.207.125.92
    #21602859, 08/30 13:54:02, endpoint: 18.207.125.92
    #21602699, 08/30 13:54:02, endpoint: 212.237.6.20
    #21602698, 08/30 13:54:02, endpoint: 212.237.6.20
    288 more...
ledger_processed
    #20921465, 08/30 13:51:09
    #20137661, 08/30 13:48:12
    #11428962, 08/30 13:16:37
block_observer_called
    #21563490, 08/30 13:53:51
gap_previous
    #20137662, 08/30 13:48:12, previous: 03B0C812D4A5FB797C2F6EBBB27C4ED7D3D028A0A30AB9A2AF6B89D87D9D85AC
    #11428963, 08/30 13:16:37, previous: 03B0C812D4A5FB797C2F6EBBB27C4ED7D3D028A0A30AB9A2AF6B89D87D9D85AC
publish_out
    #21529238, 08/30 13:53:42, endpoint: 188.166.149.243
    #21529237, 08/30 13:53:42, endpoint: 159.203.117.254
    #21529236, 08/30 13:53:42, endpoint: 81.169.223.39
    #21529235, 08/30 13:53:42, endpoint: 188.165.210.68
    162 more...
```

The number in front of the date is the event ordinal, i.e a global event number. The ordinal can be used to determine the event order when two or more events have the same timestamp.

## Transaction log

In the sample session below, `record_transactions` and `record_stacktraces` were both enabled in config.json

```
rai_node --events --dump --table transaction --max-time 1000 --count 5 --data_path Debug/TEST |grep --context=1 SLOW

#36729, 09/03 22:14:45.605, txid: 1536005634163, RO, begin, stacktrace id: 1892868486551410
#52271, 09/03 22:14:57.645, txid: 1536005634163, RO, commit, stacktrace id: 1892868397323569, SLOW
...
```

Some elbow grease is currently needed to get the associated stack trace:

```
rai_node --events --dump --table stacktrace --count 5 --data_path Debug/TEST |grep --context=5 1892868487363354

 0# rai::transaction::transaction(rai::mdb_env&, bool, MDB_txn*) in Debug/nano_wallet
 1# rai::vote_processor::process_loop() in Debug/nano_wallet
 2# rai::vote_processor::vote_processor(rai::node&)::$_9::operator()() const in Debug/nano_wallet
 3# std::__1::__thread_proxy<std::__1::tuple<std::__1::unique_ptr<std::__1::__thread_struct, std::__1::default_delete<std::__1::__thread_struct> >, rai::vote_processor::vote_processor(rai::node&)::$_9> >(void*, void*) in Debug/nano_wallet
```

**NOTE**: Building with RAIBLOCKS_ENABLE_STACKTRACE is required to get stacktrace functionality. Only macOS is currently supported directly. Linux/Windows may work with the appropriate linker settings but this is untested.

Transaction logging still works without this flag.

## Supported event types

* bad_block_position
* block_observer_called
* bootstrap_bulk_push_receive
* bootstrap_bulk_push_send
* bootstrap_pull_receive
* bootstrap_pull_send
* confirm_ack_in
* confirm_ack_out
* confirm_req_in
* confirm_req_out
* fork_contender
* fork_ledger
* fork_root
* gap_previous
* gap_source
* ledger_processed
* publish_in
* publish_out
* rollback_loser
* rollback_winner

## Adding events to the node

The API follows the statistics API approach: a single call parameterized by type. Since events carry data, you pick an event type and supply the arguments:

```
node.recorder.add<nano::events::block_event> (nano::events::type::confirm_ack_in, 
                                              block->hash (), sender.address ());
```

This call is inlined and the overhead is thus a cheap if-test when recording is disabled.

Adding new event types means extending the nano::events::type enum and adding a corresponding db_info entry.

For complex events, adding a new event subclass may be required in order to serialize additional data.

## Standalone usage

CLI tools and utility classes can use standalone instances of the recorder:

```
nano::events::recorder_config conf;
conf.enabled = true;

nano::events::recorder recorder (conf, data_path / "my-events.ldb");
recorder.add<nano::events::block_event>(nano::events::type::bad_block_position, 0);
```

## Future improvements

Some ideas:

Additional CLI options:
```
--display <type> flat list by date instead of grouping, etc
--find <type> - answering questions like "what are the fork roots?"
--follow <depth> If the event references other hashes, display events for them	  
--html Generate navigable html files (esp useful in combination with --follow)
--csv CSV output for import into other tools
```

Misc:
 * Record more events
 * More compact representation in the event log
 * Qt UI with navigation

