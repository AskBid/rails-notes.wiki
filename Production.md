following this [instruction](https://medium.com/@KerrySheldon/ec2-exercise-1-6-deploy-a-rails-app-to-an-ec2-instance-using-capistrano-3485238e4a4a) [video version](https://www.youtube.com/watch?v=xpYpaRUFzTI) on how to deploy on AWS, you had problems connecting to RDS database on AWS from you local machine to create a production database.
You solved by running first:
```
rails db:prepare
```

not sure if relevant, but you also modified the instance on AWS RDS console at this voice:
```
Additional configuration
Public access

Publicly accessible
EC2 instances and devices outside the VPC can connect to the instance. You define the security groups for supported devices and instances.

Not publicly accessible
No IP address is assigned to the DB instance. EC2 instances and devices outside the VPC can't connect.
```
to be `Publicly accessible`

### Username

this is another thing that got you stuck, the username suggested in teh description wasn't working, this is probably because you haven't set the right Master Username value during creation.
Anyway to avoid confusions, the `username:`value:
```
production:
  <<: *default
  database: delegation_explorer-production
  username: postgres
  password: <%= ENV['HELLO_WORLD_DATABASE_PASSWORD'] %>
  host: <%= ENV['HELLO_WORLD_DATABASE_HOST'] %>
  port: <%= ENV['HELLO_WORLD_DATABASE_PORT'] %>
```
should be the same as the *Master Username* that you can find by going *RDS dashboard > select instance > enter the instance > Configuration tab > under Availability there should be the* **Master username**

### Naming

be careful in `deploy.rb` that the value of `set :application, ...` should match the directory that you create in `/var/www` with deploy_user

### AWS commands
```
sudo -u deploy_user -H bash -l
```