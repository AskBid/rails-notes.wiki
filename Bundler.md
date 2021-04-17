### [`mdir` problem](https://stackoverflow.com/questions/67133671/gem-install-pg-wont-bundle)
```
make: /usr/bin/mkdir: Command not found it's the reason.
```
Please write this command with sudo perm.
```
sudo ln -s $(which mkdir) /usr/bin/mkdir
```
And try again bundle.

----

You can modify your Gemfile as below:
```
gem 'mimemagic', github: 'mimemagicrb/mimemagic', ref: '01f92d86d15d85cfd0f20dabd025dcbd36a8a60f'
```
-----

```
bundle install --path vendor/cache
```
generally fixes it as that is the more common problem. Basically, your bundler path configuration is messed up. See their [documentation](https://bundler.io/v1.11/man/bundle-config.1.html) (first paragraph) for where to find those configurations and change them manually if needed.