examples:
```ruby
resources :users
get 'login', to: 'sessions#restore'
resources :posts, only: [:show]
```

### nested
```ruby
#notice that :slug will use :slug rather than :id in the routes
resources :cafes, param: :slug do
  resources :notes, only: [:index, :new]
end
resources :notes, only: [:create]
```     
|Prefix| Verb|URI Pattern| Controller#Action|       
|-|-|-|-|
|notes|POST|/notes(.:format)|notes#create|               
|cafe_notes|GET|/cafes/:cafe_slug/notes(.:format)|notes#index|         
|new_cafe_note|GET|/cafes/:cafe_slug/notes/new(.:format)|notes#new|                
|cafes|GET|/cafes(.:format)|cafes#index|                
||POST|/cafes(.:format)|cafes#create| 
|new_cafe|GET|/cafes/new(.:format)|cafes#new|                
|edit_cafe|GET|/cafes/:slug/edit(.:format)|cafes#edit |                    
|cafe |GET|/cafes/:slug(.:format)|cafes#show|                   
||PATCH|/cafes/:slug(.:format)|cafes#update|               
||PUT|/cafes/:slug(.:format)|cafes#update|              
||DELETE|/cafes/:slug(.:format)|cafes#destroy|

***

remove unnecessary clattering routes from `rails routes`

comment out following lines:
```ruby
#config/application.rb

# require "active_storage/engine"
# require "action_mailbox/engine"
# require "action_text/engine"
```

Then, in each `environment` config file (e.g. `config/environment/development.rb`), comment out `config.active_storage.service`:
```ruby
# config.active_storage.service = :local
```