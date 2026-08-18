# Cylc 7 to Cylc 8 Migration Notes

## Background

The original workflow was a Cylc 7 UKESM1.1 pre-industrial coupled
configuration.

A new workflow was created by following the official Cylc 7 to Cylc 8
migration procedure. The migrated workflow validated successfully under
Cylc 8, but runtime testing revealed obsolete ARCHER2 software-environment
settings inherited from the Cylc 7 workflow.

The basic Cylc update process should follow the NCAS tutorial:
https://cms.ncas.ac.uk/cylc8/upgrading-workflows/

This demonstrates an important distinction:

> Successful Cylc 8 validation confirms that the workflow definition is
> syntactically valid. It does not confirm that external compiler modules,
> shared software paths, or platform-specific settings remain available.

## Workflow lineage

The workflow lineage was:

~~~text
UKESM1.1 pre-industrial control
    |
    v
Cylc 7 working copy
    |
    v
Cylc 8 migrated workflow
~~~

The workflow syntax was upgraded, but several external ARCHER2 settings
remained unchanged.

## Problem 1: obsolete CCE compiler module

### Observed error

The `fcm_make2_*` tasks initially failed with:

~~~text
Lmod has detected the following error:
The following module(s) are unknown:

cce/12.0.3
~~~

### Diagnosis

The obsolete module was located in:

~~~text
site/archer2.rc
~~~

The relevant command was:

~~~bash
module load cce/12.0.3
~~~

The workflow files were searched with:

~~~bash
grep -RIn \
  --exclude-dir=log \
  --exclude-dir=work \
  --exclude-dir=share \
  'cce/12\.0\.3' \
  .
~~~

The available compiler modules were checked on an ARCHER2 login node:

~~~bash
module spider cce
~~~

The available versions included:

~~~text
cce/15.0.0
cce/16.0.1
~~~

### Environment test

The proposed replacement environment was tested interactively:

~~~bash
module restore
module load cce/15.0.0
module swap craype-network-ofi craype-network-ucx
module swap cray-mpich cray-mpich-ucx
module load atp
module list
~~~

The test confirmed that the following modules could be loaded together:

~~~text
cce/15.0.0
craype-network-ucx
cray-mpich-ucx
atp
~~~

### Solution

The compiler command was updated to:

~~~bash
module load cce/15.0.0
~~~

The UCX, Cray MPI and ATP commands were retained after the module combination
was successfully tested.

## Problem 2: obsolete MOCI module path

### Observed error

After correcting the CCE version, the build failed with:

~~~text
Lmod has detected the following error:
Unable to find:

GC3-PrgEnv/2.0/94430
~~~

### Original settings

The original workflow contained:

~~~text
USE_MODULES='custom'
MOCI_MODULE_PATH='/common/moci/modules/modules'
CONFIG_MODULE_NAME='GC3-PrgEnv/2.0/94430'
~~~

The generated job script expanded these settings to:

~~~bash
module use /common/moci/modules/modules
module load GC3-PrgEnv/2.0/94430
~~~

### Diagnosis

The following path did not exist on the current ARCHER2 system:

~~~text
/common/moci/modules/modules
~~~

The current MOCI module directories were located under:

~~~text
/work/y07/shared/umshared/moci/modules
~~~

The current GC3 module directory was:

~~~text
/work/y07/shared/umshared/moci/modules/modules/GC3-PrgEnv
~~~

The available versions were:

~~~text
GC3-PrgEnv/v1
GC3-PrgEnv/v2
GC3-PrgEnv/v3
~~~

The default link pointed to:

~~~text
GC3-PrgEnv/v1
~~~

### Solution

The workflow settings were updated to:

~~~text
USE_MODULES='custom'
MOCI_MODULE_PATH='/work/y07/shared/umshared/moci/modules/modules'
CONFIG_MODULE_NAME='GC3-PrgEnv/v1'
~~~

The generated module commands then became:

~~~bash
module use /work/y07/shared/umshared/moci/modules/modules
module load GC3-PrgEnv/v1
~~~

