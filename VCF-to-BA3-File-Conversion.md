# Importing VCF files into BA3 format
Here we describe how to convert population genomic datasets in Variant Call Format (VCF) to BA3 format for use with the BayesAss program.
## Installing bcftools and uGnix
### Mac
* Install the [Homebrew](https://docs.brew.sh/Installation) package manager. 
* Install bcftools: `brew install bcftools`
* Install the Gnu Scientific Library and Glib needed to use uGnix programs: `brew install gsl glib`
* Clone a local copy of uGnix: `git clone https://github.com/brannala/ugnix.git`

Entering the following commands in the terminal should install everything:
```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install bcftools gsl glib
git clone https://github.com/brannala/ugnix.git; cd ugnix/scripts; chmod +x *
```
