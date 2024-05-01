# The Webapp

Folder structure as created by Create React App: <https://create-react-app.dev/docs/folder-structure>

## The React app
<img width="750" alt="React component diagram" src="https://github.com/cc-wong/react-demo/assets/52849782/0b5aad04-576a-4754-bf85-674457bf6b14">

| File/Directory | Description |
| :--- | :--- |
| src/App.js | The main React component. |
| src/App.css | CSS style sheet for `App.js`. |
| src/components/ | Location of the supporting React components.<br>The CSS style sheet of a component is to be included in the same directory as the corresponding JS file. |
| src/api/ | Location of API service module(s) and their base module, `AbstractAPIService`. |
| src/types/ | Location of type definitions (data types, exceptions, etc.). |
| src/utils/ | Location of utility modules. |
| i18n.js | The internationalization configuration module.<br>Also includes function definitions used in translation configurations. |

### Test cases
| File/Directory | Description |
| :--- | :--- |
| src/App.test.js | Integration tests of `App.js`, ie. the whole app.<br>`App.test.json` at the same directory contains test data for its test cases. |
| \_\_tests\_\_/\*.test.js | Unit test suite of the component with the same name.<br>The `__tests__` folder is at the same directory as the corresponding component. |
| testUtis.js | Utility functions for test cases. |
| testData-expecteds.json | Expected text values, etc. that are likely shared among test cases across different suites. |
| src/setupTests.js | Included upon project creation and meant for including library imports, etc. common for all test suites.<br>See [here](https://create-react-app.dev/docs/running-tests/#srcsetuptestsjs) for details. |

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