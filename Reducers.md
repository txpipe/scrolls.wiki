## PointByTx (point_by_tx.rs)
This reducer captures block's slot and block's hash by transaction hash.

#### Configuration:
```
[[reducers]]
type = "PointByTx"
key_prefix = "c4"
```

#### Example:
```
127.0.0.1:6379> SMEMBERS c4.4bfe0ed43054abf3292289c679d3b1e0ea5e262daf0d9e29e6e01f633de8e8fb
1) "64408379,c06323594845ec819287745411c17e8284a4c09b8a244bd802d8fca89fe1e9a1"
```

```
transaction_id: 4bfe0ed43054abf3292289c679d3b1e0ea5e262daf0d9e29e6e01f633de8e8fb
block_slot: 64408379
block_hash: c06323594845ec819287745411c17e8284a4c09b8a244bd802d8fca89fe1e9a1
```

[https://cardanoscan.io/transaction/4bfe0ed43054abf3292289c679d3b1e0ea5e262daf0d9e29e6e01f633de8e8fb](https://cardanoscan.io/transaction/4bfe0ed43054abf3292289c679d3b1e0ea5e262daf0d9e29e6e01f633de8e8fb)
[https://adapools.org/blocks/c06323594845ec819287745411c17e8284a4c09b8a244bd802d8fca89fe1e9a1](https://adapools.org/blocks/c06323594845ec819287745411c17e8284a4c09b8a244bd802d8fca89fe1e9a1)
