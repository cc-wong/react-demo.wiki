See [[the Application configurations in this project's structure|Project-Structure#application-configurations]].

# Environment-independent configurations
File: `src/conf/config.json`
| Name | Description |
| :--- | :--- |
| api.urlFormat.{key} | Format os.<br>`%API_BASE_URL%` and `%YEAR%` are replaced with the base URL configured in the environment variables and the year selected in the dropdown box before making an API call. |
| api.timeout | API timeout in seconds. |
| yearDropdown.maxYearsFromCurrent | Maximum number of years from the current year to be available for selection in the Year dropdown box. |

# Environment variables
These may be set differently for development, testing and production environments.\
Reference: <https://create-react-app.dev/docs/adding-custom-environment-variables/>
| Name | Description |
| :--- | :--- |
| REACT_APP_NAME | Webapp name as shown in the page title. |
| REACT_APP_VERSION | Webapp version number as configured in `package.json`. |
| REACT_APP_DESCRIPTION | Description of the webapp; content of meta element with name `description`. |
| REACT_APP_API_BASE_URL_SUMOSCHEDULE | Base URL of the Sumo Schedule API service.<br>See [the "Webservice API" section](#webservice-api). |

# Text configuration
File: `src/conf/text-config.json`
| Name | Description |
| :--- | :--- |
| title | The title on top of the page. |
| tournamentNameMap | The map of tournament names against the corresponding code defined by `Tournament.Code`. |
| error.title | The title in the error message box. |
| error.messages | The map of error messages against code defined by `APICallResult.FailType`.<br>For the message for unsuccessful responses, the token `%STATUS_CODE%` is replaced with the response status code. |
| loading | The text displayed when the API call is pending response. |
| scheduleTable.columnNames | The column name text for the schedule table. |
| scheduleTable.scheduleFormat | The display format of the Schedule column.<br>`%DAY1%` and `%DAY15%` are replaced by the dates of Day 1 and Day 15 of the tournament respectively. |
| scheduleTable.dateDisplayFormat | The display format of a date in the text defined by the aforementioned `scheduleFormat`. |
| yearDropdown.label | The label text for the Year dropdown box. |