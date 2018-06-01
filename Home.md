Welcome to the codalab-cli wiki!

## 1. Worker daemon deployment

```
sudo cp path-to-codalab-cli/codalab.service /lib/systemd/system/network-online.target.wants/
```
For example,
```
sudo cp /nas/home/tianxie/codalab-cli/codalab.service /lib/systemd/system/network-online.target.wants/
```