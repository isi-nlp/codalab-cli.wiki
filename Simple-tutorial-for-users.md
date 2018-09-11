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
```
cl upload opennmt.sh -w opennmt
```
You will get a uuid of the bundle. Please remember the bundle id you often use for convenience.
### 3. Create your bash script
You have to put the args for qsub in the bash script.
[opennmt.sh]
```
#!/usr/bin/env bash

#$ -P other -cwd -pe mt 4 -l h_vmem=6G,gpu=1,h_rt=24:00:00

source /nas/home/tianxie/anaconda2/bin/activate torch

export onmt={{OpenNMT-py}}
export data={{swa}}

perl $onmt/tools/tokenizer.perl -l swa < $data/swa.train.src > train.tok.src
perl $onmt/tools/tokenizer.perl -l en < $data/swa.train.tgt > train.tok.tgt

perl $onmt/tools/tokenizer.perl -l swa < $data/swa.dev.src > val.tok.src
perl $onmt/tools/tokenizer.perl -l en < $data/swa.dev.tgt > val.tok.tgt

perl $onmt/tools/tokenizer.perl -l swa < $data/swa.test.src > test.tok.src
perl $onmt/tools/tokenizer.perl -l en < $data/swa.test.tgt > test.tok.tgt

python $onmt/preprocess.py -train_src train.tok.src -train_tgt train.tok.tgt -valid_src val.tok.src -valid_tgt val.tok.tgt -save_data demo

python $onmt/train.py -data demo -save_model demo-model -train_steps 5000 -gpuid 0 -optim adam -learning_rate 0.001

python $onmt/translate.py -model demo-model_step_5000.pt -src test.tok.src -output pred.tok -replace_unk -verbose -gpu 0

perl $onmt/tools/detokenize.perl -l en < pred.tok > pred.txt

perl $onmt/tools/multi-bleu-detok.perl $data/swa.test.tgt < pred.txt > result.txt 
```
### 4. Run your job
```
cl run OpenNMT:0xa86b55 wmt:0x5f2524 'opennmt.sh:0x0a387c' 'opennmt.sh'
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