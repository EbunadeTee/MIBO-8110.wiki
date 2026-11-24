1. Log into your HPC account and navigate to your cloned repository. Create your project configuration: 
``cd plant-microbiome-capstone-suite/projects/barley``
``cp config/project.env.example config/project.env``
Review config/project.env
``nano config/project.env``

2. Load required modules and review reference database.
`nano references/00_Fetch_Reference_Databases.sh`
#Replace lines 44-46 with
#Locate the project root from the directory where sbatch was submitted.
: "${SLURM_SUBMIT_DIR:?Submit this script from the barley project directory}"

#Load shared pipeline functions.
source "${SLURM_SUBMIT_DIR}/pipeline_raw_reads_to_counts/lib/common.sh"
#Submit batch script
`sbatch references/00_Fetch_Reference_Databases.sh`
#To view Job status
`sacct -u $USER --starttime today --format=JobID,JobName,State,ExitCode`
#To view database
`ls -lh references/*.qza`
The expected files are 
silva-138-99-seqs.qza
silva-138-99-tax.qza
unite-04.02.2020-seqs.qza
unite-04.02.2020-tax.qza

3. Fetch and verify raw reads
`cd pipeline_raw_reads_to_counts`
`sbatch 1_Fetch_And_Verify_Raw_Reads.sh`
Inspect the generated manifest
`cd ..`
`ls -lh data/`
There should be 
ena_run_report.tsv
run_manifest.tsv
`column -t -s $'\t' data/run_manifest.tsv | head -20`

4. Quality Control; Fast QC diagnosis
`module load QIIME2/2025.4-amplicon
module load FastQC/0.12.1-Java-11
module load MultiQC/1.28-foss-2024a
`