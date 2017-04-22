## Get the latest release download url from github

Using `jq` to parse the output from the `github` rest api.

```shell
curl https://api.github.com/repos/reaandrew/fake-winter-fuel-benefit-service/releases/latest | jq '. | .assets[] | select(.name | contains("linux_amd64")) | .browser_download_url'
```

**smaple output**

```shell
"https://github.com/REAANDREW/fake-winter-fuel-benefit-service/releases/download/0.1.0/linux_amd64_fake-winter-fuel-benefit-service"
```
