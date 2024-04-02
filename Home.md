# Environments

| Environment | URL | Remark(s) |
| ---: | :--- | :--- |
| Local development | <http://localhost:3000> | |
| On Netlify | <https://honbasho-schedule-lookup.netlify.app/> | Latest production deployment:<br>[![Netlify Status](https://api.netlify.com/api/v1/badges/ac03d89a-f781-4392-a11d-16a3bed7440d/deploy-status)](https://app.netlify.com/sites/honbasho-schedule-lookup/deploys) |

## Webservice API

| Instance | Base URL | Remark(s) |
| ---: | :--- | :--- |
| Local | http://localhost:5000 | See [the GitHub page of Python Webservice Demo](https://github.com/cc-wong/python-webservice-demo) on how to set up and start it at your local machine. |
| At Render (cloud) | https://python-webservice-demo.onrender.com | Spins down after some time of inactivity.<br>If an API call is made when it has spun down, it will take 30-50 seconds to start up again, and the app will therefore take a significant amount of time to load data. |
| At Azure (cloud) | https://python-ws-demo.azurewebsites.net | Using free tier. |

**Endpoint:** `/getSumoHonbashoSchedule`
* API documentation: <https://cc-wong.github.io/python-webservice-demo/#/GetData/get_getSumoHonbashoSchedule>

## Environment variables
| Name | Description |
| :--- | :--- |
| REACT_APP_NAME | Webapp name as shown in the page title. |
| REACT_APP_VERSION | Webapp version number as configured in `package.json`. |
| REACT_APP_DESCRIPTION | Description of the webapp; content of meta element with name `description`. |
| REACT_APP_API_BASE_URL | Base URL of the API service.<br>See [the "Webservice API" section](#webservice-api). |
| REACT_APP_REMOTE_API | Boolean flag which denotes whether the URL configured at `REACT_APP_API_BASE_URL` corresponds to a remote API. |

See:
* [[Application configurations in this project's structure|Project-Structure#application-configurations]]
* [Create React App's documentation on .env files](https://create-react-app.dev/docs/adding-custom-environment-variables/#what-other-env-files-can-be-used)

