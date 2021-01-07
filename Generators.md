```
rails new bech32 --api --database=postgresql --no-assets --no-test-framework --skip-helper
rails g model ActiveStake address:string amount:integer --no-assets --no-test-framework --skip-helper
rails g migration add_published_status_to_posts published_status:string --no-assets --no-test-framework --skip-helper
rails generate migration RemoveFieldNameFromTableName field_name:datatype
```
***
```
rails generate migration DropProductsTable
```
```
class DropProductsTable < ActiveRecord::Migration
  def up
    drop_table :products
  end

  def down
    raise ActiveRecord::IrreversibleMigration
  end
end
```

***
```
rails g migration ChangeColumnName
```
```ruby
class ChangeColumnName < ActiveRecord::Migration
  def change
    rename_column :table_name, :old_column, :new_column
  end
end
```
***
```
rails g migration change_phone_to_be_string_in_customers
```
```ruby
  class ChangePhoneToBeStringInCustomers < ActiveRecord::Migration[5.0]
    def change
      change_column :table_name, :column_name, :new_type
      #change_column :customers, :phone, :string
    end
  end
```
***    
```
$ rails g migration change_[old_table_name]_to_[new_table_name]
```
```ruby
def change
  rename_table :[old_table_name], :[new_table_name]
end
```