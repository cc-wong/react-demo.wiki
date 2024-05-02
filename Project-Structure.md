Folder structure as created by Create React App: <https://create-react-app.dev/docs/folder-structure>

# The Webapp
## The React app
<img width="590" alt="Component Diagram - Main" src="https://github.com/cc-wong/react-demo/assets/52849782/193d3263-ba4a-4080-8d20-e5282688edd9">

Base path: `src/`
| File/Directory | Description |
| :--- | :--- |
| App.js | The main React component. |
| App.css | CSS style sheet for `App.js`. |
| i18n.js | The internationalization configuration module.<br>Also includes function definitions used in translation configurations. |
| components/ | Location of the supporting React components.<br>The CSS style sheet of a component is to be included in the same directory as the corresponding JS file. |
| api/ | Location of API service module(s) and their base module, `AbstractAPIService`. |
| types/ | Location of type definitions (data types, exceptions, etc.). |
| utils/ | Location of utility modules. |

### Components
#### Common
Base path: `src/components/common/`
| File/Directory | Description |
| :--- | :--- |
| ErrorMessageBox.js | The error message box. |
| ErrorMessageBox.css | CSS stylesheet for the error message box. |
| LoadingText.js | The text displayed when pending data load, eg. from API calls. |
| LoadingText.css | CSS stylesheet for the loading text. |

#### Navigation bar
<img width="286" alt="Component Diagram - Navigation bar" src="https://github.com/cc-wong/react-demo/assets/52849782/edc821c1-411d-4e37-a3e4-d4d983724d70">

Base path: `src/components/nav/`
| File/Directory | Description |
| :--- | :--- |
| NavBar.js | Main component for the top navigation bar. |
| NavBar.css | CSS stylesheet for the navigation bar. |
| LanguageSelector.js | The language selector at the navigation bar. |
| LanguageSelector.css | CSS stylesheet for the language selector. |

#### Sumo Tournament Schedule Lookup
<img width="873" alt="Component Diagram - Sumo Tournament Schedule Lookup" src="https://github.com/cc-wong/react-demo/assets/52849782/d79a9f8e-f99d-4a86-a167-8a6bbc928301">

Base path: `src/components/`
| File/Directory | Description |
| :--- | :--- |
| SumoScheduleLookup.js | The main component. |
| SumoScheduleLookup.css | CSS stylesheet for the main component. |
| sumo/ | Contains the sub-components of this module. |

#### About page
Base path: `src/components/`
| File/Directory | Description |
| :--- | :--- |
| About.js | The main component. |
| About.css | CSS stylesheet for the main component. |

### API service(s)
Base path: `src/api/`
| File/Directory | Description |
| :--- | :--- |
| AbstractAPIService.js | Base module for API webservice modules. |
| SumoScheduleService.js | Service module for the Sumo Tournament Schedule API. |

### Data types
<img width="689" alt="Component Diagram - Data types" src="https://github.com/cc-wong/react-demo/assets/52849782/17602e54-79a2-4c05-b308-3650eddab794">

Base path: `src/types/`
| File/Directory | Description |
| :--- | :--- |
| APICallResult.js | Wrapper for the data on the result of an API call. |
| Tournament.js | Represents the details of a sumo tournament.<br>`APICallResult.responseData` is an array of this data type for the Sumo Tournament Schedule API. |

### Utility modules
Base path: `src/utils/`
| File/Directory | Description |
| :--- | :--- |
| EnvironmentUtils.js | Utility functions for the usage of environment variables. |
| DateUtils.js | Utility functions for date/time manipulation. |

## Test cases
Base path: `src/`
| File/Directory | Description |
| :--- | :--- |
| App.test.js | Integration tests of `App.js`, ie. the whole app.<br>`App.test.json` at the same directory contains test data for its test cases. |
| **/\_\_tests\_\_/\*.test.js | Unit test suite of the component with the same name.<br>The `__tests__` folder is at the same directory as the corresponding component. |
| testUtis.js | Utility functions for test cases. |
| testData-expecteds.json | Expected text values, etc. that are likely shared among test cases across different suites. |
| setupTests.js | Included upon project creation and meant for including library imports, etc. common for all test suites.<br>See [here](https://create-react-app.dev/docs/running-tests/#srcsetuptestsjs) for details. |

## Webapp entry point and template
| File/Directory | Description |
| :--- | :--- |
| public/index.html<br>src/index.js<br>src/index.css | Page template and Javascript entry point. |
| public/ | Includes the aforementioned `public.html` and images, etc. to be included in it. |

## Application configurations
| File/Directory | Description |
| :--- | :--- |
| src/conf/ | Static application configurations that are the same in all environments. |
| src/locales/{lang-code}/translation.json | Translation configurations for each supported language. |
| .env<br>.env.development<br>.env.production<br>(etc...) | Environment variable configurations.<br>Includes configurations that differ across environments. |

## Miscellaneous files for the webapp
| File/Directory | Description |
| :--- | :--- |
| package.json<br>package-lock.json | Dependency library configurations. |

# Others
| File/Directory | Description |
| :--- | :--- |
| README.md | The contents of this repository's README section. |
| .github/workflows/ | The path for workflow configuration files. |
| assets/ | Miscellaneous files and documents. |