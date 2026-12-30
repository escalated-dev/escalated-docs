## 1. Add the gem

```ruby
# Gemfile (Ruby 3.2+, Rails 8.0+)
gem "escalated-locale", git: "https://github.com/escalated-dev/escalated-locale.git",
                        glob: "packages/rubygems/escalated-locale.gemspec",
                        ref: "613c3dfac6b5c9671492659397c7086d81eaeb17"
gem "escalated", git: "https://github.com/escalated-dev/escalated-rails.git", tag: "v0.7.21"
```

```bash
$ bundle install
```

## 2. Run the installer

```bash
$ rails generate escalated:install
$ rails db:migrate
```

## 3. Mount the engine

Add the engine to your `config/routes.rb`:

```ruby
Rails.application.routes.draw do
  mount Escalated::Engine, at: "/support"
end
```

## Headless mode (optional)

To run Escalated without the built-in Inertia UI:

```ruby
# config/initializers/escalated.rb
Escalated.configure do |config|
  config.ui_enabled = false
end
```

API routes, Rake tasks, ActiveSupport notifications, and the plugin runtime continue to work normally.
