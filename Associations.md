```ruby
# Delete a `many_to_many` association

@user.stakes.delete(Stake.find(369361))
```
the above will delete the `UserStake` with `{user_id: @user.id, stake_id: 369361}`.
But it will not delete the `Stake` with `id: 369361`.