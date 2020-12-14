The integration of DX Scanner in your GitLab CI is so easy! You'll need just 3 things:

1) Register on [DX Scanner web](https://dxscanner.io/).

2) Go to repository settings and head to Secrets tab.
Here you shall add your personal access token into ENV variables. You'll find it in your DX Scanner profile after login.
```yaml
  DXSCANNER_API_TOKEN=${DXSCANNER_API_TOKEN}
```

Also add your personal GitHub access token that you can generate at your [account settings](https://github.com/settings/tokens) as ENV variable.
```yaml
  GH_TOKEN =${your GitHub access token}
```
Your access token should have the following rights:
* repo:status Access commit status
* repo_deployment Access deployment status
* public_repo Access public repositories
* repo:invite Access repository invitations
* security_events

3) Copy this code snippet in your **.gitlab-ci.yml**
```yaml
  dx-scan:
    stage: build
    image: dxheroes/dx-scanner:latest
    script:
      - dx-scanner run --ci
```


🎉 🎉 🎉 You can now see your results in DX Scanner Dashboard! 🎉 🎉 🎉 


🗒 If you don't want to use the dashboard, you can do just the third step and watch your result in your CI.