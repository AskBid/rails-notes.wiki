```
Delegation.epoch(240).group_by(&:pool_hash_id)
Delegation.epoch(240).select('distinct(pool_hash_id)').map{|d| d.pool_hash_id}
```
both get all the distinct pool_hash_id of all Delegations in epoch 240