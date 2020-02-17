For GitLab, currently we can fetch project data to get:
* Build status for the last master pipeline
* Unit test coverage
* Latest deploy for specified environments

Examples in row 2 and 3:
<div><img src="https://github.com/remko79/dashing-widgets/blob/master/examples/example3.png" width="75%"></div>

## Configuration
See `ICfgGitLab` in the code.

* `config` - if omitted, the GitLab job will be disabled
  * `endpoint` - Endpoint of GitLab (or your own GitLab instance), i.e. https://gitlab.com.
  * `api` - Endpoint of the GitLab API (or your own GitLab instance), i.e. https://gitlab.com/api/v4.
  * `token` - Your personal token to use the GitLab API. Generate a token with scope 'API' in the user settings -> access tokens.
* `projects` - the projects to get data for. Each 'key' in this object will be used in the widget configuration.
* `jobSchedule` - job schedule configuration.

### Project configuration
Each project has a key which is used in widgets to reference which project data to show, see the configuration examples within this project.

Each project is configured as follows:
* `name`: Name used for display in the widgets
* `fullPath`: Full path to the project in GitLab. For example if your project exists at http://gitlab.com/remko79/test1234, the fullPath should be `remko79/test1234`.
* `environments`: An optional array of environment IDs for that project. When visiting the project environments in the webbrowser, get the ID from the url.

## Widgets
Related widgets are:
* BuildStatus
* CurrentTestCoverage
* EnvironmentStatus
