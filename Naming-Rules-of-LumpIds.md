A `LumpId` is a 16-byte array.

The layout of a LumpId is as follows:
```
|-- 64-bit (8-byte) node_id --|-- 64-bit (8-byte) object_version --|
```

Note that cannyls is agnostic on this layout: this format is frugalos-specific.

Reference: https://github.com/frugalos/frugalos/blob/0.11.0/frugalos_segment/src/config.rs#L31-L40