```
mkdir project1
cd project1
mkdir step1
cd step1
    # copy in the biosample_result.csv
    # copy the column of sample names from the supplimentary data 6 spreadsheet to singapore_sample_names.txt
    fgrep -f singapore_sample_names.txt biosample_result.csv | cut -f 8,9 -d, | tr ',' '\t' > singapore_samples_sra.txt
    cat <<'END' > get_err_accession.sh
    > singapore_samples_srafull.txt
    date
    while read -u 10 acc name
    do
        ERR=`esearch -db sra -query $acc | efetch -format native | perl -ne 'm/<RUN accession="(\w+)"/; print "$1\n"' | tail -1`
        echo $name$'\t'$acc$'\t'$ERR >> singapore_samples_srafull.txt
    done 10< singapore_samples_sra.txt
    date
END
    bash -x get_err_accession.sh 2>&1 | tee get_err_accession.out
```