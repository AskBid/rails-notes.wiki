```
rails g model ActiveStake address:string amount:integer --no-assets --no-test-framework --skip-helper
rails g migration add_published_status_to_posts published_status:string --no-test-framework
```

```
{ activeStake(where: {epochNo: {_eq: 230}}) { address amount epochNo registeredWith { id } }}
```
how come I get only 2500 Stakes when doing this?