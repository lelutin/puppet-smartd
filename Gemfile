source 'https://rubygems.org'

gem 'rake'

gem 'openvox', ENV.fetch('OPENVOX_GEM_VERSION', [">= 7.0.0", "< 10"]), :require => false

group :development, :test do
  # This draws in rubocop and other useful gems for puppet tests
  if ENV['OPENVOX_GEM_VERSION'] == '~> 7.0'
    gem 'voxpupuli-test', '~> 14.0.0', require: false
  else
    gem 'voxpupuli-test', '~> 15.0.0', require: false
  end
  # Use info from metadata.json for tests
  gem 'puppet_metadata', '< 7.0', require: false
end

group :beaker do
  gem 'beaker',                   require: false
  gem 'beaker-rspec',             require: false
  gem 'pry',                      require: false
  gem 'puppet-blacksmith',        require: false
  gem 'serverspec',               require: false
end

group :docs do
  gem 'puppet-strings', '< 6.0.0'
end

# vim:ft=ruby
