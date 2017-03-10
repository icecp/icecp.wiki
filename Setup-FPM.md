DEAP can be packaged as an RPM using the [FPM](https://github.com/jordansissel/fpm) tool. To install the tool:

```
sudo apt-get install ruby ruby-dev
sudo apt-get install rubygems
sudo gem install rubygems-update
sudo update_rubygems
sudo gem update --system
sudo gem install fpm
```

If `sudo` hangs, try `sudo -E` to use current user's proxies.