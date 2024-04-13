# Environments

| Environment | URL | Uses API instance<br>(see [here](https://github.com/cc-wong/python-webservice-demo/wiki#environments) for instance list) |
| ---: | :--- | :--- |
| Local development | <http://localhost:3000> | Local (as configured in `.env.development`)<br>- See [the GitHub page of Python Webservice Demo](https://github.com/cc-wong/python-webservice-demo) on how to set up and start one at your local machine)<br>- You may override the setting by creating `.env.development.local` in your environment. See [Create React App's documentation on `.env` files](https://create-react-app.dev/docs/adding-custom-environment-variables/#what-other-env-files-can-be-used) for details. |
| On Netlify<br>[![Netlify Status](https://api.netlify.com/api/v1/badges/ac03d89a-f781-4392-a11d-16a3bed7440d/deploy-status)](https://app.netlify.com/sites/honbasho-schedule-lookup/deploys) | <https://honbasho-schedule-lookup.netlify.app/><br><img width="150" alt="QR code of Netlify instance URL" src="https://github.com/cc-wong/react-demo/assets/52849782/6858f88c-312a-469c-8e54-bf79412fb60e"> | Cloud (Render)<br>- If it takes more than 10 second to load data, it may be because the webservice has gone to sleep due to being idle for some time. However, subsequent calls made shortly afterwards should be quick. Please refer to [this section at Python Webservice Demo's Wiki](https://github.com/cc-wong/python-webservice-demo/wiki#environments) for details. |

# The API
* **HP:** [Python Webservice Demo](https://github.com/cc-wong/python-webservice-demo)
* **Endpoint:** `/getSumoHonbashoSchedule`
  - Documentation: <https://cc-wong.github.io/python-webservice-demo/#/GetData/get_getSumoHonbashoSchedule>
* _A timeout occurs if the API call does not get a response in **60 (sixty) seconds**._

# Configurations
See: [[Application configurations in this project's structure|Project-Structure#application-configurations]]

## Environment-independent configurations
File: `src/conf/config.json`
| Name | Description |
| :--- | :--- |
| api.urlFormat | Format of the API URL.<br>`%API_BASE_URL%` and `%YEAR%` are replaced with the base URL configured in the environment variables and the year selected in the dropdown box before making an API call. |
| api.timeout | API timeout in seconds. |
| yearDropdown.maxYearsFromCurrent | Maximum number of years from the current year to be available for selection in the Year dropdown box. |

## Environment variables
These may be set differently for development, testing and production environments.\
Reference: <https://create-react-app.dev/docs/adding-custom-environment-variables/>
| Name | Description |
| :--- | :--- |
| REACT_APP_NAME | Webapp name as shown in the page title. |
| REACT_APP_VERSION | Webapp version number as configured in `package.json`. |
| REACT_APP_DESCRIPTION | Description of the webapp; content of meta element with name `description`. |
| REACT_APP_API_BASE_URL | Base URL of the API service.<br>See [the "Webservice API" section](#webservice-api). |

## Text configuration
File: `src/conf/text-config.json`
| Name | Description |
| :--- | :--- |
| title | The title on top of the page. |
| tournamentNameMap | The map of tournament names against the corresponding code defined by `Tournament.Code`. |
| error.title | The title in the error message box. |
| error.messages | The map of error messages against code defined by `APICallResult.FailType`. |
| loading | The text displayed when the API call is pending response. |
| scheduleTable.columnNames | The column name text for the schedule table. |
| scheduleTable.scheduleFormat | The display format of the Schedule column.<br>`%DAY1%` and `%DAY15%` are replaced by the dates of Day 1 and Day 15 of the tournament respectively. |
| scheduleTable.dateDisplayFormat | The display format of a date in the text defined by the aforementioned `scheduleFormat`. |
| yearDropdown.label | The label text for the Year dropdown box. |

# GitHub workflows
| Name | Description |
| --- | :--- |
| Deploy to Netlify<br>[![Deploy to Netlify](https://github.com/cc-wong/react-demo/actions/workflows/NetlifyDeploy.yaml/badge.svg)](https://github.com/cc-wong/react-demo/actions/workflows/NetlifyDeploy.yaml) | Runs test cases on and deploys updates on `master` to the Netlify instance.<br>See [here](./Deployment-Workflow) for details. |
| Run Test Cases<br>[![Run Test Cases](https://github.com/cc-wong/react-demo/actions/workflows/RunTests.yaml/badge.svg)](https://github.com/cc-wong/react-demo/actions/workflows/RunTests.yaml) | Runs test cases on updates to branches for upcoming version(s).<br>Currently triggered for the `next-version` branch. |