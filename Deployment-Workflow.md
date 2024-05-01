# GitHub workflow
**Workflow name:** Run Tests and Deploy [![Run Tests and Deploy](https://github.com/cc-wong/react-demo/actions/workflows/test-and-deploy.yaml/badge.svg)](https://github.com/cc-wong/react-demo/actions/workflows/test-and-deploy.yaml)\
**Configuration file:** test-and-deploy.yaml\
**Triggered by:** Push requests to `master`, `next-version` branch or version-related tags (starting with `version-` or in `v[num].[num].[num]` format)

<img width="768" alt="Workflow: Run Tests and Deploy" src="https://github.com/cc-wong/react-demo/assets/52849782/64e2776c-a3d3-4dfe-86a7-6f172b68e410">

For `master`:
1. Run all test cases.
2. Create a production build.
3. Upload the build to Netlify and deploy it to Production.

For others:
1. Run all test cases.