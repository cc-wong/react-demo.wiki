See [[the Application configurations in this project's structure|Project-Structure#application-configurations]].

# Environment-independent configurations
File: `src/conf/config.json`
## General
| Name | Description |
| :--- | :--- |
| api.urlFormat.{key} | URL format of API(s). `{key}` identifies which API the URL is for.<br>Argument replacement may or may not be required before making the API call depending on the implementation of the corresponding API service. |
| api.timeout | API timeout in seconds. To be a single setting shared among all APIs. |
| routes | The items for the navigation menu.<br>Each entry is identified by `code`.<br>The relative path is configured by `path` and `navLinkName` is the translation key for the menu item's display text. |

## Sumo Tournament Schedule Lookup
| Name | Description |
| :--- | :--- |
| yearDropdown.maxYearsFromCurrent | Maximum number of years from the current year to be available for selection in the Year dropdown box. |

## About page
| Name | Description |
| :--- | :--- |
| about | Fields to display in the page.<br>`label` is the translation key suffix for the field label, and `text` is the (format of the) field value. |

# Environment variables
These may be set differently for development, testing and production environments.\
Reference: <https://create-react-app.dev/docs/adding-custom-environment-variables/>
| Name | Description |
| :--- | :--- |
| REACT_APP_NAME | Webapp name as shown in the page title. |
| REACT_APP_VERSION | Webapp version number as configured in `package.json`. |
| REACT_APP_DESCRIPTION | Description of the webapp; content of meta element with name `description`. |
| REACT_APP_API_BASE_URL_SUMOSCHEDULE | Base URL of the Sumo Schedule API service.<br>See [the "Webservice API" section](#webservice-api). |

# Text translations
File: `src/locales/{lang-code}/translation.json`
## General
| Name | Description |
| :--- | :--- |
| navBar.navLink.{key} | Display text of the navigation menu items.<br>The corresponding module is identified by `{key}`. |
| loading | The text displayed when the API call is pending response. |
| error.heading | _(Obsolete; to be removed in the next version.)_<br>(Previously) The title in the error message box. |
| error.message.{key} | Error messages for each code in `APICallResult.FailType`, which is identified by `{key}`.<br>`header` is the error box header text, and `body` is the error message body format. |
| error.reload | Text for the RELOAD button in the error message box for error types that allow the user to reload the page. |

## Sumo Tournament Schedule Lookup
**Key prefix:** sumoSchedLookup
| Name | Description |
| :--- | :--- |
| title | The title displayed on the page. |
| year | The label text for the Year dropdown box. |
| column | The text for the schedule table column headers. |
| tournament | The text for the values of the Tournament column.<br>Maps against codes defined by `Tournament.Code`. |
| scheduleFormat | The display format of the Schedule column.<br>The display format of the dates of Day 1 and Day 15 are defined by `day1` and `day15` respectively. See `i18n.js` for the definition of the format function `formatDateTime()`. |

## About page
**Key prefix:** about
| Name | Description |
| :--- | :--- |
| title | The title displayed on the page. |
| label | The label text of the fields. |