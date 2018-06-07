Welcome to the codalab-cli wiki!

## Worker daemon deployment

Get the source code
```
git clone https://github.com/isi-nlp/codalab-cli.git
```
Switch to isi_cluster branch
```
git checkout isi_cluster
```
Then you need to copy codalab.service to /lib/systemd/system/network-online.target.wants/
```
sudo cp path-to-codalab-cli/codalab.service /lib/systemd/system/network-online.target.wants/
```
For example,
```
sudo cp /nas/home/tianxie/codalab-cli/codalab.service /lib/systemd/system/network-online.target.wants/
```
If you want to change the path, you have to make the paths in codalab.service consistent with the new path.
```
[Service]
ExecStart=path-to-codalab-cli/worker/codalabworker/worker.sh --server http://bundlehost:2900 --password path-to-root.password
```
Then make a symbolic link to /lib/systemd/system/codalab.service in /etc/systemd/system/network-online.target.wants/
You may have to create the network-online.target.wants folder in /etc/systemd/system/
```
sudo ln -s /lib/systemd/system/codalab.service /etc/systemd/system/network-online.target.wants/
```
Then start the service.
```
sudo systemctl start codalab
```