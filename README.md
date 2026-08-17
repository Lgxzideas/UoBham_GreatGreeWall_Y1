# UKESM1.1 Great Green Wall Experiments
 
This repository documents the development of Great Green Wall experiments
using UKESM1.1 on ARCHER2.
 
The project is based on a pre-industrial UKESM1.1 coupled workflow migrated
from Cylc 7 to Cylc 8. The repository records the migration process,
ARCHER2 runtime configuration, prescribed vegetation settings, technical
problems encountered during testing, and the proposed development of
spatially realistic Great Green Wall land-cover scenarios.
 
## Project objectives
 
The project aims to:
 
1. migrate a UKESM1.1 coupled workflow from Cylc 7 to Cylc 8;
2. establish a working UKESM1.1 configuration on ARCHER2;
3. document residual platform problems revealed after the Cylc migration;
4. prescribe vegetation fractions without allowing dynamic plant functional
type competition to modify them;
5. construct a spatially realistic Great Green Wall mask;
6. compare a pre-industrial control simulation with Great Green Wall
sensitivity experiments.
 
## Workflow lineage
 
The current workflow was developed through the following sequence:
 
~~~text
UKESM1.1 pre-industrial control workflow
|
v
Cylc 7 working copy
|
v
Cylc 8 migrated workflow
~~~
 
The Cylc migration updated the workflow syntax, but runtime testing revealed
that several obsolete ARCHER2 compiler and software-module settings remained
in the migrated configuration.
 
This repository documents both the migration procedure and the additional
runtime corrections that were required.
 
## Repository structure
 
~~~text
UoBham_GreatGreeWall_Y1/
├── README.md
├── CHANGELOG.md
├── .gitignore
├── UMinstruction/
│ ├── cylc7-to-cylc8-migration.md
│ ├── archer2-runtime-configuration.md
│ ├── fixed-vegetation-with-triffid.md
│ └── ggwall-experiment-design.md
├── examples/
│ ├── archer2-pre-script.example
│ └── jules-vegetation-settings.example
└── figures/
└── README.md
~~~
 
## Documentation
 
### Cylc 7 to Cylc 8 migration
 
See:
 
~~~text
UMinstruction/cylc7-to-cylc8-migration.md
~~~
 
This document records:
 
- residual Cylc 7 platform settings found after migration;
- the obsolete `cce/12.0.3` compiler module;
- the obsolete `/common/moci/modules/modules` path;
- the obsolete `GC3-PrgEnv/2.0/94430` environment module;
- the distinction between the workflow source directory and an installed
`cylc-run` directory;
- the correct use of `cylc vip`, `cylc vr`, and task retriggering.
 
### ARCHER2 runtime configuration
 
See:
 
~~~text
UMinstruction/archer2-runtime-configuration.md
~~~
 
This document records:
 
- atmosphere, NEMO and XIOS process decomposition;
- MPI and OpenMP settings;
- ARCHER2 node calculations;
- generated Slurm directives;
- generated `srun` component-launch commands;
- wallclock diagnostics and time-limit failures.
 
### Fixed vegetation with TRIFFID
 
See:
 
~~~text
UMinstruction/fixed-vegetation-with-triffid.md
~~~
 
This document records:
 
- the reconfiguration failure caused by setting `l_triffid = FALSE`;
- the dependency of the existing four-pool soil carbon model on TRIFFID;
- the distinction between the TRIFFID framework and vegetation competition;
- the proposed fixed-vegetation configuration.
 
### Great Green Wall experimental design
 
See:
 
~~~text
UMinstruction/ggwall-experiment-design.md
~~~
 
This document describes the planned precipitation-isohyet mask and the
redistribution of JULES surface-tile fractions.
 
## Cylc 7 to Cylc 8 migration lesson
 
Successful Cylc 8 validation confirms that the workflow definition is
syntactically valid. It does not confirm that external compiler modules,
shared software paths, environment modules, or machine-specific settings are
still available.
 
The migrated workflow initially retained:
 
~~~text
cce/12.0.3
GC3-PrgEnv/2.0/94430
/common/moci/modules/modules
~~~
 
