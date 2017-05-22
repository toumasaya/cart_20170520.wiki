使用 Rails 實作簡易購物車系統

## 安裝一些有用的 Gems

```ruby
# Gemfils.rb
.
.
gem 'simple_form'
gem 'bootstrap', '~> 4.0.0.alpha6'
gem 'font-awesome-sass', '~> 4.7.0'
gem "slim-rails"

group :development, :test do
  .
  .
  gem 'pry-rails'
  gem 'faker'
  gem 'factory_girl_rails'
  gem 'timecop'
  gem 'rspec-rails'
  gem 'annotate'
end
```