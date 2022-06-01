## Welcome to Buildkite Test Collectors for Ruby v1.0.0

v1.0.0 contains some breaking changes. It also adds support for [[Logging]].

### What's New

This release has breaking changes.

* We renamed the gem to `Buildkite::TestCollector` from `RSpec::Buildkite::Analytics`.
* Added Logging support
* Added Minitest support
* Supports Rails `>= 5.2, < 8`
* Tokens will be read from `ENV["BUILDKITE_ANALYTICS_TOKEN"]` automatically. Set it [securely](https://buildkite.com/docs/pipelines/secrets) (link to Buildkite for example) on your CI environment.

### Upgrade

- Change this at your `Gemfile`

  ```ruby
  gem "buildkite-test_collector", "< 2"
  ```

- Make changes described below
- Run your tests and fix any error

#### File location changes

Change the `require ` statement of the gem:

```diff
- require "rspec/buildkite/analytics"
+ require "buildkite/test_collector"
```

#### API Changes

`RSpec::Buildkite::Analytics` replaced by `Buildkite::TestCollector`:

```ruby
Buildkite::TestCollector.configure(hook: :rspec)
```

and replace all occurrences of `RSpec::Buildkite::Analytics.annotate` with `Buildkite::TestCollector.annotate`.

#### Logging Changes

Logging has been added. By default it emits warning from `WARN` level. Rails’s default log level is `DEBUG` in all environments. To silent logs from `Buildkite::Collector`, set the log level to `ERROR`.

```ruby
Buildkite::TestCollector.logger.level = Logger::ERROR
```

#### Minitest Support

```ruby
Buildkite::TestCollector.configure(hook: :minitest)
```

