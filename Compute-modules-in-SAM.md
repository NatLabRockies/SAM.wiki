Compute modules in SSC are a structure that contain complete functions calculating large sections of a model in SAM. 

Please see [SSC Compute Modules](https://github.com/NREL/ssc/wiki/SSC-Compute-Modules) for background and instruction on how to create a new compute module in SSC.

After a new compute module is created and set up in SSC, getting the compute module to be accessible via the SAM GUI or PySAM requires further steps. In SAM, a compute module is run within a "Configuration", which are defined in the [startup.lk](https://github.com/NREL/SAM/blob/4edc300fa48f61797ac30074819594b087790524/deploy/runtime/startup.lk#L13) script. The `addconfig` function creates a new configuration, the name of which is called the "config name" in this document.

### Adding a new compute module to SAM 

1. Setup the configuration in the startup.lk script: UI pages. Setup the defaults.

2. Add a Module description to [builder_PySAM.cpp::module_doc](https://github.com/NREL/SAM/blob/4edc300fa48f61797ac30074819594b087790524/api/api_autogen/builder_PySAM.cpp#L36)

    The compute module name needs to be reformatted by removing "cmod", removing underscores and capitalizing each letter that followed an underscore: "cmod_xx_yy" becomes "XxYy".
    The description should provide a high level way of distinguishing this compute module.

3. Identify the config name with the compute module in [data_structures.h::config_to_cmod_name](https://github.com/NREL/SAM/blob/4edc300fa48f61797ac30074819594b087790524/api/api_autogen/data_structures.h#L159)

    The first entry is the config name with the spaces removed, and the second entry is the reformatted compute module name from step one (e.g. XxYy).

4. Build sam_api with export_config. First refresh the CMake build if this is not automated. The `export_config` project needs to be run first, and will generate the SAM_api and PySAM files for the new configuration. You will notice new files in the `sam/api/include`, `sam/api/modules` and if you have provided Default files for the configuration, `sam/api/api_autogen/library/defaults`. There will also be new files in `pysam/docs`, `pysam/modules`, and `pysam/stubs`.

4. Update table in PySAM's [docs/Models.rst](https://github.com/NREL/pysam/blob/master/docs/Models.rst) to add the new compute module into table of contents of models.

5. Update table in PySAM's [docs/Configs.rst](https://github.com/NREL/pysam/blob/master/docs/Configs.rst) to describe the new SAM Configuration. For each configuration's financial model pairing, create a new row with the configuration type, a description, and a link to the documentation pages of the compute modules that comprise it.

6. Add an Example or a Test to PySAM