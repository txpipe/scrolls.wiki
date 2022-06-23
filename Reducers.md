## PointByTx (point_by_tx.rs)
This reducer captures block's slot and block's hash by tx_hash.
e.g. 

#### Configuration:
```
[[reducers]]
type = "PointByTx"
key_prefix = "c4"
```