## Welcome to Buildkite Collector v1.0.0

Buildkite Collector v1.0.0 contains some breaking changes. It also adds support for [[Logging]].

### What's New

This release has breaking changes.

* We renamed the gem to `Buildkite::Collector` from `RSpec::Buildkite::Analytics`.
* Added logging support
* Added Minitest support
* Supports Rails >= 5.2

### Upgrade

- Change this at your `Gemfile`

  ```ruby
  gem "buildkite-collector", "< 2"
  ```

- Make changes described below
- Run your tests and fix any error

#### File location changes

Change the `require ` statement of the gem:

```diff
- require "rspec/buildkite/analytics"
+ require "buildkite/collector"
```

#### API Changes

`RSpec::Buildkite::Analytics` replaced by `Buildkite::Collector`:


```diff
- RSpec::Buildkite::Analytics.configure(
+ Buildkite::Collector.configure(
  token: ENV["BUILDKITE_ANALYTICS_TOKEN"],
)

```

#### Logging Changes

Logging has been added. By default it emits warning from `WARN` level and by default a Rails app’s test environment will emit all logs beyond `DEBUG` level. To silent the logs from `Buildkite::Collector`, set the log level to `ERROR`.

```ruby
Buildkite::Collector.logger.level = Logger::ERROR
```
