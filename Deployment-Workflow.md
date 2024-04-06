# Deploy to Netlify
Upon a push request to `master`, the workflow builds and deploys the latest source on `master` to Netlify.
<img width="764" alt="Workflow - Deploy to Netlify" src="https://github.com/cc-wong/react-demo/assets/52849782/b6daa8cc-f7b5-4600-b3fd-7071084f7762">

**Configuration file:** NetlifyDeploy.yaml
1. Checkout source to a temporary work folder for GitHub workflows.
2. Run all test cases.
3. Create a production build.
4. Upload the build to Netlify and deploy it to Production.
