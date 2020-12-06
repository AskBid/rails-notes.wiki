```
rails g model ActiveStake address:string amount:integer --no-assets --no-test-framework --skip-helper
rails g migration add_published_status_to_posts published_status:string --no-assets --no-test-framework --skip-helper
rails g migration ChangeColumnName
rails generate migration RemoveFieldNameFromTableName field_name:datatype
```
```ruby
class ChangeColumnName < ActiveRecord::Migration
  def change
    rename_column :table_name, :old_column, :new_column
  end
end
```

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
      

