```
bundle install --path vendor/cache
```
generally fixes it as that is the more common problem. Basically, your bundler path configuration is messed up. See their [documentation](https://bundler.io/v1.11/man/bundle-config.1.html) (first paragraph) for where to find those configurations and change them manually if needed.