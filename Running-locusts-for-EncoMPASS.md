[Locusts](https://github.com/EdoardoSarti/locusts) is a python package for distributing large amounts of short tasks over the nodes of any cluster featuring Slurm as its workload manager.

## Installation

`pip install locusts`
Locusts is already among the required python packages. You might want to run `pip install locusts --upgrade` from time to time.

## Execution modes and locations
Locusts allows you to run the same command over a very large amount of input files. The main command must be expressed as a bash script, but this script can contain calls to any external program (even python itself).

Locusts can run jobs via two **execution modes**:
- Default mode: use this mode if your script does not need anything else than input files and only produces output files, e.g. an alignment algorithm taking in amino acid sequence files and returning aligned sequence files.
- Custom mode: use this mode if your command also acts on your filesystem (e.g. it moves files from one folder to another) or needs a filesystem structure to work (e.g. a program assuming the existence of a directory).

Locusts will always only run on the machine you launch it from, but it can manage to run jobs either locally or remotely depending on the chosen **execution location**:
- Local: the jobs will run on the same machine where locusts has been launched
- Remote: the jobs will run on a remote cluster of your choice. The cluster must use Slurm
- [Advanced use] Remote-shared: the jobs will run on a remote Slurm cluster of your choice, but the local machine shares a directory with the cluster

## Usage
The frontend function is the `launch` function of the `swarm` library. The compulsory arguments for the `launch` function vary between the two modes (see dedicated pages), but three arguments must always be set:
- `parf` : path of a locusts parameter file
- `cmd` : bash command template
- `code` : job code that will be used to label files/jobs

Remind this is not an exhaustive list of the necessary arguments for running locusts. For more detail, please check out the *Default mode* and *Custom mode* pages. 

## Execution flow
Locusts's workflow can be divided in the following steps:
1. **Initialization and input file parsing**. Locusts's parameters are set by parsing the input parameter file. The parameters not specified in the file will be set to default values.
2. **Creation of the filesystem where calculations will take place**. In order not to interfere with your work, Locusts always creates a separate environment for running the given commands. This environment is first created in a local cache folder, then it is transferred to the designated machine. At present, this proxy step is always mandatory - even for local runs.
3. **Creation of the execution and management scripts for running and distributing the jobs on the specified machine(s)**. Locusts creates a number of system files for managing the user's bash script.
4. **Job launching and supervision**. Locusts keeps in contact with the remote machine while minimizing the number of ssh queries, or interrogates the local machine about the job progress. Even in case of malfunctioning and crash, the submitted jobs will keep running (with no guarantee of completion).
5. **Results collection and filesystem clean-up**. Locusts collects all the results and checks for their integrity via the information provided by the user. This step can be run separately in case the job manager has previously crashed.

## Bash-based execution (and a word of caution)
Locusts is a python package, but it implements a **bash-based execution management**. Even when you want to run a python program, locusts always needs you to launch it from a bash script. Indeed, locusts tries needs a consistent and shared way for managing jobs on other machines: while python settings/versions/installations can vary, bash is a much more stable and suitable solution. It is the user who has to check the compatibility between the programs they want to use and the machines they intend to use.