These settings were no longer valid in the current ARCHER2 environment.
 
The updated settings used during testing were:
 
~~~text
CCE compiler:
cce/15.0.0
 
MOCI module directory:
/work/y07/shared/umshared/moci/modules/modules
 
GC3 environment module:
GC3-PrgEnv/v1
~~~
 
The compiler and environment-module changes were tested on an ARCHER2 login
node before the affected workflow tasks were rerun.
 
## Source and run directories
 
An important lesson from the migration process was the distinction between the
workflow source directory and the installed runtime copy.
 
The source workflow is stored under:
 
~~~text
~/roses/<workflow>
~~~
 
Installed runs are stored under:
 
~~~text
~/cylc-run/<workflow>/runX
~~~
 
Temporary changes made directly under `cylc-run` affect only that installed
run. A subsequent `cylc vip` command installs a new run from the source
workflow and will not retain changes made only in an earlier `runX` directory.
 
Permanent changes must therefore be made in:
 
~~~text
~/roses/<workflow>
~~~
 
A new run is installed and started from the source directory with:
 
~~~bash
cd ~/roses/<workflow>
cylc vip
~~~
 
An existing installed run can be updated after changing the source with:
 
~~~bash
cd ~/roses/<workflow>
cylc vr <workflow>/runX
~~~
 
A failed task can then be retriggered individually.
 
## ARCHER2 resource configuration
 
The coupled model configuration uses the following process layout.
 
### Atmosphere
 
~~~text
Processes East-West: 32
Processes North-South: 18
MPI tasks: 576
OpenMP threads per MPI task: 2
~~~
 
The total atmosphere core requirement is:
 
~~~text
576 MPI tasks x 2 OpenMP threads = 1152 physical cores
~~~
 
ARCHER2 provides 128 physical cores per compute node:
 
~~~text
1152 / 128 = 9 atmosphere nodes
~~~
 
The atmosphere configuration therefore uses:
 
~~~text
9 nodes
64 MPI tasks per node
2 physical cores per MPI task
~~~
 
The generated atmosphere command contained:
 
~~~text
--nodes=9
--ntasks=576
--tasks-per-node=64
--cpus-per-task=2
~~~
 
This gives:
 
~~~text
64 MPI tasks per node x 2 cores per task = 128 cores per node
~~~
 
### NEMO
 
~~~text
Processes East-West: 12
Processes North-South: 9
MPI tasks: 108
OpenMP threads per MPI task: 1
~~~
 
The 108 NEMO processes are placed on one ARCHER2 node.
 
The generated NEMO command contained:
 
~~~text
--nodes=1
--ntasks=108
--cpus-per-task=1
~~~
 
### XIOS
 
~~~text
XIOS processes: 6
XIOS nodes: 1
~~~
 
The generated XIOS command contained:
 
~~~text
--nodes=1
--ntasks=6
--cpus-per-task=1
~~~
 
### Total coupled allocation
 
~~~text
Atmosphere: 9 nodes
NEMO: 1 node
XIOS: 1 node
Total: 11 nodes
~~~
 
For the atmosphere, the Rose configuration uses:
 
~~~text
Use max processes per node = FALSE
Max number of processes per node = 128
~~~
 
The value `128` means physical processor cores per node. It does not mean
128 compute nodes.
 
For NEMO-CICE, the workflow retains:
 
~~~text
Use max processes per node = TRUE
~~~
 
The automatic NEMO-CICE resource calculation correctly places the 108 NEMO
processes on one node.
 
Attempting to set the corresponding NEMO-CICE value manually to `128`
triggered a Rose metadata error. The automatic NEMO-CICE setting was therefore
restored.
 
## Wallclock diagnosis
 
The coupled job requested:
 
~~~text
#SBATCH --time=130:00
~~~
 
This means a wallclock limit of 130 minutes, equivalent to two hours and ten
minutes.
 
A coupled test ended with:
 
~~~text
CANCELLED DUE TO TIME LIMIT
~~~
 
This message indicated a Slurm wallclock termination rather than an immediate
scientific-model failure.
 
