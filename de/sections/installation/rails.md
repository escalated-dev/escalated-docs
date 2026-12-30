## 1. Gem hinzufügen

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

## 2. Installer ausführen

```bash
$ rails generate escalated:install
$ rails db:migrate
```

## 3. Engine einbinden

Fügen Sie die Engine zu Ihrer `config/routes.rb` hinzu:

```ruby
Rails.application.routes.draw do
  mount Escalated::Engine, at: "/support"
end
```
