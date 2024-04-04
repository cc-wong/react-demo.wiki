# Environments

| Environment | URL | Uses API instance<br>(see [here](https://github.com/cc-wong/python-webservice-demo/wiki#environments) for instance list) |
| ---: | :--- | :--- |
| Local development | <http://localhost:3000> | Local (as configured in `.env.development`)<br>- See [the GitHub page of Python Webservice Demo](https://github.com/cc-wong/python-webservice-demo) on how to set up and start one at your local machine)<br>- You may override the setting by creating `.env.development.local` in your environment. See [Create React App's documentation on `.env` files](https://create-react-app.dev/docs/adding-custom-environment-variables/#what-other-env-files-can-be-used) for details. |
| On Netlify<br>[![Netlify Status](https://api.netlify.com/api/v1/badges/ac03d89a-f781-4392-a11d-16a3bed7440d/deploy-status)](https://app.netlify.com/sites/honbasho-schedule-lookup/deploys) | <https://honbasho-schedule-lookup.netlify.app/> | Cloud (Render)<br>- It may take a significant amount of time to retrieve and load data if the API has not been called for some time, but subsequent calls made shortly afterwards should be quick. For details please read [this](https://github.com/cc-wong/python-webservice-demo/wiki#environments). |

**API Endpoint:** `/getSumoHonbashoSchedule`
* Documentation: <https://cc-wong.github.io/python-webservice-demo/#/GetData/get_getSumoHonbashoSchedule>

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

