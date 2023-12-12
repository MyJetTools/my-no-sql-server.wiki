## Table = Mode.

This macros gives us ability to create Table Entity blueprint which is going to be used for the whole tabe:


```rust
#[my_no_sql_entity("bidask-snapshots")]
#[derive(Serialize, Deserialize, Debug, Clone)]
#[serde(rename_all = "PascalCase")]
pub struct BidAskSnapshotNoSqlEntity {
    pub unix_timestamp_with_milis: u64,
    pub bid: f64,
    pub ask: f64,
    pub base: String,
    pub quote: String,
}
```
