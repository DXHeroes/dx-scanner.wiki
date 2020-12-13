The integration of DX Scanner in your GitHub CI is so easy! You'll need just 3 things:

1) Register on [DX Scanner web](https://dxscanner.io/).

2) Add your personal access token in ENV variables. You'll find it in your DX Scanner profile after login.
```yaml
  DXSCANNER_API_TOKEN=${DXSCANNER_API_TOKEN}
```

3) Copy this code snippet in your **.github/workflows/main.yml**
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