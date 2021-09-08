`rspec-buildkite-analytics` source data from environment variables to display rich information for your Runs, please see [ci.rb](https://github.com/buildkite/rspec-buildkite-analytics/blob/main/lib/rspec/buildkite/analytics/ci.rb) to find list of all environment variables we use. 

If RSpec runs in a container, you’ll need to expose these environment variables. For example, if you use [docker-compose-buildkite-plugin](https://github.com/buildkite-plugins/docker-compose-buildkite-plugin), [here](https://github.com/buildkite-plugins/docker-compose-buildkite-plugin#environment) is how to expose environment variables.

At minimum, `rspec-buildkite-analytics` needs `BUILDKITE_BUILD_ID` to correctly connect the Run with your Build.

