Welcome to the codalab-cli wiki!

## 1. Worker daemon deployment

```
sudo cp path-to-codalab-cli/codalab.service /lib/systemd/system/network-online.target.wants/
```
For example,
```
sudo cp /nas/home/tianxie/codalab-cli/codalab.service /lib/systemd/system/network-online.target.wants/
```
If you want to change the path, you have to make the path in codalab.service(in [Service] part, there are two paths, the path to worker.sh and the path to worker's password file) consistent with the new path.
```
[Service]
ExecStart=path-to-codalab-cli/worker/codalabworker/worker.sh --server http://bundlehost:2900 --password path-to-root.password
```