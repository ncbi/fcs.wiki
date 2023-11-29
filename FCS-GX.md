<base target="_blank">

# FCS-GX  
FCS-GX detects contamination from foreign organisms in genome sequences. This tool is one module within the NCBI Foreign Contamination Screening (FCS) program suite.

FCS-GX operates in five main steps:
1. Repeat and low-complexity sequence masking
1. Alignment to reference database using GX aligner
1. Alignment refinement with high-scoring taxa matches
1. Classifying sequences to assign taxonomic divisions
1. Generating contaminant cleaning actions

## Prerequisites 

1. FCS-GX is available as a **Docker** or **Singularity** image. Please ensure either Docker or Singularity is installed on your terminal. The current Singularity image is made using version 3.4.0.
1. Python 3.7 or higher.
1. 470 GB of disk space to save a local copy of the database files. 
1. A host with 512 GiB shared memory to hold the database and accessory files. Execution can utilize up to 48 CPU cores. A Google Cloud Platform (GCP) host such as n2-highmem-64 (64 vCPUs, 512 GB) is sufficient for execution. Not running on a large-RAM server will result in extremely long run times (as much as a 10000x difference in performance). 
1. A genome assembly in FASTA format.
1. The tax-id of the organism.  
  
**Note:** FCS-GX can be run in AWS or GCP. Please see [Amazon Web Services wiki](https://github.com/ncbi/fcs/wiki/Amazon-Web-Services) or [Google Cloud wiki](https://github.com/ncbi/fcs/wiki/Google-Cloud) to get started on creating a VM with Docker. Visit <a href="https://github.com/ncbi/fcs-gx" target="_blank">ncbi/fcs-gx repo</a> for source code.  

## Quickstart

This section contains step-by-step instructions on how to run FCS-GX.

### A. Retrieve the required files

1. From your terminal, retrieve the *fcs.py* runner script and an example FASTA file:   
    ```
    curl -LO https://github.com/ncbi/fcs/raw/main/dist/fcs.py
    curl -LO https://github.com/ncbi/fcs/raw/main/examples/fcsgx_test.fa.gz
    ```  
   
2. For **Singularity** users:  
   Retrieve this Singularity image file and set the environment variable to use the image with the runner:  
    ```
    curl https://ftp.ncbi.nlm.nih.gov/genomes/TOOLS/FCS/releases/latest/fcs-gx.sif -Lo fcs-gx.sif
    export FCS_DEFAULT_IMAGE=fcs-gx.sif
    ```  
    To see the version of your Singularity image, you can run:  
    ```
    singularity inspect fcs-gx.sif  
    ```  
    
    **Docker** is the default image, and will be automatically downloaded and used by the runner script. 

### B. Download the database 
   There are two types of databases for GX. The first one is a small 'test-only' database for testing purposes, and the second one is the complete 'all' database. When running FCS-GX for the first time, make sure to test your workflow using the 'test-only' db before running it on the 'all' db. Make sure the two types of db do not end up in the same folder.

  #### For Cloud users:  

   s5cmd is a very fast downloading tool for S3 objects. The GX database is available as S3 objects in the us-east-1 region. It takes approximately five minutes to download the entire GX database using this tool in a cloud VM (e.g., n2d-highmem-64 in us-central1-a, or r6i.24xlarge in us-east-2). A copy of the GX-database is hosted on Amazon Web Services (AWS) under the Open Data Sponsorship Program ([ODP](https://aws.amazon.com/opendata/open-data-sponsorship-program/)) with support from NIH’s Science and Technology Research Infrastructure for Discovery, Experimentation, and Sustainability ([STRIDES](https://datascience.nih.gov/strides)) initiative. For more information, please refer to the [Registry of Open Data on AWS](https://registry.opendata.aws/ncbi-fcs-gx/). To download the GX database, do the following: 
   
   1. Download and install s5cmd:  
      ```
      curl -LO https://github.com/peak/s5cmd/releases/download/v2.0.0/s5cmd_2.0.0_Linux-64bit.tar.gz
      tar -xvf s5cmd_2.0.0_Linux-64bit.tar.gz
      ./s5cmd
      ```

   1. Create space in tmpfs for the database files:  
      ```
      sudo mkdir /my_tmpfs
      sudo mount -t tmpfs tmpfs /my_tmpfs -o size=470G
      ```
   
   1. Copy the GX test database from the S3 bucket to tmpfs:  
      ```
      ./s5cmd  --no-sign-request cp  --part-size 50  --concurrency 50 s3://ncbi-fcs-gx/gxdb/test-only/test-only.* /my_tmpfs/test-only/
      ```    
     
   1. Copy the complete GX database from S3 to tmpfs:
      ```
      ./s5cmd  --no-sign-request cp  --part-size 50  --concurrency 50 s3://ncbi-fcs-gx/gxdb/latest/all.* /my_tmpfs/gxdb/
      ```

#### For non-cloud users:       
1. Run the following command to download the 'test-only' db:   
   *fcs.py* will create the necessary directory under the LOCAL_DB path.   
   ```  
   SOURCE_DB_MANIFEST="https://ftp.ncbi.nlm.nih.gov/genomes/TOOLS/FCS/database/test-only/test-only.manifest"
   LOCAL_DB="/path/to/db/folder"
   python3 fcs.py db get --mft "$SOURCE_DB_MANIFEST" --dir "$LOCAL_DB/test-only" 
   ```  
        
2. Run the following command to download the 'all' db. Make sure the directory name is different for 'all' and 'test-only':  
   
   ```  
   SOURCE_DB_MANIFEST="https://ftp.ncbi.nlm.nih.gov/genomes/TOOLS/FCS/database/latest/all.manifest"
   LOCAL_DB="/path/to/db/folder"
   python3 fcs.py db get --mft "$SOURCE_DB_MANIFEST" --dir "$LOCAL_DB/gxdb" 
   ```  
   
   **Note:** You have two options from where you can download the database using *fcs.py*. First is the NCBI FTP links used in the examples above. Second one is the public S3 bucket. To use the S3 bucket, set SOURCE_DB_MANIFEST as the following:
   - For 'test-only' db:  
   
     ```SOURCE_DB_MANIFEST="https://ncbi-fcs-gx.s3.amazonaws.com/gxdb/test-only/test-only.manifest" ```  
     
   - For ''all' db:  
     
     ```SOURCE_DB_MANIFEST="https://ncbi-fcs-gx.s3.amazonaws.com/gxdb/latest/all.manifest"```  
   
   
        
3. You may check if the 'all' database is downloaded successfully to $LOCAL_DB:
   ```
   ls "$LOCAL_DB/gxdb"

    all.README.txt
    all.assemblies.tsv
    all.blast_div.tsv.gz
    all.gxi
    all.gxs
    all.manifest
    all.meta.jsonl
    all.seq_info.tsv.gz
    all.taxa.tsv
   ``` 

 4. Caching the database
 
    FCS-GX requires the database to be available in RAM. If you do not have access to a tmpfs- or ramfs-backed filesystem, you can skip this (Caching the database) step. FCS-GX will still require a high-memory server, but will compensate by memory-mapping the database at the beginning of the run and thereby caching it to memory on the go. While it may take a little extra time, it won't require sudo permissions.
    
    If you do have access to a tmpfs- or ramfs-backed filesystem, e.g., /dev/shm, you can copy the downloaded databases to RAM to ensure it is available in successive runs on the same server. You can use the 'db get' command to copy files locally between disk and RAM. To do this, create a space in tmpfs: 
    ```
     sudo mkdir /my_tmpfs
     sudo mount -t tmpfs tmpfs /my_tmpfs -o size=470G
    ```  
    Next, run the following command to cache the 'test-only' db:  
    ```
     python3 fcs.py db get --mft "$LOCAL_DB/test-only/test-only.manifest" --dir /my_tmpfs/test-only
    ```  
    Run following command to cache the 'all' db:  
    ```
     python3 fcs.py db get --mft "$LOCAL_DB/gxdb/all.manifest" --dir /my_tmpfs/gxdb
    ```  

### C. Check the integrity of the database
    
Before running FCS-GX, it is a good idea to check the integrity of the database, or if the source db has changed.  
    
Run the following to check if there are any differences between the source 'all' db and the downloaded 'all' db: 
```
python3 fcs.py db check --mft "$SOURCE_DB_MANIFEST" --dir "$LOCAL_DB/gxdb"
```  
   
You can also check if there are any differences between the downloaded 'all' db and the cached 'all' db:  
```  
python3 fcs.py db check --mft "$LOCAL_DB/gxdb/all.manifest" --dir /my_tmpfs/gxdb
``` 
   
If you see differences in the files, you can run 'db get' with the same parameters for --mft and --dir as above. This will import the files that are different.  


### D. Screen the genome 
1. Screen the genome using FCS-GX:  

     - Assign the path to the db folder to GXDB_LOC.  
     
       If you are using the db stored on local disk:  
       
       ```GXDB_LOC=/path/to/db/folder```  
       
       Or, if you are using the db stored in RAM:  
       
       ```GXDB_LOC=/my_tmpfs```  
       
     - Verify functionality by using the small 'test-only' database:   
       ```
       python3 ./fcs.py screen genome --fasta ./fcsgx_test.fa.gz --out-dir ./gx_out/ --gx-db "$GXDB_LOC/test-only"  --tax-id 6973 
       ```
       
     - To see all the options for 'screen genome' command:  
       ```
       python3 ./fcs.py screen genome --help
       ```

     - For normal runs, use the complete 'all' database:
       ```
       python3 ./fcs.py screen genome --fasta ./fcsgx_test.fa.gz --out-dir ./gx_out/ --gx-db "$GXDB_LOC/gxdb" --tax-id 6973 
       ```
       
       
2. Inspect the final GX report files:  
   ```
   head -n 5 gx_out/fcsgx_test.fa.6973.taxonomy.rpt
   head gx_out/fcsgx_test.fa.6973.fcs_gx_report.txt
   ```  
   The output format should match the example output found in the GitHub repository:  
   [https://github.com/ncbi/fcs/raw/main/examples/fcsgx_test.fa.6973.taxonomy.rpt](https://github.com/ncbi/fcs/raw/main/examples/fcsgx_test.fa.6973.taxonomy.rpt)  
   and  
   [https://github.com/ncbi/fcs/raw/main/examples/fcsgx_test.fa.6973.fcs_gx_report.txt](https://github.com/ncbi/fcs/raw/main/examples/fcsgx_test.fa.6973.fcs_gx_report.txt)  
   **Note:** Minor differences in output content are expected with code and database changes.  


### E. Remove the contaminant sequences  

Once you have generated the action report file, examined it, and are ready to remove or mask the contaminant sequences and regions, you may perform the following command:    
   ```
   zcat fcsgx_test.fa.gz | python3 ./fcs.py clean genome --action-report ./gx_out/fcsgx_test.fa.6973.fcs_gx_report.txt --output clean.fasta --contam-fasta-out contam.fasta
   ```      
The "EXCLUDEs" (whole sequences) and "TRIMs" (beginning or end sequence ranges) will be removed, while the "FIXes" (internal ranges) will be masked in the output file *clean.fasta*. The "EXCLUDEs" are saved in a different file *contam.fasta*.  

If you wish to split a sequence into multiple sequences instead of masking it, you can edit the "FIX" action to "SPLIT" in the action report file and carry out the above command. 



## Usage Examples 

You can run FCS-GX on an assembly by providing the FASTA file and a taxonomic identifier (tax-id). The appropriate tax-id for an organism can be retrieved from the [NCBI Taxonomy website](https://www.ncbi.nlm.nih.gov/taxonomy).  

```
curl -LO https://ftp.ncbi.nlm.nih.gov/genomes/all/GCA/000/006/565/GCA_000006565.2_TGA4/GCA_000006565.2_TGA4_genomic.fna.gz  
python3 ./fcs.py screen genome --fasta ./GCA_000006565.2_TGA4_genomic.fna.gz --out-dir ./gx_out/ --gx-db "$LOCAL_DB/gxdb"  --tax-id 508771  
```


A successful FCS-GX run will print the parameters of the run, sequence masking progress, and a contamination summary report:
```
--------------------------------------------------------------------

tax-id    : 508771
fasta     : /sample-volume/GCA_000006565.2_TGA4_genomic.fna.gz
size      : 19.56 MiB
split-fa  : True
BLAST-div : apicomplexans
gx-div    : prst:alveolates
w/same-tax: True
bin-dir   : /app/bin
gx-db     : /app/db/gxdb/gxdb/all.gxi
gx-ver    : Mar 10 2023 15:34:33; git:v0.4.0-3-g8096f62
output    : /output-volume//GCA_000006565.2_TGA4_genomic.fna.508771.taxonomy.rpt

--------------------------------------------------------------------

Collecting masking statistics...
Collected masking stats:  0.0656724 Gbp; 2.32974s; 28.1887 Mbp/s. Baseline: 1.13296

63.2MiB 0:00:19 [3.21MiB/s] [3.21MiB/s] [======================================================================================================================] 101%            
Processed 2511 queries, 65.5212Mbp in 9.53045s. (6.87494Mbp/s); num-jobs:653
Asserted div               : prst:alveolates
Inferred primary-divs      : ['prst:alveolates']
Corrected primary-divs     : ['prst:alveolates']
Putative contaminant divs  : ['anml:primates', 'anml:nematodes']
Aggregate coverage         : 100%
Minimum contam. coverage   : 20%

--------------------------------------------------------------------

fcs_gx_report.txt contamination summary:
----------------------------------------
                                seqs      bases
                               ----- ----------
TOTAL                            321     226690
-----                          ----- ----------
anml:primates                    282     169672
anml:nematodes                    34      55025
virs:eukaryotic viruses            3        819
anml:rodents                       1        639
fung:basidiomycetes                1        535

--------------------------------------------------------------------

fcs_gx_report.txt action summary:
---------------------------------
                                seqs      bases
                               ----- ----------
TOTAL                            321     226690
-----                          ----- ----------
EXCLUDE                          321     226690

--------------------------------------------------------------------  
```
The output directory will contain the following files:  

* *< base>.taxonomy.rpt*  
* *< base>.fcs_gx_report.txt*

Please review the *< base>.fcs_gx_report.txt* output first. For more details on the *< base>.taxonomy.rpt*, please review the [Taxonomy Report Output](https://github.com/ncbi/fcs/wiki/FCS-GX-taxonomy-report) documentation.  



## Environment Variables 

You can utilize environment variables to control some of the features in FCS-GX.
- GX_NUM_CORES controls the number of CPU cores.
- GX_ALIGN_EXCLUDE_TAXA excludes alignment to particular tax-ids. Multiple tax-ids may be provided as a comma-separated list. (**Note:** this only works for the exact tax-ids explicitly in the GX database. For instance, setting this variable to 33208 will not exclude all metazoan hits.)
- GX_EXTRA_CONTAM_DIVS identifies additional contaminants for a given gx-division when screening a metagenome. Multiple gx-divisions may be provided as a comma-separated list.   

For example, to run a genome with an 8-core CPU and excluding alignments to Toxoplasma gondii, use the following:   
```
cat env.txt
GX_NUM_CORES=8
GX_ALIGN_EXCLUDE_TAXA=5811

python3 ./fcs.py --env-file env.txt screen genome --fasta ./GCA_000006565.2_TGA4_genomic.fna.gz --out-dir ./gx_out/ --gx-db "$LOCAL_DB/gxdb" --tax-id 508771 --generate-logfile T
```

To run a metagenome to identify additional contaminants from "anml:insect" division, use the following:
```
cat env.txt
GX_EXTRA_CONTAM_DIVS="anml:insects"

python3 ./fcs.py --env-file env.txt screen genome --fasta ../GCA_022076465.1_ASM2207646v1_genomic.fna.gz --tax-id=1163772 --out-dir ./gx_out/ --gx-db "$LOCAL_DB/gxdb" --generate-logfile T
```

## Outputs 
This section discusses the FCS-GX report output, several output examples, and how to interpret these outputs. 

### FCS-GX Report Output 

A final report of recommended actions from FCS-GX is provided in the file *< basename of fasta file>.< tax-id provided>.fcs_gx_report.txt*. 

The following table illustrates column numbers (first column) with corresponding column headers (second column): 

```
1:      seq_id        KE138932.1 
2:      start_pos     1 
3:      end_pos       3819 
4:      seq_len       3819 
5:      action        EXCLUDE 
6:      div           anml:nematodes 
7:      agg_cont_cov  100 
8:      top_tax_name  Brugia malayi 
```

* Column 1: A seq-id (sequence ID) for a whole sequence, as found in the input FASTA. 
* Columns 2 and 3: Start and end coordinates for the identified contamination. If only a portion of the sequence is identified as contaminant, these values indicate the range that should be removed.  
* Column 4: Length of the entire sequence in Column 1. Only a portion may be identified as contaminant, according to the *start_pos* and *end_pos* columns. 
* Column 5: The recommended action. Action values are as follows: 
   * **EXCLUDE**: Remove the entire sequence. 
   * **TRIM**: Remove the sequence at the beginning or end of the sequence. GenBank generally requires that sequences do not start or end with Ns, so the recommended course of action is to trim off contaminant sequences. 
   * **FIX**: If a contaminant range is found in the middle of a sequence, it should either be hardmasked (converted to Ns) or split into two new sequences if it suggests misassembly. 
   * **REVIEW**: Additional sequences that may be contaminants but with lower signal. In many cases, these should also be treated as contaminant and dropped. The indicated range may be whole or part (i.e. treat as EXCLUDE, FIX, or TRIM).  
   * **REVIEW_RARE**: This category reports prokaryote assemblies contaminated with sequences from other prokaryotes if the total sequence length is under 1% of the genome length. Our analyses indicate that most of this is real contamination, but reporting prokaryote-in-prokaryote contamination is a new feature for GenBank submission and we are therefore phasing in the reporting of such issues. You may adjust the total sequence length threshold by setting an environment variable ```GX_ACTION_REPORT_PA_SAME_KINGDOM_THRESHOLD=<some number>``` in the env.txt file explained in the Environment Variables section above. 
* Column 6: The taxonomic division assigned to the contaminant sequence by FCS-GX. 
* Column 7: The percentage alignment coverage for the contaminant in the range indicated by the *start_pos* and *end_pos* columns. If the range is composed of multiple contigs separated by gaps, these gaps are ignored for computing coverage. Low coverage values often indicate contamination with novel organisms (e.g., novel genera of bacteria). FCS-GX is tuned for high specificity, even in cases of low reported coverage values. See [Known Issues](https://github.com/ncbi/fcs/wiki/FCS-GX#known-issues) for more details.
* Column 8: The taxonomic name of the top contaminant organism identified by FCS-GX; the actual contaminant may be from a related species.

### Example Outputs 
The output below demonstrates some examples from the *fcs_gx_report.txt* output: 
 
```
#seq_id      start_pos   end_pos   seq_len  action    div               agg_cont_cov   top_tax_name 

DS028646.1   1           43771     43771    EXCLUDE   prok|firmicutes   97             Paenibacillus yonginensis 

DS028170.1   1           5917      932874   TRIM      prok|firmicutes   17             Paenibacillus yonginensis 

DS028172.1   288312      304838    924226   FIX       prok|firmicutes   16             Paenibacillus physcomitrellae 
```

### Interpreting Outputs 

The following steps will help you parse/interpret the *fcs_gx_report.txt* output:  
  
  Retrieve accessions marked as EXCLUDE:   
  ```
  grep -w EXCLUDE GCA_000222875.2.fcs_gx_report.txt
  ```

  Retrieve the total number of accessions marked as EXCLUDE:   
  ```
  grep -w EXCLUDE GCA_000222875.2.fcs_gx_report.txt | cut -f 1 | sort -u | wc -l
  ```

  Retrieve the total number of base pairs marked as EXCLUDE:   
  ```
  grep -w EXCLUDE GCA_000222875.2.fcs_gx_report.txt | awk '{sum+=$3-$2+1}END{print sum}'
  ```

  You can also replace "EXCLUDE" in the above commands with "FIX," "REVIEW," or "TRIM" to get corresponding values for these actions, respectively.  



## Useful GX subcommands
1. Retrieve sequences from the database:  
    The sequences used to build the GX database are listed in the file *all.seq_info.tsv.gz* within the gxdb folder. From there, you can select the sequences of your choice, and then generate the FASTA files using the following GX subcommand.  
    - For Docker:  
    ```docker run --rm -it -v $PWD:/host -v /$LOCAL_DB/gxdb/:/db ncbi/fcs-gx gx get-fasta --input=/host/3col.txt --output=/host/3col_fa.out```  
    - For Singularity:  
    ```singularity exec  --bind /$LOCAL_DB/gxdb/:/db --bind $PWD:/host fcs-gx.sif gx get-fasta --gx-db=/db/all.gxi --input=/host/3col.txt --output=/host/3col_fa.out```
 
    The input is a tab delimited 3 column file in the following format, along with the header:
    ```
    cat 3col.txt 
    ##[["GX locs",1,1]]
    NC_060925.1     .       .
    ```

    To get the FASTA for a specific set of coordinates, format your input file with the start and end coordinates in the second and third columns, respectively:
    ```
    ##[["GX locs",1,1]]
    NC_060925.1     1       200
    ```   

## Technical Information 

*fcs.py* is a Python script that runs Docker images wrapping C++ and Python executables. The GX aligner is one such wrapped C++ binary that is used to process the query genome over multiple passes. The query is searched for repeats (for eukaryote genomes) and aligned to the broad genomic database. The results are filtered and further processed using taxonomic information. The resulting output is then classified for contaminants using a Python script.  
  
### Method 
  
The GX cross-species aligner constructs initial alignments based on hashed k-mer (h-mer) matches where k-mers are modified to allow matches on similar sequences as you would expect to find between related species. The h-mer matches are extended through several rounds of refinement into cross-species alignments, and filtered and grouped by taxonomy. For each sequence, GX reports alignment information (coverage, GX score) for up to four species (identified by NCBI tax-ids), reporting a maximum of two species from the same division. Divisions are derived from NCBI BLAST divisions, with some aggregation (e.g., diptera→insect). FCS-GX then processes the alignment results to identify if they appear to originate from the division of the declared organism (primary-div), are likely contaminants, or fall into other categories.  
  
The h-mers start with 56-mers and are modified to drop every third base (similar to the process for the discontiguous megablast); collapse purines (A and G) and pyrimidines (C and T) since transition-type changes are more biologically common than transversions; and use a minword approach to make the h-mers orientation-independent. The result is a 38-bit h-mer that is more likely to provide a cross-species match than a traditional 19 base k-mer. The h-mers for the screening database are generated with a 20 bp stride for eukaryotes and 10 bp for prokaryotes. The h-mers are mapped back to the original database sequences allowing for the construction and refinement of alignments between the query sequences and their hits in the screening database.  
  
GX includes additional logic to identify simple repeats with either short or long periodicity, as well as high-copy sequences like transposons, both of which can generate false positives. Alignments are seeded with the query-genome sequence, excluding low-complexity repeats and transposons.  
  
FCS-GX screens against a large database of genomic sequences. Whole genome shotgun (WGS) genomes are included, but sequences shorter than 10 kb for eukaryotes or 1 kb for prokaryotes are omitted, as are certain sequences determined to be contaminants. Ideally, the screening database will be sufficiently large and diverse such that all sequences will generate a hit to either their expected division or a contaminant division. In reality, this is impossible to achieve and certain organisms from poorly represented parts of the taxonomic tree are difficult to identify (e.g., crustaceans and microsporidians). The alignment approach favors hits in coding regions and can align as low as 65-75% identity, which is needed for identifying contamination from novel species of bacteria, fungi, and other common contaminants.  
  
### FCS-GX Database 
  
The FCS-GX database is built from the following:
1. representative RefSeq prokaryotes
1. representative RefSeq eukaryotes, excluding some closely related assemblies in well represented divisions based on a Jaccard distance approach 
1. RefSeq viruses
1. RefSeq plasmids
1. additional GenBank fungi, nematodes, protists, algae, and bacteria (MAGs)


### Known Issues 

We are continually reviewing and enhancing our code and database to optimize performance, accuracy, and user experience. However, users may occassionally experience the following known issues:

1. FCS-GX may occassionally produce false positive hits, or fail to report some true positive hits. This can be attributed to several reasons, including:  
    * The presence of contaminants in the FCS-GX database  
    * A low representation of certain organisms in the database (e.g., sponges)
    * Novel contaminants that differ substantially from any known sequence included in the FCS-GX database
    * Repetitive sequences can sometimes cause false positives   
    * Recent cases of Horizontal Gene Transfer (HGT) 
    * Highly conserved sequences like rDNA or mtDNA that are also prone to being contaminants in the FCS-GX database
2. For running on on-prem machines, database downloads from the NCBI FTP site can take from 40 minutes up to several hours depending on bandwidth. Another option for on-prem machines is to download from the S3 bucket. For running in the cloud, downloading from S3 using 's5cmd' is a lot faster. 
3. Some sequences reported in the final report as "EXCLUDE," "FIX," or "TRIM" may be more complex mixtures of primary and contaminant sequences. Longer sequences (e.g., over 50 kb) that are reported as low coverage (e.g., below 20%) may warrant additional review. Checking the details for those sequence(s) in the taxonomy.rpt file can be useful.


