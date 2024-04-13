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

# Environment variables
| Name | Description |
| :--- | :--- |
| REACT_APP_NAME | Webapp name as shown in the page title. |
| REACT_APP_VERSION | Webapp version number as configured in `package.json`. |
| REACT_APP_DESCRIPTION | Description of the webapp; content of meta element with name `description`. |
| REACT_APP_API_BASE_URL | Base URL of the API service.<br>See [the "Webservice API" section](#webservice-api). |

See:
* [[Application configurations in this project's structure|Project-Structure#application-configurations]]

# GitHub workflows
| Name | Description |
| --- | :--- |
| Deploy to Netlify<br>[![Deploy to Netlify](https://github.com/cc-wong/react-demo/actions/workflows/NetlifyDeploy.yaml/badge.svg)](https://github.com/cc-wong/react-demo/actions/workflows/NetlifyDeploy.yaml) | Runs test cases on and deploys updates on `master` to the Netlify instance.<br>See [here](./Deployment-Workflow) for details. |
| Run Test Cases<br>[![Run Test Cases](https://github.com/cc-wong/react-demo/actions/workflows/RunTests.yaml/badge.svg)](https://github.com/cc-wong/react-demo/actions/workflows/RunTests.yaml) | Runs test cases on updates to branches for upcoming version(s).<br>Currently triggered for the `next-version` branch. |