After this change, `fcm_make2_um` completed successfully.

## Why GC3-PrgEnv could not simply be removed

During diagnosis, the `GC3-PrgEnv` module-loading command was temporarily
removed.

The subsequent build failed with an undefined variable:

~~~text
prism_path
~~~

The generated FCM configuration required paths such as:

~~~text
$prism_path/lib
$prism_path/build/lib/psmile.MPI1
~~~

This demonstrated that `GC3-PrgEnv` was not a scientific-model switch.

The module supplied environment information required by coupled-model
dependencies, including:

- OASIS/PRISM;
- XIOS;
- associated compilation and linking paths.

The correct solution was therefore to update the MOCI path and GC3 module
version rather than remove the module-loading step.

## Problem 3: temporary changes made only in cylc-run

During the initial diagnosis, some settings were changed directly in:

~~~text
~/cylc-run/<workflow>/run1
~~~

The corrected `run1` worked, but a later `cylc vip` installed a new run from
the source workflow. The old configuration reappeared because the source
files had not been updated.

### Directory distinction

The source workflow is stored under:

~~~text
~/roses/<workflow>
~~~

Installed runtime copies are stored under:

~~~text
~/cylc-run/<workflow>/runX
~~~

Changes made under `cylc-run` affect only that specific installed run.

Permanent workflow changes must be applied to:

~~~text
~/roses/<workflow>
~~~

## Correct use of cylc vip

To create a new run, change to the source directory:

~~~bash
cd ~/roses/<workflow>
cylc vip
~~~

The command performs:

~~~text
validate
install
play
~~~

Running `cylc vip` inside an existing installation such as:

~~~text
~/cylc-run/<workflow>/run1
~~~

causes an installation error because `run1` is a reserved installed-run
directory.

## Correct use of cylc vr

After changing the source configuration for an existing run:

~~~bash
cd ~/roses/<workflow>
cylc vr <workflow>/runX
~~~

This performs the required validation, reinstallation, and reload or play
operation for the existing workflow.

A failed task can then be retriggered individually:

~~~bash
cylc trigger <workflow>/runX//<cycle>/<task>
~~~

This avoids rebuilding or rerunning unrelated successful tasks when only a
runtime namelist or task configuration has changed.

## Validation warnings

The migrated workflow validated under Cylc 8 but still reported automatically
upgraded deprecated configuration items.

Examples included:

~~~text
[scheduling]max active cycle points
    -> [scheduling]runahead limit

[runtime][...][job]execution time limit
    -> [runtime][...]execution time limit

[cylc][events]timeout
    -> [cylc][events]stall timeout

[scheduling][dependencies][X]graph
    -> [scheduling][graph]X
~~~

These warnings did not cause the compiler-module failures, but they should
eventually be cleaned from the source workflow to avoid reliance on automatic
compatibility conversions.

## Final corrected environment

The corrected ARCHER2 build environment used:

~~~text
Compiler:
cce/15.0.0

Network:
craype-network-ucx

MPI:
cray-mpich-ucx

MOCI module path:
/work/y07/shared/umshared/moci/modules/modules

GC3 environment:
GC3-PrgEnv/v1

Additional tool:
atp
~~~

A sanitised version of the pre-script is stored in:

~~~text
examples/archer2-pre-script.example
~~~

## Main lessons

1. Cylc syntax migration does not automatically update external software
   modules.

2. A workflow can validate successfully while retaining obsolete ARCHER2
   paths.

3. Module availability should be checked with `module spider`.

4. Proposed module combinations should be tested interactively before
   resubmitting expensive jobs.

5. Environment modules that define dependency paths should not be removed
   without understanding what they provide.

6. Permanent changes belong in the workflow source directory.

7. Installed `cylc-run` files are useful for diagnosis but should not be
   treated as the authoritative workflow source.

8. `cylc vip` should be run from the source workflow directory.

9. `cylc vr` and individual task triggering are preferable when updating an
   existing run after a small configuration change.
