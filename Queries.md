both get all the distinct pool_hash_id of all Delegations in epoch 240
```
Delegation.epoch(240).group_by(&:pool_hash_id)
```
but `group_by` gives a hash with keys as the distinct `pool_hash` and as value an array of all the `Delegation`s that belong to that `pool_hash`.
```
Delegation.epoch(240).select('distinct(pool_hash_id)').map{|d| d.pool_hash_id}
``` 
WIht `distinct` you get all the distinct `pool_hash`es