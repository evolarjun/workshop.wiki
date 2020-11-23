## Analysis of data from [Cartography of opportunistic pathogens and antibiotic resistance genes in a tertiary hospital environment](https://www.nature.com/articles/s41591-020-0894-4/email/correspondent/c1/)

### Step 1: Get the data

We've done this task for you because it is complex, time consuming, and illustrates a problem with the way data is included from many papers today. Little thought is given to how the data can be accessed even when it is "publicly available".  To get the dataset to do further analysis, here's a little text file with some shell commands describing what we did: [[get_ids.txt]]

The goal is to get the data for the _Acinetobacter baumanii_ isolates the Antibiograms for Singaporean patient isolates ([Supplementary Figure 6](https://static-content.springer.com/esm/art%3A10.1038%2Fs41591-020-0894-4/MediaObjects/41591_2020_894_MOESM8_ESM.xlsx)). Unfortunately only internal identifiers are used in the spreadsheet so we have to find a way to identify the SRA runs associated with those internal identifiers.

Here is the procedure we used to get to the data; there may be other quicker ways to get there, but this is how we investigated and found the sequences.

1. We searched NCBI BioProject and found a BioProject that matched the paper [PRJEB31632](https://www.ncbi.nlm.nih.gov/bioproject/544455). 
    - Copy and paste column 1 into a file `singapore_sample_names.txt`
2. Searching BioSample we found the internal identifiers so we downloaded the [BioSample matches](https://www.ncbi.nlm.nih.gov/biosample?Db=biosample&DbFrom=bioproject&Cmd=Link&LinkName=bioproject_biosample&LinkReadableName=BioSample&ordinalpos=1&IdsFromResult=544455) in XML format.
3. Get list of accessions:
    1. Download XML (Send to → file → format (full text(XML)) from BioSample
    2. Upload XML file to https://www.convertcsv.com/xml-to-csv.htm and download resulting CSV file, save it as biosample_result.csv
    3. Get a list of fgrep -f singapore_sample_names.txt biosample_result.csv | cut -f 8,9 -d, | tr ',' '\t' > singapore_samples_sra.txt
    4. 
3. 