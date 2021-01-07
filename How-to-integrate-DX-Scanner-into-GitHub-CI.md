The integration of DX Scanner in your GitHub CI is so easy! 

Given you have successfully created your team's workspace, there are only two more steps to do:

1) Next go into the repository settings and head to Secrets tab.
Here you shall add your personal access token into ENV variables. You'll find it in your DX Scanner profile after login or on your workspace management page.
```yaml
  DXSCANNER_API_TOKEN=${DXSCANNER_API_TOKEN}
```

Next add another ENV variable with your personal GitHub access token:
```yaml
  GH_TOKEN =${your GitHub access token}
```

Your Github access token should have following rights:
* repo:status Access commit status
* repo_deployment Access deployment status
* public_repo Access public repositories
* repo:invite Access repository invitations
* security_events

2) Copy this code snippet in your **.github/workflows/main.yml**
```yaml
name: DX Scanner
on: push
jobs:
  dx-scanner:
    runs-on: ubuntu-latest
    container: dxheroes/dx-scanner:latest
    steps:
      - uses: actions/checkout@v1
      - name: Runs DX Scanner on the code
        env:
          GITHUB_TOKEN: ${{ secrets.GH_TOKEN }}
          DXSCANNER_API_TOKEN: ${{ secrets.DXSCANNER_API_TOKEN }}
        run: dx-scanner run --ci
```


🎉 🎉 🎉 You can now see your results in DX Scanner Dashboard! 🎉 🎉 🎉 


🗒 If you don't want to use the dashboard, you can do just the third step and watch your result in your CI.