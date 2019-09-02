## Pedigree Input Formats
A pedigree definition file contains a series of parent-child relationships which are used by Helium​ to construct a graph-based pedigree structure. 

### What to look out for:
1. The file should be tab-delimited.
2. The header and column title line need to exist in the file.

### Pedigree 2-Column Format
    # heliumInput = PEDIGREE
    LineName   Parent
    Line 1     Parent 1    
    Line 1     Parent 2
    Line 2     Parent 3
    Line 2     Parent 4

### Pedigree 3-Column Format 
    # heliumInput = PEDIGREE
    LineName    FemaleParent   MaleParent
    Line 1      Parent 1       Parent 2
    Line 2      Parent 3       Parent 4

### Pedigree Germinate Format (New format)
    #heliumInput = PEDIGREE
    LineName    Parent        ParentType
    Line 1      Parent 1      F
    Line 1      Parent 2      M
    Line 2      Parent 3      F
    Line 2      Parent 4      M


## Categorical Data Formats
In addition to your pedigree definition file it is possible to overlay categorical data onto the pedigree visualization in Helium. An example may include colouring lines based on some morphological character. In order to import data of this type you should format your input file as follows.
### Phenotype Format
    #heliumInput = PHENOTYPE
    LineName    Phenotype1   Phenotype2   Phenotype3
    Line 1      Large        Small        Long
    Line 2      Small        Large        Short
    Line 3      Large        Large        Medium

If you know the data types of your additional data you can include hints so that Helium can choose an appropriate colour palette. The permitted options are _**phenotype_name=c**_ for categorical data, _**phenotype_name=n**_ for sequential numerical - such as years, and _**phenoytpe_name=q**_ for quantitative data. 

### Phenotype Format with Data Type Hints
    #heliumInput = PHENOTYPE
    LineName    Phenotype1=c   Phenotype2=c   Phenotype4=q   Phenotype5=n
    Line 1      Large          Small          1              2017
    Line 2      Small          Large          1.1            2018
    Line 3      Large          Large          1.76           2019

**Both the pedigree definition file and the phenotype file must be in plain-text, tab-delimited format.**

**If you change the file extension for your input data from .txt to .helium double-clicking on the file will open Helium and load the file automatically.**