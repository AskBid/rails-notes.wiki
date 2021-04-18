### [apache-passenger](https://github.com/AskBid/unix_notes/wiki/apache-passenger)


----

you followed [this tutorial](https://www.digitalocean.com/community/tutorials/how-to-deploy-a-rails-app-with-puma-and-nginx-on-ubuntu-14-04) after just setting up an EC2 to use git and github and just pulling the repo of your backend in you home directory, with the frontend in /var/www/html.

In the above tutorial you got stuck when the service daemon used was an old manager not anymore in use (upstart). You are trying to figure out a way to do it with `systemd`. To get upstart back but remove systemd look [here](https://www.maketecheasier.com/re-enable-upstart-ubuntu/)
- [1 Setting up Puma as Systemd service in Ubuntu 18](https://medium.com/@damuz91/setting-up-puma-as-a-service-in-systemd-in-ubuntu-18-9d2c1fe774e4) 
- [2 How to start service on boot on Ubuntu 20.04](https://linuxconfig.org/how-to-start-service-on-boot-on-ubuntu-20-04)
- [4 person has problem to use puma as service](https://stackoverflow.com/questions/38302492/how-to-get-systemd-to-restart-rails-app-with-puma)

to check status of a service
```
$ systemctl status puma
```
other commands and actions used:
```
sudo vim /etc/systemd/system/puma.service
sudo systemctl daemon-reload
sudo systemctl enable puma
sudo service puma start
```

***
below is a trial with capistrano on which you gave up, it could work though if you keep in mind that where you got stuck was this problem:
https://stackoverflow.com/questions/65490209/capistrano-deploy-fails-to-find-github-repository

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