# Main branches
| Name | Description |
| --- | :--- |
| master | Default branch.<br>Code base of the latest production release. |
| next-version | The branch for changes for the next production release.<br>To be merged to `master` upon production release. |

# WIPs
To be merged to `next-version` once ready to be included in the next release.
| Name | Description |
| --- | :--- |
| api-separate-module | Separate the API call implementation from the `SearchScreen` component; `SearchScreen` to only include logic to display data returned. |
| api-timeout | Implement timeout mechanism for the API call so that data loading won't be stuck forever. |