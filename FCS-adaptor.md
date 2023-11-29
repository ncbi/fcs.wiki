# FCS-adaptor
FCS-adaptor detects adaptor and vector contamination in genome sequences. This tool is one module within the NCBI Foreign Contamination Screening (FCS) program suite.

FCS-adaptor operates in two main steps:
1. BLAST alignment to reference database 
1. Generate contaminant cleaning actions

## Prerequisites
1. FCS-adaptor is available as a **Docker** or **Singularity** image. Please ensure either Docker or Singularity is installed on your computer. 
1. If you are running FCS-adaptor on the Google Cloud Platform (GCP), a Cloud Shell or any general-purpose host such as e2-standard-2 (2 vCPUs, 4 GB) should be sufficient for execution.
1. A genome assembly in FASTA format.

## Quickstart

1. Log into your terminal and ensure Docker or Singularity is installed.

1. Create a working directory such as the following:
   ```
   mkdir fcsadaptor
   cd fcsadaptor
   ```
1. Get a copy of the run script:
   ```
   curl -LO https://github.com/ncbi/fcs/raw/main/dist/run_fcsadaptor.sh
   ```
1. Change the permissions of *_run_fcsadaptor.sh_*:
    ```
    chmod 755 run_fcsadaptor.sh
    ```
1. Create input and output directories:
    ```
    mkdir inputdir outputdir
    ```
1. Place your FASTA file inside the *_inputdir_* directory. You may also use this example FASTA file:
   ```
   curl https://github.com/ncbi/fcs/raw/main/examples/fcsadaptor_prok_test.fa.gz -Lo ./inputdir/fcsadaptor_prok_test.fa.gz
   ```

1. From the *_fcsadaptor_* directory, run the following command. Use either `--prok` or `--euk` depending on the input sequence organism domain.
   - For **Docker**  
   ```
   ./run_fcsadaptor.sh --fasta-input ./inputdir/fcsadaptor_prok_test.fa.gz --output-dir ./outputdir --prok
   ```
   - For **Singularity**  
     - First _curl_ the **sif** image.
      ```
      curl https://ftp.ncbi.nlm.nih.gov/genomes/TOOLS/FCS/releases/latest/fcs-adaptor.sif -Lo fcs-adaptor.sif
      ```
     - Then run fcs-adaptor.
      ```
      ./run_fcsadaptor.sh --fasta-input ./inputdir/fcsadaptor_prok_test.fa.gz --output-dir ./outputdir --prok --container-engine singularity --image fcs-adaptor.sif
      ```

1. Look inside *_outputdir_* for the output of the adaptor screen.


## Output
After the program has successfully run, you will see the following files in the *_outputdir_*:
```
av_screen.log
cleaned_sequences/fcsadaptor_prok_test.fa.gz
combined.calls.jsonl
fcs.log
fcs_adaptor_report.txt
logs.jsonl
pipeline_args.yaml
skipped_trims.jsonl
validate_fasta.txt
```
The output calls are placed in *_fcs_adaptor_report.txt_* (tab delimited) and *_combined.calls.jsonl_* (JSON formatted). The cleaned FASTA file is in *_cleaned_sequences/fcsadaptor_prok_test.fa.gz_* (or the same name of your input FASTA in the *cleaned_sequences* directory).  
**Note:** Currently, if your input file was a compressed FASTA file, the output sequence file will have the same exact name, but the file will be uncompressed. We are working to fix this.  

The *_fcs_adaptor_report.txt_* lists the following:
* accessions of sequences with adaptor hits
* lengths of these sequences
* action required (“TRIM” or “EXCLUDE”)
* ranges of sequences detected as adaptor sequences
* adaptor source type


