Locusts is a Python package for distributing large amounts of short jobs on a local or remote machine or on a cluster running Slurm workload manager. EncoMPASS uses locusts for managing the submission, control and result collection of the following processes:

- Sequence alignments with MUSCLE
- Membrane protein model immersions with PPM
- Structure alignments with Fr-TM-Align
- Symmetric region detection with CE-Symm and SymD
- Analysis plot creation

In general, locusts uses a parameter file containing the information needed for distributing the jobs. EncoMPASS automatically compiles the needed locusts parameter file as well as preparing the rest of the required input files, and incorporates a range of options in order for the user to set the correct locusts parameters for running on the wanted machine/cluster.

Locusts is compatible with Singularity/Apptainer containerization. For better portability, the current EncoMPASS version uses a Singularity/Apptainer container for collecting external executables.

## Example: run MUSCLE pairwise sequence alignments on a remote cluster
This example is based on the `run_MUSCLE` function located in the `complete_information` library.

### Aim
Our aim is to run MUSCLE on a large set of fasta files containing pairs of sequences, collect the alignment and calculate the sequence identity of the two sequences with a short standalone Python3 script named `seqid.py`.

### Strategy
Running each MUSCLE alignment (~1s) as a separate task is wasteful even if done with `locusts`. For this reason, alignments are grouped in batches: what we really submit will not be a raw MUSCLE call (`/path/to/MUSCLE -in input_file -out output_file`), but a short bash script that iterates the command over a set of files and extracts the sequence identity using the `seqid.py` script.

### 0. Create the `locusts` parameter file
The `locusts` parameter file contains all important information for connecting to the cluster. In EncoMPASS, it is a reflection of the options you have specified in the EncoMPASS instruction file (see section below). The `write_locusts_parfile` function contained in `supporting_functions` will translate the EncoMPASS options set by the user into the `locusts` parameter file. 

```python
parameter_file = locations['FSYSPATH']['logs'] + 'PPM_locusts.par'
write_locusts_parfile(options, parameter_file, options['RUN'][('code', 'main_code')] + '_PPM')
```

### 1. Create input and output directories
Designate a location where to put the two directories that will contain the input and output of the `locusts` run
```python
os.mkdir(input_dir)
os.mkdir(output_dir)
```

### 2. Create input files
Add the `seqid.py` file:
```python
seqid_py = input_dir + "seqid.py"
shutil.copyfile(locations['SYSFILES']['seqid_py'], seqid_py)
```

Create the command file that will launch each MUSCLE run. You will need one of these for each task you want to run. In our case, a "task" is a set of wanted alignments to a given sequence
```
# Argument1 : <id>

SEQS_FILENAME="${1}_seqpairs.txt"
TMPLIST_FILENAME="${1}.tmp.txt"
LOG_FILENAME="${1}.log.txt"
OUT_FILENAME="${1}_seqids.txt"
rm ${TMPLIST_FILENAME}

# Creates a file with a list of sequences to be run
awk -v lfn=seqlist.tmp.txt
  '$1=="INIT"{if (filename) {close(filename)}; filename = $2 "_" $3 ".fa"; printf "" > filename; next}
  {print >> filename; print filename >> lfn}' ${SEQS_FILENAME}

# Creates the list of files to be submitted to MUSCLE
sort -nk1,2 seqlist.tmp.txt | uniq > ${TMPLIST_FILENAME}

# Runs MUSCLE on the compiled list of files and calculates the sequence identity
for x in `cat ${TMPLIST_FILENAME}`
do
  /cluster/path/to/MUSCLE -in ${x} -out ${x%".fa"}.out.fa
  python3 seqid.py ${x%".fa"}.out.fa >> ${OUT_FILENAME}
done &> ${LOG_FILENAME}

rm ${TMPLIST_FILENAME}
```

Each task will thus need a copy of this command file and an input file containing a list of sequence pairs to run.
Save the copies of the above command file and the relative lists by naming them `<id>_cmd.sh` and `<id>_seqpairs.txt`, where `<id>` is the PDB code of the protein that will be aligned against the proteins in the list.

### 3. Locusts instructions

Give `locusts` all the instructions it needs:
- What input files to expect? In this case, each task will expect the bash command file and the sequence list file
- What input files will be shared between tasks? In this case, the sequence identity script
- What command to pass to `locusts`? In this case, the command for copying the shared file locally to the node, and then launch the command file
- What output files to expect? In this case, the command file should produce a file named `<id>_seqids.txt` where the sequence identity of the alignments will be collected

```python
specific_inputs = ['<id>_seqpairs.txt', '<id>_cmd.sh']
shared_inputs = ['pyscr:seqid.py']
command_template = "cp <shared>pyscr . ; bash <id>_cmd.sh <id>"
outputs = ['<id>_seqids.txt']
```

