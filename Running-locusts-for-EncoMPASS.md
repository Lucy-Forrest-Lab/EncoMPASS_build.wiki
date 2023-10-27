[Locusts](https://github.com/EdoardoSarti/locusts) is a python package for distributing large amounts of short tasks over the nodes of any cluster featuring Slurm as its workload manager.

## Installation

`pip install locusts`
Locusts is already among the required python packages. You might want to run `pip install locusts --upgrade` from time to time.

## Contents
Locusts contains the following libraries:
- `swarm` is the frontend library
- `manager` 

## Usage
Locusts allows you to run the same command over a very large amount of input files. The command must be expressed as a bash script
There are two ways of running a command on locusts:
- Default mode: use this mode if your command does not need anything else than a certain amount of input files and only produces a certain amount of output files, e.g. an alignment algorithm taking in amino acid sequence files and returning aligned sequence files.
- Custom mode: use this mode if your command also acts on part of your filesystem (e.g. it moves files from one folder to another) or needs a filesystem structure to work (e.g. a program assuming the existence of any directory).

The frontend function is the `launch` function of the `swarm` library. The compulsory arguments for the `launch` function vary between the two modes, but the execution flow is similar and goes through the following main steps (which constitute the core of the main library, `manager`):
1. 
