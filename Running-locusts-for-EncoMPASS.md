[Locusts](https://github.com/EdoardoSarti/locusts) is a python package for distributing large amounts of short tasks over the nodes of any cluster featuring Slurm as its workload manager.

## Installation

`pip install locusts`
Locusts is already among the required python packages. You might want to run `pip install locusts --upgrade` from time to time.

## Usage
Locusts allows you to run the same command over a very large amount of input files. The main command must be expressed as a bash script, but this script can contain calls to any external program (even python itself).

There are two ways of running a command on locusts:
- Default mode: use this mode if your script does not need anything else than input files and only produces output files, e.g. an alignment algorithm taking in amino acid sequence files and returning aligned sequence files.
- Custom mode: use this mode if your command also acts on your filesystem (e.g. it moves files from one folder to another) or needs a filesystem structure to work (e.g. a program assuming the existence of a directory).

The frontend function is the `launch` function of the `swarm` library. The compulsory arguments for the `launch` function vary between the two modes (see dedicated pages).

## Execution flow
Locusts's workflow can be divided in the following steps:
1. **Initialization and input file parsing**. Locusts's parameters are set by parsing the input parameter file. The parameters not specified in the file will be set to default values.
2. Creation of the filesystem where calculations will take place
3. Creation of the execution and management scripts for running and distributing the jobs on the specified machine(s)
4. Job launching and supervision
5. Results collection and filesystem clean-up