### 4. Launch the job

Call the `launch` function in the `swarm` library of `locusts` for launching the job:

```python
locusts.swarm.launch(
  indir=input_dir,
  outdir=output_dir,
  code=batch_job_code,
  spcins=specific_inputs,
  shdins=shared_inputs,
  outs=outputs,
  cmd=command_template,
  parf=parameter_file
)
```

This function will initiate a cycle of remote checks that will keep the user updated on how many tasks are still pending and how many have been run. At the end of the execution, `locusts` will print a short summary on screen.

### 5. Collect the results

The results will be available in the designated output directory. A log file will inform you of any missing file. Note: only the expected output files will be collected. Any other file produced during the run will not be copied over the output folder and will be removed.


## Options

The EncoMPASS options regarding locusts settings are the following:
- Singularity/Apptainer paths to the used external executables:
    * `-sigppm`, `--sig_ppm_path` [Default: `'/EncoMPASS/ppm/immers'`]
    * `-sigmuscle`, `--sig_muscle_path` [Default: `'/EncoMPASS/muscle3.8.31/muscle3.8.31_i86linux64'`]
    * `-sigcesymm`, `--sig_cesymm_path` [Default: `'/EncoMPASS/cesymm-2.1.0/runCESymm.sh'`]
    * `-sigcesymmsmall`, `--sig_cesymm_small_path` [Default: `'/EncoMPASS/cesymm-2.1.0/runCESymm_small.sh'`]
    * `-sigsymd`, `--sig_symd_path` [Default: `'/EncoMPASS/symd1.61/src/symd1.61-linux'`]
    * `-sigquatsymm`, `--sig_quatsymm_path` [Default: `'/EncoMPASS/quatsymm-2.2.3-SNAPSHOT/runQuatSymm.sh'`]
    * `-sigfrtmalign`, `--sig_frtmalign_path` [Default: `'/EncoMPASS/frtmalign/frtmalign'`]
    * `-sigdssp`, `--sig_dssp_path` [Default: `'/EncoMPASS/dssp-3.1.4/bin/mkdssp'`]
- Main options
    * `-hpc`, `--run_on_hpc` [Default: `False`]: set `False` if you want to run the locusts job on your local machine, `True` if on a Slurm-running cluster
    * `-code`, `--main_code` [Default: a dated string starting with `ENC`]: string used for labeling jobs and service files
- Options for running on your local machine
    * `-np`, `--number_of_processors` [Default: `1`]: number of processors locusts will use for running the job on your local machine. This amount does _not_ include the locusts manager itself (which will take one extra processor)
- Options for running on a Slurm-running cluster
    * `-host`, `--host_name` [Default: no default]: name of the host cluster. This must be the name of the frontend machine of the cluster
    * `-partition` `--hpc_partition` [Default: `''`]: name of the queue on the host cluster
    * `-constraint` `--constraint` [Default: `''`]: (optional) name  of the processor type for restraining the job to only be run on certain types of cores
    * `-walltime` `--hpc_walltime` [Default: `'24:00:00'`]: job walltime
    * `-hpctpc` `--min_stack_per_core` [Default: `'10'`]: minimum number of tasks to be assigned to each core. If this threshold is not attained, the number of cores to reserve will be lowered until the threshold is met
    * `-hpcdir` `--hpc_exec_path` [Default: `''`]: directory of the cluster from where the jobs will be launched
    * `-shdir` `local_shared_dir` [Default: `''`]: (optional) local directory lying on a filesystem shared with the cluster
    * `-nodescratch` `--nodewise_scratch_folder` [Default: `''`] (optional) scratch folder accessible from each node (useful for large amounts of I/O operations)
    * `-email` `--email_address` [Default: `''`] (optional) email address for being notified of job submission/completion/termination
    * `-extracmds` `--extra_outer_statements` [Default: `''`] (optional) option for manually inserting specific commands for the top-layer manager script
    * `-nodes` `--requested_nodes` [Default: `''`] number of requested nodes
    * `-nodemem` `--memory_per_node` [Default: `''`] (optional) requested RAM per node
    * `-excl` `--exclusive_nodes` [Default: 'False'] nodes will / will not be accessible to other users of the cluster during the execution
    * `-cpn` `--cpus_per_node` [Default: `''`] (optional) select nodes with a fixed number of cpus
    * `-dtp` `--data_transfer_protocol` [Default: `''`] select a data transfer protocol file for communicating with the cluster
    * `-hpcactipy` `--hpc_python_activate_command` [Default: `''`] command for activating a (already present) Python3 environment on the cluster 