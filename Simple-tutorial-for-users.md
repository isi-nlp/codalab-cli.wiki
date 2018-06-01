## For using CodaLab in your own terminal
### 1. Get the source code
```
git clone https://github.com/isi-nlp/codalab-cli.git
```
### 2. Switch to isi_cluster branch
```
git checkout isi_cluster
```
### 3. Setup
In the following, $HOME will refer to the directory where codalab-cli resides.

If you have root permission, you can simply setup.
```
cd $HOME/codalab-cli && ./setup.sh server
```
If you don't, install Anaconda2 first. 
Then, install these three packages:
```
conda install -c conda-forge watchdog
conda install -c conda-forge argcomplete
conda install -c bioconda fusepy
```
Export the bundle service's address:
```
export MAIN_BUNDLE_SERVICE=http://bundle_service_host
```

Then you should be able to use cl in your terminal.

## A simple example of running opennmt:
### 1. Create a new worksheet called opennmt:
```
cl new opennmt
```
### 2. Upload OpenNMT scripts and data to worksheet opennmt:
```
cl upload OpenNMT.tar.gz -w opennmt
```
```
cl upload data.tar.gz -w opennmt
```
You will get a uuid of the bundle. Please remember the bundle id you often use for convenience.
### 3. Create your bash script
You have to put the args for qsub in the bash script.
[A sample bash script](https://drive.google.com/open?id=1YKXlE0zAXK3kBPSF3yYxAj_4Bajz1JSH)
### 4. Run your job
```
cl run OpenNMT:0xa86b55 wmt:0x5f2524 'opennmt.sh:0x0a387c' 'qsub opennmt.sh'
```
cl run is followed by bundle name and id mappings. If the bundle is a single file, it should be put inside ''.
You only need to use first 6 digits of the uuid.  
Mappings are followed by your command. The command should be 'qsub your script'.
The mappings' names should be consistant with the names in your script, i.e., the names inside {{}}.
### 5. Simple management
Remove a bundle
```
cl rm bundle_id or bundle_name
```
If there are multiple bundles have the same name, the command will delete the latest one.  

Remove an empty worksheet
```
cl wrm worksheet_id or worksheet_name
```
Kill a running bundle
```
cl kill [-h] [-w WORKSHEET_SPEC] bundle_spec [bundle_spec ...]
```
For example
```
cl kill run-qsub(or bundle id) -w opennmt
```
You can refer to cl help for the usage of cl.
```
cl help
```