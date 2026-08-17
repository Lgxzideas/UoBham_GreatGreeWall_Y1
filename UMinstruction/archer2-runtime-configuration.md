# ARCHER2 Runtime Configuration

## Purpose

This document records the ARCHER2 resource configuration used by the
UKESM1.1 coupled workflow.

It focuses on:

- atmosphere, NEMO and XIOS process decomposition;
- MPI and OpenMP configuration;
- compute-node calculations;
- Slurm wallclock settings;
- generated runtime commands;
- lessons learned while diagnosing the coupled task.

## Why the generated job files matter

The Rose configuration editor shows the intended resource settings.

However, the definitive evidence of the resources requested from ARCHER2 is
contained in the generated Cylc job script and coupled-model driver command.

The most useful files are:

~~~text
~/cylc-run/<workflow>/runX/log/job/<cycle>/coupled/NN/job

~/cylc-run/<workflow>/runX/work/<cycle>/coupled/driver_cmd
~~~

The generated Slurm directives can be inspected with:

~~~bash
grep -n '^#SBATCH' \
  ~/cylc-run/<workflow>/runX/log/job/<cycle>/coupled/NN/job
~~~

The actual commands used to launch the atmosphere, NEMO and XIOS components
can be inspected with:

~~~bash
cat \
  ~/cylc-run/<workflow>/runX/work/<cycle>/coupled/driver_cmd
~~~

## Tested coupled decomposition

The tested UKESM1.1 configuration used the following decomposition.

### Atmosphere

~~~text
Processes East-West: 32
Processes North-South: 18
MPI processes: 576
OpenMP threads per MPI process: 2
~~~

The number of atmosphere MPI processes is:

~~~text
32 x 18 = 576 MPI processes
~~~

Each atmosphere MPI process uses two OpenMP threads:

~~~text
576 MPI processes x 2 OpenMP threads
= 1152 physical CPU cores
~~~

ARCHER2 provides 128 physical CPU cores per compute node.

The required number of atmosphere nodes is therefore:

~~~text
1152 physical cores / 128 cores per node
= 9 atmosphere nodes
~~~

The generated atmosphere launch command contained:

~~~bash
srun \
  --het-group=0 \
  --nodes=9 \
  --ntasks=576 \
  --tasks-per-node=64 \
  --cpus-per-task=2 \
  --hint=nomultithread \
  --distribution=block:block \
  --export=all,OMP_NUM_THREADS=2,HYPERTHREADS=1,OMP_PLACES=cores \
  ./atmos.exe
~~~

This layout gives:

~~~text
64 MPI tasks per node x 2 physical cores per task
= 128 physical cores per node
~~~

The number `128` refers to the physical CPU cores available on each ARCHER2
node. It does not mean that the workflow requests 128 nodes.

## Atmosphere Rose configuration

The atmosphere settings used in Rose were:

~~~text
Use max processes per node = FALSE
Max number of processes per node = 128
~~~

This explicitly tells the workflow to calculate the atmosphere node count
using 128 physical cores per ARCHER2 node.

With 576 MPI processes and two OpenMP threads per process, the resulting
atmosphere allocation is nine nodes.

## NEMO configuration

The tested NEMO decomposition was:

~~~text
Processes East-West: 12
Processes North-South: 9
MPI processes: 108
OpenMP threads per MPI process: 1
~~~

The total number of NEMO MPI processes is:

~~~text
12 x 9 = 108 MPI processes
~~~

The generated NEMO launch command contained:

~~~bash
--het-group=1 \
--nodes=1 \
--ntasks=108 \
--tasks-per-node=112 \
--cpus-per-task=1 \
--cpu-bind=cores \
--export=all,OMP_NUM_THREADS=1,HYPERTHREADS=1 \
./ocean.exe
~~~

The 108 NEMO processes were therefore placed on one ARCHER2 compute node.

The node has 128 physical cores, so the NEMO component does not use every
available core on its assigned node.

This is expected because the configured NEMO decomposition contains 108
processes, not 128 processes.

## NEMO-CICE Rose configuration

The NEMO-CICE setting was retained as:

~~~text
Use max processes per node = TRUE
~~~

An attempt was made to disable the automatic setting and manually enter:

~~~text
Max number of processes per node = 128
~~~

However, Rose reported a metadata validation error for the manually entered
NEMO-CICE value.

The manual value was therefore removed and the original automatic setting was
restored.

The generated driver command had already demonstrated that the automatic
resource calculation correctly assigned the 108 NEMO processes to one node.

The atmosphere and NEMO-CICE controls should not be assumed to use identical
resource-calculation logic.

The resulting configuration was:

~~~text
Atmosphere:
Use max processes per node = FALSE
Max number of processes per node = 128

NEMO-CICE:
Use max processes per node = TRUE
~~~

## XIOS configuration

The tested XIOS configuration used:

~~~text
XIOS processes: 6
OpenMP threads per process: 1
~~~

The generated XIOS launch command contained:

~~~bash
--het-group=2 \
--nodes=1 \
--ntasks=6 \
--tasks-per-node=8 \
--cpus-per-task=1 \
--cpu-bind=cores \
--export=all,OMP_NUM_THREADS=1,HYPERTHREADS=1 \
./xios.exe
~~~

XIOS therefore used one compute node with six processes.

## Total coupled allocation

The complete coupled-model allocation was:

~~~text
Atmosphere: 9 nodes
NEMO:       1 node
XIOS:       1 node
Total:     11 nodes
~~~

The generated Slurm job script contained:

~~~text
#SBATCH --nodes=11
~~~

