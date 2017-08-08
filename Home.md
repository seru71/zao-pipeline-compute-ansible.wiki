Welcome to the ngs-compute-ansible wiki!

## Folder structure 

On the compute machine following directories are created and used by ansible playbook and the ngs data analysis environment:

 - `/ngs` - all results, reference data, and tools related to the data analysis
 - `/ngs/prod` - production part of the above
 - `/ngs/software` - this is where the software is built and installed
 - `/ngs/software/src` - sources for building tools (done in ansible tasks). Can be cleared after the environment is built.
 - `/ngs/software/apps` - executables used by the analysis pipeline
 - `/ngs/software/modules` - module files for LMOD. Currently not used.
 - `/ngs/prod/scratch` - work directory where temporary results are kept while the pipeline is running. Regular cleaning of the content is needed; backups can be dropped; frequent reads and writes should be expected
 - `/ngs/prod/archive` - this is where all the raw FASTQ files and final results are stored. Needs a backup; infrequent reads and writes.
 - `/ngs/test` - test data, tools, results


`/mnt/data` - this is where raw data, organized in runfolders, is placed by a MiSeq instrument
