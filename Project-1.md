## Analysis of data from [Cartography of opportunistic pathogens and antibiotic resistance genes in a tertiary hospital environment](https://www.nature.com/articles/s41591-020-0894-4/email/correspondent/c1/)

### Step 0: Set up a work directory

You will need to log into your newly created VM by clicking the 'SSH' link.

```
cd
mkdir project1
cd project1
```

### Step 1: Get the data

We've done this task for you because it is complex, time consuming, and illustrates a problem with the way data is included from many papers today. Little thought is given to how the data can be accessed even when it is "publicly available".  To get the dataset to do further analysis, here's what we did [[Project 1: Get IDs]]. You will just copy the processed list of accessions into a work directory

```
cd ~/project1
mkdir step1
cd step1
    gsutil cp gs://pathogen-workshop/project1/step1/singapore_samples_srafull.txt .
```

### Step 2: Assemble isolates using SKESA

We've used [SKESA](https://github.com/ncbi/skesa) to assemble the isolates because it is a fast and high-accuracy assembler. You could use another, more thorough assembler such as SPAdes to gain some additional sequence, but at the cost of some expense and accuracy.

We're going to set you up to do an assembly in parallel using [dsub](https://github.com/DataBiosphere/dsub). In the interests of saving some compute we'll set up for computation of just two assemblies, but the same setup was used to do all 106 assemblies from the paper.

```
cd ~/project1
mkdir step2
cd step2
```


    # Link in the sample accession file (from the previous step)
    ln -s ../step1/singapore_samples_srafull.txt

    # Small script to create the submit_list.tsv file for dsub
    cat <<END > create_submit_list.sh
cut -f 3 singapore_samples_srafull.txt \
| perl -ne 'BEGIN { print "--env ERR\t--output ASM\n" }
        chomp;
        print join("\t",
                "\$_",
                "gs://pathogen-workshop-aprasad/acinetobacter/asm/\$_.asm.fa"), "\n"
        '
END
    bash create_submit_list.sh > submit_list.tsv
    
    # Just run two assemblies
    head -3 submit_list.tsv > submit_list_two.tsv 
 
    # 
    cat > assemble <<END
dsub \\
  --provider google-cls-v2 \\
  --project ncbi-pd-amr \\
  --regions us-central1 \\
  --logging gs://asm-ngs-$USER/project1/ \\
  --image staphb/skesa \\
  --tasks submit_list_two.tsv \\
  --command   'skesa --sra_run \${ERR} --contigs_out \${ASM} --cores 6 ' \\
  --min-ram 24 \\
  --min-cores 6 \\
  --wait
END
    # 
    time bash -x assemble 2>&1 > assemble.out
    mkdir asm
    gsutil -m cp gs://pathogen-workshop-aprasad/acinetobacter/asm/* asm/
    mkdir amrfinder
```