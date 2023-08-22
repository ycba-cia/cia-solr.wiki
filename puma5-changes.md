**Gemfile**  
ruby '2.7.7'    
gem 'puma-daemon', require: false     
gem 'mini_racer', platforms: :ruby

**config/puma.rb**  
require 'puma/daemon'   

https://stackoverflow.com/questions/67735620/puma-undefined-local-variable-or-method-daemonize-error   

**8/22/23** 
no need for mini_racer on mac or 10.5.34.110, updated github excluding this