See the script below for an example of the output:
```
#accession              length  action          range           name
CAJDEL010000529.1       56      ACTION_EXCLUDE                  CONTAMINATION_SOURCE_TYPE_ADAPTOR:NGB00731.1:Illumina Nextera PCR primer i5 index N505 (Oligonucleotide sequence copyright 2007-2012 Illumina, Inc. All rights reserved.)

CAJDEL010000001.1       449092  ACTION_TRIM     288380..288430  CONTAMINATION_SOURCE_TYPE_ADAPTOR:NGB00731.1:Illumina Nextera PCR primer i5 index N505 (Oligonucleotide sequence copyright 2007-2012 Illumina, Inc. All rights reserved.)
```


## Example Run
See the script below for an example of the program run:
```
$ ./run_fcsadaptor.sh --fasta-input ./inputdir/fcsadaptor_prok_test.fa.gz --output-dir outputdir --prok
...
[step all_cleaned_fasta] start
[step all_cleaned_fasta] completed success
[workflow ] completed success
Output will be placed in: /output-volume
Executing vecscreen
run_av_screen_x
run_av_screen_x
$
```
The output from this example (*_fcs_adaptor_report.txt_*) should match this file: \
https://github.com/ncbi/fcs/raw/main/examples/fcsadaptor_prok_test_output.txt


## Rules for Action Assignment
*  If adaptors are found at the beginning or end of the sequence, the matching span is reported as "ACTION_TRIM," and is removed in the new validated sequence output.
*  If adaptors are found within 100 bp of either end of the sequence, the span to trim is extended to the end of the contig. If additional adaptors are found within 100 bp of the proposed trim range, then the trim span is transitively extended to cover the additional hits. These spans are reported as "ACTION_TRIM," and are removed in the new validated sequence output.
*  If adaptors are found at greater than 100 bp from either end of the sequence, the matching span is reported as “ACTION_TRIM,” but the internal span is not removed in the new validated sequence output.
*  If adaptors are found at greater than 100 bp from either end of the sequence but 50 bp or less from each other, the spans are joined and reported as “ACTION_TRIM,” but the internal span is not removed in the new validated sequence output.
*  If more than 75% of the sequence matches the adaptors, the whole sequence is reported as “ACTION_EXCLUDE,” and is removed.
*  If less than 200 bp of the sequence remains unmatched to the adaptors, the whole sequence is reported as “ACTION_EXCLUDE,” and is removed.


## Remove the Contaminant Sequences  

The *cleaned_sequences/fcsadaptor_prok_test.fa.gz* contains the cleaned FASTA where whole contaminant sequences ("ACTION_EXCLUDE"), or adaptors from either ends of sequences are removed. Alternatively, you may also clean the original input FASTA using the following command:
   ```
   zcat ./inputdir/fcsadaptor_prok_test.fa.gz | python3 ./fcs.py clean genome --action-report ./outputdir/fcs_adaptor_report.txt --output clean.fasta --contam-fasta-out contam.fasta
   ```      
The "ACTION_EXCLUDEs" and "ACTION_TRIMs" from the sequence ends will be removed while the "ACTION_TRIMs" from within the sequence will be split into multiple sequences in the output file *clean.fasta*. The "ACTION_EXCLUDEs" are saved in a different file *contam.fasta*.   

If you wish to mask the adaptor hit sites instead of splitting a sequence into multiple sequences, you can edit the "ACTION_TRIM" to "FIX" in the adaptor report file and carry out the above command. 

## Known Issues and Future Improvements
We are continually reviewing and enhancing our code and database to optimize performance, accuracy, and user experience. Here are some of our future improvements, and some known issues that users may occassionally experience:

1. We will add an option to mask or split FASTA based on internal adaptors.

1. There may be a positive FCS-adaptor hit that does not represent true contamination. Matches may occur when there is a related biological element between the query sequence and a database sequence. See [here](https://www.ncbi.nlm.nih.gov/tools/vecscreen/interpretation/#Exceptions) for exceptions that can cause false positive FCS-adaptor results. 

1. The adaptor or vector sequence used in your experiment might not be in the FCS-adaptor reference database. In addition, FCS-adaptor does not currently support the identification of barcode sequences used in multiplexing kits. Send suggestions for sequences to include in adaptor screening to **refseq-support@nlm.nih.gov**
