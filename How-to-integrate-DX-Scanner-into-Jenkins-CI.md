The integration of DX Scanner in your Jenkins CI is so easy! You'll need just 3 things:

1) Register on [DX Scanner web](https://dxscanner.io/).

2) Add your VCS personal access token and DX Scanner API token to ENV variables. You'll find it in your DX Scanner profile after login.
```yaml
  DXSCANNER_API_TOKEN=${DXSCANNER_API_TOKEN}
```
Or you can set it as Jenkins credentials.

3) Copy this code snippet in your **Jenkinsfile** or **Pipeline Script**
```groovy
pipeline {
    agent {
        docker { image 'dxheroes/dx-scanner:latest' }
    }
    stages {
        stage('DsScanner') {
            steps {
                checkout scm
                withCredentials([string(credentialsId: 'dxscanner_api_token_secret_name', variable: 'DXSCANNER_API_TOKEN'), string(credentialsId: 'git_hub_token_secret_name', variable: 'GH_TOKEN')]) {
                  sh 'dx-scanner run --ci -a $GH_TOKEN -t $DXSCANNER_API_TOKEN'
                }
            }
        }
    }
}
```


🎉 🎉 🎉 You can now see your results in DX Scanner Dashboard! 🎉 🎉 🎉 


🗒 If you don't want to use the dashboard, you can do just the third step and watch your result in your CI.