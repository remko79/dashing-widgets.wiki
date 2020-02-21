For OpsGenie, we fetch data to get:
* Number of open alerts based on priorities and teams
* Who is on call based on a work schedule

Example:
<div><img src="https://github.com/remko79/dashing-widgets/blob/master/examples/example2.png" width="75%"></div>

## Configuration
See `ICfgOpsGenie` in the code.

* `config` - if omitted, the OpsGenie job will be disabled
  * `endpoint` - Endpoint of OpsGenie API, i.e. https://api.eu.opsgenie.com/v2 (or https://api.opsgenie.com/v2 for non EU).
  * `token` - Your token to use the API. Generate a token with 'read' and 'configuration access' in the admin interface below 'APp settings' -> 'API key management'.
* `alerts` - configuration for fetching alerts from the API
  * `queries` - query params for the API per alert. Each 'key' in this object will be used in the widget configuration.
  * `jobSchedule` - job schedule configuration.
* `onCalls` - configuration for fetching 'on call' from the API
  * `queries` - query params for the API per 'on call'. Each 'key' in this object will be used in the widget configuration.
  * `jobSchedule` - job schedule configuration.

### Alerts configuration
Each query object has a key which is used in widgets to reference which data to show, see the configuration examples within this project.

Each query object is configured as follows:
* `priorities`: A list of priorities to search for, for example `['P1', 'P2']`.
* `teams`: An optional list of TEAM names to search for.
* `notTeams`: An optional list of TEAM names to exclude in the results.
* `acked`: Optional boolean to search for the acknowledged flag within OpsGenie.

### On calls configuration
Each query object has a key which is used in widgets to reference which data to show, see the configuration examples within this project.

Each query object is configured as follows:
* `scheduleId`: UUID of the schedule. When visiting the schedule details using a webbrowser, you can get the UUID from the url.

## Widgets
Related widgets are:
* OnCall
* OpenAlerts
