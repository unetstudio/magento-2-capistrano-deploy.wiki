## How it's made?

### Create a Ruby project

```bash
bundle init
```

### Install Capistrano

First, add Capistrano gem to the Gemfile:

```ruby
group :development do
    gem "capistrano","~> 3.8"
end
```

Then, capify a project:

```bash
bundle install
bundle exec cap install
```

Finally, add Magento 2 Capistrano gem and other useful gem:

```ruby
gem 'capistrano-magento2'
gem 'capistrano-composer'
gem 'capistrano-upload-config'
gem 'capistrano-file-permissions'
```

## Customize Tasks

Create a customize task file named ```magento2.rake``` in ```lib\capistrano\tasks``` folder with simple content like that:

```ruby
namespace :magento2 do

  desc "Restart PHP FPM"
  task :restart_php_fpm do
    on roles(:all), in: :sequence, wait: 1 do
      execute :sudo, 'service php7.0-fpm restart'
    end
  end

end
```

## Add link files