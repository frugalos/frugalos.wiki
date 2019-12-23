A `LumpId` is a 16-byte (128-bit) array that uniquely determines an object in the storage.

The layout of a LumpId is as follows (`Name:Size` means the field `Name` is `Size`-bit long):
```
| Namespace:8 | LocalNodeId:48 | Type:8 | Index:64 |
```

Note that cannyls is agnostic on this layout: this format is frugalos-specific.

## Namespace = 0: Raftlog
The following constants are listed in https://github.com/frugalos/frugalos/blob/0.11.0/frugalos_raft/src/node.rs#L12-L15.
- Type = 0: ballot
  - Index is always 0
- Type = 1: log_entry
  - Index represents a [LogIndex](https://github.com/frugalos/raftlog/blob/0.5.0/src/log/mod.rs#L279).
  - Used in [frugalos_raft::storage::log_suffix::LoadLogEntry](https://github.com/frugalos/frugalos/blob/0.11.0/frugalos_raft/src/storage/log_suffix.rs#L62-L106)
- Type = 2: log_prefix_index
  - Index is always 0
  - Used in [frugalos_raft::storage::log_prefix::load::LoadLogPrefixIndex](https://github.com/frugalos/frugalos/blob/0.11.0/frugalos_raft/src/storage/log_prefix/load.rs#L79-L123)
- Type = 3: log_prefix
  - Index is a mere `u64`, the ID of a snapshot.
  - Snapshots are serialized into byte sequences, split into `max_lump_data_size()`-byte-long chunks, and stored using consecutive `Index`es.
  - Used in [frugalos_raft::storage::log_prefix::load::LoadLogPrefixBytes](https://github.com/frugalos/frugalos/blob/0.11.0/frugalos_raft/src/storage/log_prefix/load.rs#L125-L192)
## Namespace = 1: object
In this case, Index represents an [ObjectVersion](https://github.com/frugalos/libfrugalos/blob/0.2.1/src/entity/object.rs#L13).

Type is always 0.

Refer to https://github.com/frugalos/frugalos/blob/0.11.0/frugalos_segment/src/config.rs#L31-L40 for more information.

## Namespace = 2: ??? (TODO writing)
???

## Namespace = 3: Special node for config
Refer to https://github.com/frugalos/frugalos/blob/0.11.0/frugalos_config/src/config.rs#L12.
