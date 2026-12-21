# frozen_string_literal: true

source "https://rubygems.org"

git_source(:github) { |repo_name| "https://github.com/#{repo_name}" }

# Specify your gem's dependencies in primo.gemspec
gemspec

group :debug do
  gem "json"
end

group :test do
  gem "simplecov", require: false
  gem "simplecov-lcov", require: false
end
