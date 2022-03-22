# Importing VCF files into BA3 format
Here we describe how to convert population genomic datasets in Variant Call Format (VCF) to BA3 format for use with the BayesAss program.
## Installing bcftools and uGnix
### Mac
* Install the [Homebrew](https://docs.brew.sh/Installation) package manager. 
* Install bcftools: `brew install bcftools tabix`
* Install the Gnu Scientific Library and Glib needed to use uGnix programs: `brew install gsl glib`
* Clone a local copy of uGnix: `git clone https://github.com/brannala/ugnix.git`
* Make scripts executable: `chmod +x ugnix/scripts/*`
* Compile uGnix programs: `cd ugnix; make all`

Entering the following commands in the terminal should install everything:
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install bcftools tabix gsl glib
git clone https://github.com/brannala/ugnix.git
cd ugnix; make all
```
If the last command fails, you may not have a compiler installed and will probably need to install [Xcode](https://apps.apple.com/us/app/xcode/id497799835?mt=12) which is available free from Apple. After installing Xcode try running the last command again.

### Linux (Ubuntu/Debian)
Enter the following commands in a terminal (you will need an account with administrator permissions to run as sudo):
```
sudo apt install bcftools libgsl23 
git clone https://github.com/brannala/ugnix.git; chmod +x ugnix/scripts/*
cd ugnix; make all
```
### Windows
The conversion/manipulation utilities require the bash shell which is not directly available in Windows. The best option is to install the [Windows Linux subsystem](https://docs.microsoft.com/en-us/windows/wsl/install) available in Windows 10 or later and then follow the instructions for Linux/Ubuntu.

## Convert a compressed and indexed VCF file into BA3 format
If you file is in bgzip-compressed VCF format it should have a name such as `myfile.vcf.gz`. There should also be a matching index file named `myfile.vcf.gz`. If your VCF file is not yet compressed into bgzip format and tabix indexed first do the following (assumes your VCF file is named `myfile.vcf`):
```
bgzip myfile.vcf
tabix myfile.vcf.gz
```
To convert the file to BA3 format first move to the `ugnix/script` subdirectory where the bash scripts are found. If your compressed vcf and tabix index files are elsewhere first copy them to that directory. Assuming that we are converting myfile.vcf.gz located in the current working directory `ugnix/script` type the following:
```
./bcf2ba3 myfile.vcf.gz > myfile.ba3
```
This may take some time depending on the size of your vcf file. When it finishes there should be a second file `myfile.ba3` in BA3 format. You can now use some of the ugnix command line tools to peruse the contents of the ba3 file and check that the conversion went as expected.
Assuming you are still in the script subdirectory, typing:
```
../gsum myfile.ba3
```
produces a summary of the file contents. For example, 
```bruce@T15-Gen-2i:jepri$ ./gsum race15_17.ba3 
uGnix v0.2.1 gsum
https://github.com/ugnix

Getting populations and locus labels...
Getting individuals and allele labels...

no_pop: 2	 tot_no_ind: 13

PopID: pop15	no_ind: 6	 no_loci: 17141
PopID: pop17	no_ind: 7	 no_loci: 17141
```
The `gsum` program also provides detailed summaries for individuals, populations and loci. Enter `../gsum -h` to see a complete list of command line options. VCF files usually do not contain information about population sources of individuals. This information is usually found in one or more additional metadata files. The BA3 format is intended for use in population genetics and includes a population ID and individual ID for each entry. By default the conversion program gives every individual the population label "proxypop." A typical line of the BA3 file is as follows:
```
16_10.F proxypop RAD_0-91 C C
```
where `16_10.F` is an individual ID, `proxypop` is the temporary population ID, `RAD_0-91` is the locus name, and `C C` is the genotype of that individual at that locus. A second script can be run to associate individual IDs with populations. The script requires two input files: 
* A data file in BA3 format
* A map file that uniquely links individual IDs to population IDs 

The map file can contain an explicit entry for every individual. For example,
```
indiv_1_p1 pop1
indiv_2_p2 pop2
indiv_3_p1 pop1
indiv_4_p2 pop2
```
or it can contain regular expressions (regex) that match one or more individuals to populations. For example
```
^indiv_[0-9]_p1 pop1
^indiv_[0-9]_p2 pop2
```
which is equivalent to the previous map file, but more concise. You can learn more about regex here and interactively test your regex here. Once the map file has been created (assuming it is named `myfile.map`) you can create a new ba3 file with the population names assigned:
```
./poptrans myfile.map myfile.ba3 > myfile_withpops.ba3
```
Once again, you may use the `gsum` command to examine the new file with populations named. For example,
```
../gsum data15_17.ba3
uGnix v0.2.1 gsum
https://github.com/ugnix

Getting populations and locus labels...
Getting individuals and allele labels...

no_pop: 2	 tot_no_ind: 13

PopID: pop15	no_ind: 6	 no_loci: 17141
PopID: pop17	no_ind: 7	 no_loci: 17141
```
Note that if individual IDs are not specified in the map file (or not matched by the regex) those individuals will be omitted from the output file that is produced. Sometimes that is intentional. If you do not intend to remove individuals you can check that this has not occurred by using the unix commands:
```
wc -l myfile.ba3
wc -l myfile_withpops.ba3
```
`wc -l` specifies the number of lines in the file that is its argument. If `myfile.ba3` is the file before running `poptrans` and `myfile_withpops.ba3` is the file produced they should have the same number of lines if no individuals were deleted, otherwise `myfile_withpops.ba3` may have fewer lines.

## Using Unix to filter BA3 format data files
Now that the data are in a BA3 line-oriented format it is relatively simple to create subsets of the data filtered according to individuals, loci or populations.

### Generate a file with a subset of populations
To create a new data file that contains only individuals from a subset of the populations first create a file with each line specifying the name of a population to be included. For example, the contents of the file `mypops.txt` might be
```
alaska_us
california_us
ontario_ca
```
where these are population names contained in the BA3 format file named data_with_pops.ba3. Now we use the Unix command `grep` to filter:
```
grep -f mypops.txt data_with_pops.ba3 > data_with_AL_CA_ON.ba3
```
and the generated file `data_with_AL_CA_ON.ba3` now only contains data for the 3 specified populations. For example, I start with a file for 21 populations and reduce it to 3 populations (pop15, pop34 and pop35) using the command:
```
grep -f popfilter.txt allpopsrace.ba3 > test.ba3
```
where `popfilter.txt` has 3 lines with entries:
```
pop15
pop34
pop35
```
I now display the details of the newly-created 3 population data file using `gsum`:
```
./gsum test.ba3 
uGnix v0.2.1 gsum
https://github.com/ugnix

Getting populations and locus labels...
Getting individuals and allele labels...

no_pop: 3	 tot_no_ind: 20

PopID: pop15	no_ind: 6	 no_loci: 17141
PopID: pop34	no_ind: 7	 no_loci: 17141
PopID: pop35	no_ind: 7	 no_loci: 17141
```
You can, of course, use an inverse grep search to instead exclude the populations listed in file. Taking our previous example but using `grep -v` instead:
```
grep -v -f popfilter.txt allpopsrace.ba3 > test_exclude.ba3
```
and examining the output using `gsum` gives:
```
./gsum test_exclude.ba3 
uGnix v0.2.1 gsum
https://github.com/ugnix

Getting populations and locus labels...
Getting individuals and allele labels...

no_pop: 18	 tot_no_ind: 139

PopID: pop16	no_ind: 8	 no_loci: 17141
PopID: pop17	no_ind: 7	 no_loci: 17141
PopID: pop18	no_ind: 7	 no_loci: 17141
PopID: pop19	no_ind: 7	 no_loci: 17141
PopID: pop20	no_ind: 7	 no_loci: 17141
PopID: pop21	no_ind: 8	 no_loci: 17141
PopID: pop22	no_ind: 8	 no_loci: 17141
PopID: pop23	no_ind: 8	 no_loci: 17141
PopID: pop24	no_ind: 8	 no_loci: 17141
PopID: pop25	no_ind: 7	 no_loci: 17141
PopID: pop26	no_ind: 8	 no_loci: 17141
PopID: pop27	no_ind: 8	 no_loci: 17141
PopID: pop28	no_ind: 8	 no_loci: 17141
PopID: pop29	no_ind: 6	 no_loci: 17141
PopID: pop30	no_ind: 9	 no_loci: 17141
PopID: pop31	no_ind: 8	 no_loci: 17141
PopID: pop32	no_ind: 9	 no_loci: 17141
PopID: pop33	no_ind: 8	 no_loci: 17141
```
### Generate a file with a subset of individuals
In a similar way we can generate a file that only contains data for individuals listed in a file, `indiv.txt` for example, with one individual ID per line. Or we can exclude one or more individuals using `grep` with the -v option. For example, suppose `indiv.txt` has two lines with individual IDs as follows:
```
33_1.F                                                                                                                                    
16_9.F
```
These are IDs for one individual (33_1.F) from population 33 and another (16_9.F) from population 16. We now apply the command:
```
grep -f indiv.txt allpopsrace.ba3 > 2ind.ba3
```
and  then examine the result:
```
./gsum 2ind.ba3 
uGnix v0.2.1 gsum
https://github.com/ugnix

Getting populations and locus labels...
Getting individuals and allele labels...

no_pop: 2	 tot_no_ind: 2

PopID: pop16	no_ind: 1	 no_loci: 17141
PopID: pop33	no_ind: 1	 no_loci: 17141

```
### Generate a file with a subset of loci
Similarly we can provide a list of the names of loci in a file (1 per line) and exclude (or include exclusively) those loci in the data file
using a grep filter. For example, to exclude the loci with names listed in the file loci.txt we use:
```
grep -v -f loci.txt allpopsrace.ba3
```
### Filtering loci that have completely missing data
Many next-generation sequencing datasets have a large amount of missing data. The BayesAss program requires at least one genotype for each locus so loci with entirely missing data should be filtered out of the BA3 data file. When collecting subsets of data for individuals or populations one can also create loci with missing data for all the individuals in that subset -- such loci should be filtered out of that sub-dataset. The ugnix bash script command `rmemptylocus` will remove all loci from a dataset that have only missing data. The usage (applied to the 2 individual dataset we generated earlier) is as follows:
```
./rmemptylocus 2ind.ba3 > 2indf.ba3
```
Now, examining the file produced with `gsum` gives:
```
./gsum 2indf.ba3 
uGnix v0.2.1 gsum
https://github.com/ugnix

Getting populations and locus labels...
Getting individuals and allele labels...

no_pop: 2	 tot_no_ind: 2

PopID: pop16	no_ind: 1	 no_loci: 15417
PopID: pop33	no_ind: 1	 no_loci: 15417
``` 
Note that our original filtered 2 individual file had 17,141 loci and after removing loci with all missing data there are 15,417 loci remaining, so there were 1,724 loci with all missing data for those two individuals.