Sometimes it's useful to be able to run PopIt without an internet connection. For instance if you're developing on a train etc. These notes show you how.

## Disable loading external files

Set the `offline` flag in your settings file. So for example in `config/development.js` you might add the following:

    module.exports = {
      // ...other config here

      offline: false
    };

## Local DNS resolver

When you have no internet connection the xip.io DNS resolver won't work. This means that you'll need to run a resolver locally.

There are good instructions on doing this with dnsmasq [here](http://fourword.fourkitchens.com/article/local-development-apache-vhosts-and-dnsmasq) and [here](http://passingcuriosity.com/2013/dnsmasq-dev-osx/). On linux the instructions will be slightly different but Google should be able to help.
