```
rails g model ActiveStake address:string amount:integer --no-assets --no-test-framework --skip-helper
rails g migration add_published_status_to_posts published_status:string --no-assets --no-test-framework --skip-helper
rails g migration ChangeColumnName
```
```ruby
class ChangeColumnName < ActiveRecord::Migration
  def change
    rename_column :table_name, :old_column, :new_column
  end
end
```