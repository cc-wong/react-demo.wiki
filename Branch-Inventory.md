# Main branches
| Name | Description |
| --- | :--- |
| master | Default branch.<br>Code base of the latest production release. |
| next-version | The branch for changes for the next production release.<br>To be merged to `master` upon production release. |

## Enhancements in `next-version`
1. Timeout mechanism for API calls.
2. Non-feature changes:
   - Separate API call logic from presentation-layer component.
   - New GitHub workflow configuration to run tests on push to non-`master` branch(es).
   - New commands related to testing.
   - Various code refactoring and issue fixes.

# WIPs
To be merged to `next-version` once ready to be included in the next release.
| Name | Description |
| --- | :--- |
| (nil) | (nil) |