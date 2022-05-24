## Welcome to Buildkite Collector v1.0.0

Buildkite Collector v1.0.0 contains some breaking changes. It also adds support for [[Logging]].

### What's New

* This release has breaking changes: We renamed the gem to `Buildkite::Collector`.
* Added logging support
* Added Minitest support

#### File location changes

Change `require ` statement of the gem:

```diff
- require "rspec/buildkite/analytics"
+ require "buildkite/collector"
```

#### API Changes

`RSpec::Buildkite::Analytics` replaced by `Buildkite::Collector`

#### Logging Changes

Logging has been added. By default it emits warning from `WARN` level which Rails app’s test environment will emit all logs beyond `DEBUG` level, to silent the logs from `Buildkite::Collector`, set the log level:

```ruby
Buildkite::Collector.logger.level = Logger::ERROR
```