The atmosphere PE0 output was used to inspect the actual model progress. This
was more reliable than interpreting auxiliary controller files without first
checking their meaning.
 
The generated Slurm job and coupled launch command can be inspected using:
 
~~~bash
grep -n '^#SBATCH' \
~/cylc-run/<workflow>/runX/log/job/<cycle>/coupled/NN/job
 
cat \
~/cylc-run/<workflow>/runX/work/<cycle>/coupled/driver_cmd
~~~
 
## Important vegetation configuration
 
The intended prescribed-vegetation experiments use:
 
~~~text
l_triffid = TRUE
l_veg_compete = FALSE
~~~
 
### Why TRIFFID remains enabled
 
An initial test attempted to use:
 
~~~text
l_triffid = FALSE
~~~
 
The reconfiguration task failed with:
 
~~~text
Error from routine: check_jules_soil_biogeochem
 
RothC and ECOSSE soil models need a veg model (TRIFFID).
Set l_triffid=T.
~~~
 
The existing UKESM1.1 configuration uses a four-pool soil biogeochemistry
model that requires the TRIFFID framework.
 
Changing to `l_triffid = FALSE` would also require changing to a simplified
single-pool soil carbon model. That would introduce an additional scientific
difference between the control and Great Green Wall experiments.
 
The objective of this project is to control vegetation fractions, not to
replace the existing soil carbon model.
 
### Why vegetation competition is disabled
 
The objective is to prescribe and retain vegetation fractions rather than
allowing plant functional types to compete and alter their grid-cell coverage.
 
The adopted configuration is therefore:
 
~~~text
TRIFFID framework: retained
Soil carbon model: retained
Vegetation competition: disabled
Vegetation fractions: prescribed
~~~
 
This allows the existing UKESM1.1 soil carbon configuration to remain active
while preventing PFT competition from modifying prescribed tree, grass,
shrub and bare-soil fractions.
 
Other TRIFFID-related options are initially retained to minimise the number of
scientific differences from the parent UKESM1.1 configuration.
 
## Great Green Wall design
 
A fixed rectangular latitude-longitude mask can create an artificial straight
boundary across northern Africa.
 
Similarly, setting every targeted grid cell to 100 percent forest, grass, or
bare soil can create unrealistic discontinuities in:
 
- surface albedo;
- surface roughness;
- evapotranspiration;
- latent heat flux;
- soil-moisture recycling;
- land-atmosphere coupling.
 
The planned Great Green Wall mask will therefore follow climatological mean
annual precipitation isohyets rather than fixed latitude boundaries.
 
Candidate precipitation intervals include:
 
~~~text
50-100 mm yr-1
100-200 mm yr-1
200-300 mm yr-1
300-400 mm yr-1
~~~
 
The main non-extreme experiments will focus on the region between the
100 and 400 mm annual precipitation isohyets.
 
The 50 to 100 mm interval may be considered later for an extreme sensitivity
experiment.
 
## Vegetation-fraction modification
 
Within each target grid cell, the experiment will redistribute fractions of:
 
~~~text
broadleaf tree
needleleaf tree
C3 grass
C4 grass
shrub
bare soil
~~~
 
The experiment will preserve protected surface types where appropriate,
including:
 
~~~text
inland water
land ice
urban areas
ocean cells
selected crop categories
~~~
 
For every land grid cell:
 
~~~text
0 <= each tile fraction <= 1
 
sum(all surface-tile fractions) = 1
~~~
 
The experiment will not force all selected grid cells to become 100 percent
forest, grass, shrub, or bare soil.
 
## Preserving natural spatial variability
 
A preferred approach is to derive the target vegetation composition from a
neighbouring wetter precipitation interval.
 
For example:
 
~~~text
100-200 mm band receives characteristics from the 200-300 mm band
 
200-300 mm band receives characteristics from the 300-400 mm band
 
300-400 mm band receives characteristics from the 400-500 mm band
~~~
 
This approach preserves more of the original west-to-east variability across
the Sahel than assigning one uniform vegetation mixture to the entire region.
 
