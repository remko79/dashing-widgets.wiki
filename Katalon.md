For Katalon, we fetch data from projects to get:
* Number of tests succeeded and failed last test runs and how much time it took to execute the tests.
* Number of tests running currently
* Information about the (oldest) currently running test

Example:
<div><img src="https://github.com/remko79/dashing-widgets/blob/master/examples/example1.png" width="75%"></div>

## Configuration
See `ICfgKatalon` in the code.

* `config` - if omitted, the Katalon job will be disabled
  * `auth` - authentication configuration
    * `endpoint` - Endpoint to fetch oauth2 token, i.e. https://analytics.katalon.com
    * `username` - Username to login into Katalon analytics
    * `password` - Password for the user
    * `httpAuth` - http authentication header added to the API requests
      * `id` - the basic http auth ID, see below
      * `secret` - the basic http auth secret, see below
  * `apiEndpoint` - Endpoint of the API, i.e. https://analytics.katalon.com/api/v1
* `jobSchedule` - job schedule configuration.
* `projects` - the projects to get data for. Each 'key' in this object will be used in the widget configuration.

### Basic authentication
The analytics website of Katalon uses a HTTP basic authentication header. We need that information to authenticate. You can check the header in the network tools of your browser after logging in on the request to `https://analytics.katalon.com/oauth/token`. If you put that to a base64 decoder, you'll find the ID and secret. Since it's publicly available, I've put this in the test.ts configuration file.

### Project configuration
Each project has a key which is used in widgets to reference which project data to show, see the configuration examples within this project.

Each project is configured as follows:
* `id`: Project ID within Katalon
* `testSuite`: Optional name of the test suite to get the data for.
* `status`: Optional status to fetch data for, for example 'RUNNING' or 'COMPLETED'.

Note: to fetch data for running tests, you can't use the 'testSuite' since the name for which the test is running is uploaded only on completion of the test run.

## Widgets
Related widgets are:
* AutomatedTestsGraph
* AutomatedTestsNrRunning
* AutomatedTestsRunning
