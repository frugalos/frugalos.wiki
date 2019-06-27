In replicated and dispersed buckets, objects are stored in the following format:
```
|---- data ---|-- checksum (5 bytes) --|
```
https://github.com/frugalos/frugalos/blob/0.12.0/frugalos_segment/src/client/storage.rs#L867-L884

Here is the procedure of putting/getting objects (for more details see [here](https://github.com/frugalos/frugalos/blob/0.12.0/frugalos_segment/src/client/storage.rs))

put:
1. if the bucket is dispersed, pass data to erasurecoder
2. append checksum
3. store

get:
1. load
2. verify checksum and remove it
3. if the bucket is dispersed, gather an enough number of fragments and recover original data