It also produces a naturally curved boundary that broadly follows the
climatological transition between the Sahara and the Sahel.
 
## Potential transition weighting
 
A continuous transition may be introduced near precipitation thresholds.
 
A generic blending relationship is:
 
~~~text
new_fraction =
(1 - weight) * control_fraction
+ weight * target_fraction
~~~
 
The transition weight can vary with climatological annual precipitation.
 
The discrete precipitation-band implementation will be tested first. A
smoothed implementation may later be developed as an additional sensitivity
experiment.
 
## Initial experiment pair
 
The first planned experiment pair is:
 
~~~text
CTRL
GGW_HIGH
~~~
 
### CTRL
 
~~~text
UKESM1.1 pre-industrial configuration
l_triffid = TRUE
l_veg_compete = FALSE
Original vegetation fractions
~~~
 
### GGW_HIGH
 
~~~text
Same coupled-model configuration as CTRL
Same initial conditions as CTRL
Same soil-carbon configuration as CTRL
Same TRIFFID and competition switches as CTRL
Modified vegetation fractions within the GGW mask
~~~
 
The primary scientific difference between CTRL and GGW_HIGH should be the
prescribed vegetation-fraction ancillary.
 
## Planned ancillary validation
 
Before running a production experiment, the vegetation ancillary must be
checked to confirm that:
 
1. every fraction lies between zero and one;
2. all tile fractions sum to one in every land grid cell;
3. the land-sea mask is unchanged;
4. inland water is unchanged;
5. land ice is unchanged;
6. grid cells outside the GGW mask are unchanged;
7. the intended precipitation-isohyet boundaries are followed;
8. the reconfiguration output contains the modified fractions;
9. the atmosphere start dump does not restore the old fractions;
10. the fractions remain fixed during model integration.
 
## Planned diagnostic figures
 
The project will produce:
 
1. control annual precipitation climatology;
2. 50, 100, 200, 300 and 400 mm precipitation isohyets;
3. the proposed Great Green Wall mask;
4. control bare-soil fraction;
5. GGW bare-soil fraction;
6. bare-soil fraction change;
7. tree fraction change;
8. grass fraction change;
9. shrub fraction change;
10. sum of all surface-tile fractions;
11. dominant surface type for visual overview only.
 
A dominant surface-type map will not be used as the sole validation because
each JULES grid cell may contain multiple surface tiles.
 
## Proposed development stages
 
### Stage 1: workflow validation
 
Confirm that the migrated Cylc 8 workflow builds and runs using the corrected
ARCHER2 environment.
 
### Stage 2: fixed-vegetation control
 
Run a control configuration using:
 
~~~text
l_triffid = TRUE
l_veg_compete = FALSE
~~~
 
Confirm that reconfiguration and the coupled model run successfully.
 
### Stage 3: ancillary construction
 
Construct and validate the precipitation-defined Great Green Wall vegetation
ancillary.
 
### Stage 4: reconfiguration testing
 
Run the reconfiguration task and confirm that the modified vegetation
fractions are present in the resulting start dump.
 
### Stage 5: coupled sensitivity testing
 
Run matched CTRL and GGW_HIGH experiments using otherwise identical model
settings.
 
## Data and code policy
 
This repository is intended for:
 
- research documentation;
- sanitised configuration examples;
- independently developed analysis scripts;
- ancillary-generation methods;
- figures derived from authorised project data.
 
This repository does not include:
 
- complete UM or UKESM source code;
- complete Met Office Rose suites;
- MOSRS-protected material;
- SSH keys or authentication files;
- ARCHER2 account credentials;
- project account codes;
- large model outputs;
- complete `cylc-run` installations.
 
## Disclaimer
 
This is a research-development repository.
 
The recorded settings describe a specific UKESM1.1 and ARCHER2 workflow and
should not be assumed to apply unchanged to other UM, JULES, UKESM, NEMO,
CICE, XIOS, ARCHER2, Rose, or Cylc versions.
 
All configuration changes should be validated against the exact model version,
workflow metadata, platform configuration, generated job scripts, and
scientific experiment requirements.
