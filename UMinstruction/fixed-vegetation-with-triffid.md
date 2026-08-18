# Fixed Vegetation with TRIFFID and RothC

## Purpose

This document records the configuration developed for prescribing vegetation
fractions in the UKESM1.1 Great Green Wall experiments.

The scientific objective is to control the fractions of trees, grasses,
shrubs and bare soil within each land grid cell.

The prescribed fractions should not be altered by dynamic competition between
plant functional types during the simulation.

At the same time, the existing UKESM1.1 soil-carbon configuration should be
retained wherever possible so that the control and Great Green Wall
experiments differ primarily in their prescribed vegetation fractions.

(l_triffid and l_veg_compete configuration: https://metoffice.github.io/jules/vn8.0/namelists/jules_soil_biogeochem.nml.html and https://metoffice.github.io/jules/vn8.0/namelists/jules_vegetation.nml.html)

## Initial interpretation

The initial interpretation of "switch off dynamic vegetation" was to disable
TRIFFID completely:

~~~text
l_triffid = FALSE
~~~

The modified workflow was then used to start a new test simulation.

The build tasks completed, but the reconfiguration task failed before the
coupled model could run.

## Reconfiguration error

The direct error message was:

~~~text
Error code: 100

Error from routine:
check_jules_soil_biogeochem

Error message:
RothC and ECOSSE soil models need a veg model (TRIFFID).
Set l_triffid=T.
~~~

The error was repeated by several MPI ranks.

The later log messages included:

~~~text
MPI_Abort
Aborted
core dumped
return-code=134
~~~

These MPI messages were consequences of the JULES configuration check.

They were not evidence of an independent MPI, Slurm or ARCHER2 problem.

## How the error was diagnosed

The most important part of the log was the first JULES error block:

~~~text
Error from routine:
check_jules_soil_biogeochem
~~~

This identified the failing configuration check as the JULES soil
biogeochemistry validation.

The next line gave the scientific dependency:

~~~text
RothC and ECOSSE soil models need a veg model (TRIFFID).
~~~

The final line gave the required corrective action:

~~~text
Set l_triffid=T.
~~~

The diagnosis therefore came directly from the model configuration check.

The MPI abort messages occurred only after the individual model processes
encountered the same invalid configuration.

## Soil biogeochemistry options

JULES provides different soil biogeochemistry configurations.

The relevant conceptual distinction is:

~~~text
Single-pool soil carbon model:
Can be used when l_triffid = FALSE

Four-pool RothC-type soil carbon model:
Requires l_triffid = TRUE

ECOSSE soil model:
Requires l_triffid = TRUE
~~~

The current UKESM1.1 workflow does not use the simplified single-pool
configuration.

The parent workflow retains a four-pool soil-carbon configuration associated
with the TRIFFID framework.

Therefore, setting:

~~~text
l_triffid = FALSE
~~~

without also replacing the soil-carbon configuration creates an invalid
combination.

## Why the soil-carbon model was not changed

One possible technical response would be to use:

~~~text
l_triffid = FALSE
soil_bgc_model = 1
~~~

This would replace the existing four-pool soil-carbon configuration with the
simplified single-pool model.

However, this would change more than the vegetation dynamics.

It could also change:

- the number and structure of soil-carbon pools;
- soil-carbon turnover;
- soil respiration;
- litter transfer;
- vegetation-soil carbon coupling;
- the land-carbon response to the Great Green Wall perturbation.

The objective of the project is to investigate the climate effect of
prescribed Great Green Wall vegetation.

Changing the soil-carbon model at the same time would introduce an additional
scientific difference between the control and Great Green Wall experiments.

The soil-carbon configuration was therefore retained.

## TRIFFID framework versus vegetation competition

The TRIFFID framework and vegetation competition are related but distinct
controls.

### TRIFFID framework

The switch:

~~~text
l_triffid = TRUE
~~~

retains the TRIFFID vegetation and soil-carbon framework required by the
existing four-pool soil biogeochemistry configuration.

### Vegetation competition

The switch:

~~~text
l_veg_compete = TRUE
~~~

allows plant functional types to compete with each other and modify the
vegetation fractions.

The switch:

~~~text
l_veg_compete = FALSE
~~~

disables this competition.

The vegetation fractions are therefore not altered by PFT competition.

## Adopted configuration

The proposed fixed-vegetation configuration is:

~~~text
l_triffid = TRUE
l_veg_compete = FALSE
~~~

This configuration is intended to provide:

~~~text
TRIFFID framework:       retained
Four-pool soil carbon:   retained
Vegetation competition:  disabled
Vegetation fractions:    prescribed
~~~

The configuration solves the reconfiguration dependency while avoiding a
change to the parent UKESM1.1 soil-carbon model.

## Why only l_veg_compete is disabled

The project does not require removal of the complete TRIFFID framework.

The main scientific requirement is:

> Prevent vegetation competition from modifying prescribed tree, grass,
> shrub and bare-soil fractions.

The smallest relevant change is therefore:

~~~text
l_veg_compete = TRUE
~~~

to:

~~~text
l_veg_compete = FALSE
~~~

while restoring:

~~~text
l_triffid = TRUE
~~~

This minimises the number of differences between the parent workflow and the
fixed-vegetation control.

## Other vegetation options

The Rose interface contains additional TRIFFID and JULES vegetation options,
including settings such as:

~~~text
l_ht_compete
l_landuse
l_nitrogen
l_trait_phys
~~~

These settings were initially left unchanged.

The reason was to avoid making additional scientific changes before their
effects had been investigated.

### Height-based competition

The setting:

~~~text
l_ht_compete
~~~

controls the method used for vegetation competition.

However, the main competition switch is:

~~~text
l_veg_compete
~~~

When vegetation competition is disabled, the height-based competition method
should not alter the vegetation fractions through the competition process.

This behaviour should still be confirmed for the exact JULES version used by
the UKESM1.1 workflow.

### Land-use configuration

The setting:

~~~text
l_landuse
~~~

was not changed during the first fixed-vegetation test.

Land-use processes may affect vegetation or carbon pools separately from
natural PFT competition.

The interaction between prescribed GGW fractions and the land-use
configuration should be checked before production experiments.

### Nitrogen configuration

The setting:

~~~text
l_nitrogen
~~~

was retained.

Changing nitrogen limitation would introduce another major difference in the
land-carbon and vegetation response and is not required merely to disable PFT
competition.

### Trait-based physiology

The setting:

~~~text
l_trait_phys
~~~

was also retained.

The Great Green Wall experiment initially changes surface fractions rather
than the physiological parameterisation of each PFT.

## Surface fractions

The Great Green Wall perturbation should be applied to vegetation or surface
fractions rather than only to the dominant surface-type classification.

A JULES land grid cell may contain fractions of several surface types.

A simplified example is:

~~~text
Broadleaf tree: 0.20
C4 grass:       0.30
Shrub:          0.10
Bare soil:      0.40
Total:          1.00
~~~

A dominant-type map would show only the surface type with the largest
fraction.

The dominant-type map therefore does not contain enough information to
validate the full vegetation ancillary.

## Intended relationship between switches and fractions

The intended experiment logic is:

~~~text
l_triffid = TRUE
l_veg_compete = FALSE
prescribed vegetation fractions supplied through model input
~~~

The prescribed fractions may be supplied through:

- a vegetation-fraction ancillary;
- a reconfiguration input;
- a start dump;
- another UKESM or JULES initialisation mechanism.

The exact source used by the workflow must be confirmed before constructing
the GGW experiment.

## Ancillary and dump precedence

An important technical question is whether the vegetation fractions are read
from an ancillary or restored from the initial dump.

If the initial dump contains vegetation fractions and is configured to supply
them during reconfiguration, a newly generated ancillary may be ignored or
overwritten.

The workflow must therefore be checked to determine:

1. which file supplies the initial surface fractions;
2. whether the fractions are read from a dump;
3. whether reconfiguration replaces them using an ancillary;
4. whether optional configuration files override the main Rose setting;
5. whether the generated atmosphere start dump contains the intended values.

## Required source-file checks

The workflow source can be searched for relevant settings with commands such
as:

~~~bash
cd ~/roses/<workflow>

grep -RIn \
  -E 'l_triffid|l_veg_compete|soil_bgc_model' \
  app/um
~~~

Optional configuration files should also be searched:

~~~bash
grep -RIn \
  -E 'l_triffid|l_veg_compete|soil_bgc_model' \
  app/um/opt \
  2>/dev/null
~~~

The purpose is to confirm that a value set in the Rose interface is not later
overridden by an optional configuration.

## Updating an existing workflow run

A change to:

~~~text
l_triffid
l_veg_compete
~~~

is a namelist or runtime-configuration change.

It does not normally require rebuilding the UM executable.

After changing and saving the source workflow, an existing installed run can
be updated with:

~~~bash
cd ~/roses/<workflow>
cylc vr <workflow>/runX
~~~

The failed reconfiguration task can then be retriggered:

~~~bash
cylc trigger \
  <workflow>/runX//<cycle>/recon
~~~

This avoids rerunning successful source extraction and compilation tasks.

## Validation sequence

The fixed-vegetation configuration should be tested in stages.

### Stage 1: Rose configuration

Confirm:

~~~text
l_triffid = TRUE
l_veg_compete = FALSE
~~~

Check for configuration warnings or metadata errors.

### Stage 2: reconfiguration

Run the reconfiguration task.

Confirm that the previous error does not return:

~~~text
RothC and ECOSSE soil models need a veg model (TRIFFID).
~~~

### Stage 3: start-dump inspection

Inspect the reconfiguration output and verify that the surface fractions are
the expected prescribed values.

### Stage 4: short model integration

Run a short coupled integration.

Compare the initial and final vegetation fractions.

Confirm that vegetation competition has not modified the fractions.

### Stage 5: GGW ancillary test

Repeat the procedure using a modified Great Green Wall vegetation ancillary.

Confirm that only the intended grid cells and surface fractions have changed.

## Required vegetation-fraction checks

For every land grid cell:

~~~text
0 <= each surface fraction <= 1
~~~

The full set of surface fractions must satisfy:

~~~text
sum(all surface fractions) = 1
~~~

Additional checks must confirm that:

- ocean cells remain unchanged;
- inland-water fractions remain unchanged;
- land-ice fractions remain unchanged;
- protected urban or crop fractions are treated consistently;
- points outside the GGW mask remain unchanged;
- the reconfiguration does not restore the old fractions;
- surface fractions remain fixed during the model run.

## Control and GGW consistency

The control and Great Green Wall experiments should use the same settings:

~~~text
l_triffid = TRUE
l_veg_compete = FALSE
~~~

They should also use the same:

- soil biogeochemistry configuration;
- coupled-model executable;
- atmosphere and ocean decomposition;
- model start date;
- greenhouse-gas settings;
- UKCA and chemistry settings;
- cycling configuration;
- output configuration.

The intended primary difference is:

~~~text
CTRL:
Original prescribed vegetation fractions

GGW:
Modified prescribed vegetation fractions
~~~

This design supports a clearer attribution of simulated climate differences
to the Great Green Wall vegetation perturbation.

## Scientific limitation

Setting:

~~~text
l_veg_compete = FALSE
~~~

removes the adjustment of PFT fractions through vegetation competition.

This is useful for maintaining a prescribed GGW scenario, but it also removes
one form of vegetation-climate feedback.

The interpretation of the experiment should therefore be:

> Climate response to a prescribed and maintained Great Green Wall land-cover
> perturbation.

The experiment should not be described as a prediction of how the planted
vegetation would dynamically evolve under future climate conditions.

## Main lessons

1. Turning off TRIFFID completely is incompatible with the existing
   four-pool soil-carbon configuration.

2. The direct recon error identified the dependency and explicitly requested
   `l_triffid = TRUE`.

3. The later MPI abort messages were consequences of the invalid JULES
   configuration.

4. Changing to a single-pool soil-carbon model would introduce an additional
   scientific perturbation.

5. The minimum relevant fixed-vegetation change is to retain TRIFFID and
   disable vegetation competition.

6. The proposed configuration is:

~~~text
l_triffid = TRUE
l_veg_compete = FALSE
~~~

7. Other vegetation, land-use, nitrogen and physiology settings should not be
   changed without a specific scientific reason.

8. A vegetation ancillary must be validated after reconfiguration, not only
   before it is supplied to the model.

9. Prescribed fractions must remain between zero and one and sum to one.

10. CTRL and GGW should share the same vegetation-dynamics switches so that
    the prescribed fractions remain the main experimental difference.
