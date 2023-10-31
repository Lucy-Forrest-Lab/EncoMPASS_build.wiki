Locusts is a Python package for distributing large amounts of short jobs on a local or remote machine or on a cluster running Slurm workload manager. EncoMPASS uses locusts for managing the submission, control and result collection of the following processes:

- Sequence alignments with MUSCLE
- Membrane protein model immersions with PPM
- Structure alignments with Fr-TM-Align
- Symmetric region detection with Ce-Symm and SymD
- Analysis plot creation

In general, locusts uses a parameter file containing the information needed for distributing the jobs. EncoMPASS automatically compiles the needed locusts parameter file as well as preparing the rest of the required input files, and incorporates a range of options in order for the user to set the correct locusts parameters for running on the wanted machine/cluster.

Locusts is compatible with Singularity/Apptainer containerization. For better portability, the current EncoMPASS version uses a Singularity/Apptainer container for collecting external executables.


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
    * `-np`, `--number_of_processors` [Default: `1`]: number of processors locusts will use for running the job on your local machine. This amount does _not_ include the locusts manager itself (which will take one extra processor).
- Options for running on a Slurm-running cluster
    * `-host`, `--host_name` [Default: no default]: name of the host cluster. This must be the name of the frontend machine of the cluster
    * `-partition` `--hpc_partition` [Default: ]


### UNTIL HERE

    options['RUN'][('np', 'number_of_processors')] = '1'
    options['RUN'][('code', 'main_code')] = 'ENC' + datetime.datetime.fromtimestamp(time.time()).strftime('%Y%m%d') + 'XXXX'
    options['RUN'][('host', 'host_name')] = ''
    options['RUN'][('partition', 'hpc_partition')] = ''
    options['RUN'][('constraint', 'hpc_constraint_processors')] = ''
    options['RUN'][('walltime', 'hpc_walltime')] = '24:00:00'
    options['RUN'][('hpctpc', 'min_stack_per_core')] = '10'
    options['RUN'][('hpcdir', 'hpc_exec_path')] = ''
    options['RUN'][('shdir', 'local_shared_dir')] = ''
    options['RUN'][('nodescratch', 'nodewise_scratch_folder')] = ''
    options['RUN'][('nodescratchspace', 'nodewise_scratch_space')] = ''
    options['RUN'][('nodescratchpath', 'nodewise_scratch_path')] = ''
    options['RUN'][('email', 'email_address')] = ''
    options['RUN'][('extracmds', 'extra_outer_statements')] = ''
    options['RUN'][('nodes', 'requested_nodes')] = ''
    options['RUN'][('nodemem', 'memory_per_node')] = ''
    options['RUN'][('excl', 'exclusive_nodes')] = 'False'
    options['RUN'][('cpn', 'cpus_per_node')] = ''
    options['RUN'][('dtp', 'data_transfer_protocol')] = ''
    options['RUN'][('ol', 'offline')] = 'False'
    options['RUN'][('fud', 'force_update')] = 'False'
    options['RUN'][('', 'download_date_threshold')] = '30'
    options['RUN'][('repo', 'from_repo')] = ''
    options['RUN'][('pdbmirror', 'pdb_local_mirror')] = ''
    options['RUN'][('mmcifmirror', 'mmcif_local_mirror')] = ''   
    options['RUN'][('hpcactipy', 'hpc_python_activate_command')] = ''


