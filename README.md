# dREG Docker

Instructions for running dREG using the docker image created by Cornell BioHPC.

## Installation

First, pull the docker image and download the dREG model

```bash
docker pull biohpc/dreg
wget ftp://cbsuftp.tc.cornell.edu/danko/hub/dreg.models/asvm.gdm.6.6M.20170828.rdata
# If the FTP link goes down, a copy of the model is archived at https://zenodo.org/records/10113379/files/asvm.gdm.6.6M.20170828.rdata
```

Place the model file `asvm.gdm.6.6M.20170828.rdata` into the same path as your bigWig files. Then to execute dREG, simply run:

```bash
$PATH_TO_FILES=/home/exouser/
$plus_bigWig=PROseq_plus.bw
$minus_bigWig=PROseq_minus.bw
$output_prefix=dREG_results

$n_cpus=8
$gpu_index=0

export DREG="docker run --gpus all -v $PATH_TO_FILES:/data -w /data biohpc/dreg"
time $DREG bash /dREG/run_dREG.bsh $plus_bigWig $minus_bigWig $output_prefix asvm.gdm.6.6M.20170828.rdata $n_cpus $gpu_index
```

We generally recommend allocating 4-16 CPUs to handle CPU-bound tasks, but you could scale this up or down depending on your system.
