# 🧬 What is a VCF file?
A **VCF file** (short for Variant Call Format) is a text file that contains genetic variation data. It lists places in the genome where individuals differ, usually as **SNPs**.

Each line in a VCF file represents one SNP:
	•	Where it is in the genome (chromosome and position)
	•	What the reference DNA base is (the “standard” version)
	•	What alternative base(s) were found in your samples
	•	What genotypes (combinations of bases) each individual has at that SNP

# 🔬 Where does a VCF file come from?
**1. Sequencing DNA**
Scientists start by extracting DNA from several individuals and sequencing it — reading the order of DNA bases (A, T, C, G).
**2. Mapping to a reference genome**
The short DNA reads are then aligned (“mapped”) to a known reference genome — like a template of what the genome usually looks like.
**3. Calling variants (finding SNPs)**
Specialized software compares each individual’s DNA to the reference. If it spots differences — like one individual has an A where the reference has a G — it records that as a SNP.
**4. Creating the VCF file**
All these SNPs and the genotypes for each individual are saved in a VCF file, which we can then use to study things like evolution, adaptation, and population structure.