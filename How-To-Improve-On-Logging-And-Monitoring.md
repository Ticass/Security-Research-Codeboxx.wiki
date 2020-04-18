# How To Improve Logging And Monitoring On Your Web Application
**N**ow that you have read my document on what exactly logging and monitoring your app means, you are probably in a state of oblivion, wondering < How could I monitor my app and my hardware ? > and this is exactly why you are reading that page right now, to know more about this matter. Without further redo, let's jump into these simple tips and tricks.

## Use Plugins and Apps To Monitor Your application

here's an popular application to monitor your server requests and load, on ruby on rails, [Link](https://server-monitor.pingdom.com/plugin_urls/181-ruby-on-rails-monitoring)

Error Screens are also very important, and can sometimes be very unclear, honorable mentions goes to [Ruby On Rails](https://rubyonrails.org/) for having one of the wrost error screens of all time, the default one is very unclear and vague, that's why I used a simple gem called "Better errors" Better errors completely changes your error screen to a much cleaner.

### Gem Installation
to install that gem, all I needed to do was add 

```ruby
gem "better-errors"
```

to my gemfile