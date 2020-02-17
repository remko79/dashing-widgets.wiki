We're using [node-config](https://github.com/lorenwest/node-config) for the configuration of the backend, dashboards and widgets.

# Backends
First of all, you need to configure the backends for OpsGenie, Katalon and GitLab, see the example in config/test.ts.

If you omit the "config" part, the job for that backend will not be queued, so for example if you don't want to fetch data from GitLab, just omit the `backend.gitlab.config` configuration.

# Dashboards and widgets
Configure the dashboards as the examples in config/dashboards.
