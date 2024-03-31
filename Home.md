# Environments

| Environment | URL |
| ---: | :--- |
| Local development | <http://localhost:3000> |

## Webservice API

| Instance | Base URL | Remark(s) |
| ---: | :--- | :--- |
| Local | http://localhost:5000 | See [the GitHub page of Python Webservice Demo](https://github.com/cc-wong/python-webservice-demo) on how to set up and start it at your local machine. |
| Cloud (at Render) | https://python-webservice-demo.onrender.com | |

**Endpoint:** `/getSumoHonbashoSchedule`
* API documentation: <https://cc-wong.github.io/python-webservice-demo/#/GetData/get_getSumoHonbashoSchedule>

## Environment variables
| Name | Description | Possible values | Default |
| :--- | :--- | :--- | :--- |
| REACT_APP_NAME | Webapp name as shown in the page title. | |
| REACT_APP_DESCRIPTION | Description of the webapp; content of meta element with name `description`. | |
| REACT_APP_API_SOURCE | Determines the source of the API. | LOCAL, RENDER | LOCAL |
