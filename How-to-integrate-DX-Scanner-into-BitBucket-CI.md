The integration of DX Scanner in your BitBucket CI is so easy! You'll need just 3 things:

1) Register on [DX Scanner web](https://dxscanner.io/).

2) Add your personal access token in ENV variables. You'll find it in your DX Scanner profile after login.
```yaml
  DXSCANNER_API_TOKEN=${DXSCANNER_API_TOKEN}
```

3) Copy this code snippet in your **bitbucket-pipelines.yml**
```yaml
image: node:12
pipelines:
   default:
      - step:
          name: Dx scanner
          script:
             - npm -g install dx-scanner
             - dx-scanner run --ci
```


🎉 🎉 🎉 You can now see your results in DX Scanner Dashboard! 🎉 🎉 🎉 


🗒 If you don't want to use the dashboard, you can do just the third step and watch your result in your CI.