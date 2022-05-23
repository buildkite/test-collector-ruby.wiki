## Upgrading to v1.0.0

We renamed the gem to `Buildkite::Collector`, there are few changes to make to upgrade to `v1.0.0`.

#### File location changes

Change `require ` statement of the gem:

```diff
- require "rspec/buildkite/analytics"
+ require "buildkite/collector"
```

#### API Changes

`RSpec::Buildkite::Analytics` replaced by `Buildkite::Collector`