This confirmed that the requested total node count was consistent with the
component-level decomposition.

## Slurm directives

The generated coupled job script included directives similar to:

~~~text
#SBATCH --job-name=coupled.<cycle>.<workflow>
#SBATCH --output=<workflow-log-path>/job.out
#SBATCH --error=<workflow-log-path>/job.err
#SBATCH --time=130:00
#SBATCH --chdir=<ARCHER2-work-directory>
#SBATCH --partition=standard
#SBATCH --qos=standard
#SBATCH --account=<project-account>
#SBATCH --nodes=11
~~~

Sensitive values such as usernames and project account codes must not be
committed to this public repository.

## Interpreting the wallclock value

The directive:

~~~text
#SBATCH --time=130:00
~~~

means:

~~~text
130 minutes
= 2 hours 10 minutes
~~~

It does not mean 130 hours.

The corresponding Rose wallclock configuration was therefore correctly passed
to Slurm.

## Coupled-task time-limit failure

A coupled-model test ended with:

~~~text
CANCELLED DUE TO TIME LIMIT
~~~

The final Cylc status included:

~~~text
failed/TERM
~~~

This indicated that Slurm terminated the job because the requested wallclock
limit had been reached.

It was not, by itself, evidence of:

- a scientific instability;
- a segmentation fault;
- an MPI configuration failure;
- an atmosphere model abort;
- a NEMO model abort.

The task logs must be inspected to distinguish a wallclock termination from a
scientific or technical model failure.

## Inspecting atmosphere progress

The primary atmosphere output was stored under:

~~~text
work/<cycle>/coupled/pe_output/
~~~

The processor-zero output file followed a pattern similar to:

~~~text
<run-id>.fort6.pe000
~~~

The end of the file can be inspected with:

~~~bash
tail -100 \
  ~/cylc-run/<workflow>/runX/work/<cycle>/coupled/pe_output/<run-id>.fort6.pe000
~~~

The output contains progress messages such as:

~~~text
Atm_Step: Timestep 82
Model time: 1850-01-02 03:20:00
~~~

These model timestamps provide direct evidence of the simulated date reached
by the atmosphere.

They are more reliable than interpreting auxiliary files whose meaning has not
yet been confirmed.

## The time.step file

The coupled work directory contained a file named:

~~~text
time.step
~~~

The file contained:

~~~text
32
~~~

This number was initially suspected to represent a model day.

However, the atmosphere PE0 output showed that the model had only advanced to
approximately 1850-01-02.

Therefore, the value in `time.step` could not be interpreted as the thirty-
second simulated day.

General lesson:

> Do not infer model progress from an auxiliary controller file without first
> confirming how that file is written and what its value represents.

## Inspecting NEMO output

The coupled work directory contained:

~~~text
ocean.output
nout.000000
solver.stat
icebergs.stat
debug.root.01
debug.root.02
debug.root.03
~~~

The NEMO output can be searched with:

~~~bash
grep -nEi \
  'E R R O R|error|abort|fatal|failed' \
  ocean.output debug.root.* \
  2>/dev/null
~~~

The end of the NEMO output can be viewed with:

~~~bash
tail -100 ocean.output
~~~

NEMO output may be buffered, so its final modification time and final printed
time step should be interpreted alongside the atmosphere PE0 output and the
Slurm job status.

## Testing switches

The workflow testing options were checked in the Rose interface.

The following options were disabled:

~~~text
Test restartability = FALSE
Test rigorous compiler option = FALSE
Test PE decomposition change = FALSE
Archive integrity = FALSE
CPMIP load balancing analysis = FALSE
~~~

This ruled out these optional tests as the cause of the observed coupled-task
runtime behaviour.

## Do not install Slurm on PUMA2

The `sacct` command was attempted on PUMA2 and was not available.

PUMA2 offered to install a local Slurm package. This installation should not be
performed.

PUMA2 is not the ARCHER2 Slurm login environment.

Commands such as the following should be run on an ARCHER2 login node:

~~~bash
sacct -j <job-id> \
  --format=JobID,JobName,State,Elapsed,Timelimit,NNodes,NCPUS,AllocCPUS
~~~

If access to `sacct` is unnecessary, the generated job script and
`driver_cmd` provide sufficient information to verify the requested resources.

## Recommended diagnostic sequence

When a coupled task runs slowly or reaches its wallclock limit:

1. inspect `job.err` for the direct termination reason;
2. inspect the generated `#SBATCH` directives;
3. inspect `driver_cmd`;
4. confirm the actual atmosphere, NEMO and XIOS process counts;
5. inspect the atmosphere PE0 model timestamp;
6. inspect NEMO and XIOS output;
7. check whether optional performance or testing modes are active;
8. compare the configuration with an appropriate UKESM1.1 reference workflow;
9. avoid increasing the wallclock until the cause of slow progress is
   understood.

## Main lessons

1. The Rose interface shows intended settings, but the generated job script
   shows the actual Slurm request.

2. The generated `driver_cmd` shows the actual MPI and OpenMP launch layout.

3. The value `128` refers to physical cores per ARCHER2 node.

4. The atmosphere used nine nodes because it required 1152 physical cores.

5. NEMO used one node because the configured decomposition contained 108 MPI
   processes.

6. XIOS used one node with six processes.

7. The total coupled allocation was eleven nodes.

8. A wallclock termination should not automatically be interpreted as a model
   crash.

9. Model progress should be determined from model timestamps in the component
   output.

10. Platform tools should be run on the appropriate platform. ARCHER2 Slurm
    tools should not be installed locally on PUMA2.
