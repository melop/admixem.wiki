# Admixem Manual

by Rongfeng (Ray) Cui. http://swordtail.tamu.edu/en/cui.php

This program performs individual-based simulation of admixture of two populations in one or more hybrid zones. Since it also implements mutation, you can also use it as a general simulator for trait evolution.

# System requirements
This program was developed in Visual C++ Express 10.0 mainly focused on Linux compatibility. The source code can be compiled against Win32, Win64 or Linux64 (tested on CentOS and Ubuntu) platforms. To export results to admixmap, installation of the latest version of Php 5 is required.

# Compilation
##  Win64
  There is generally no point of compiling this on a 32 bit platform if you hope to simulate a realistic number of individuals and marker loci due to the 2GB RAM limit. The project is created in Visual Studio C++ Express 2012. To enable 64bit compilation, you have to first install WinSDK and go through some fairly complex steps. See http://social.msdn.microsoft.com/Forums/en/Vsexpressvc/thread/4ce313a3-cb5f-43fc-bbb9-50233f8ed11b for more information. 
  If you're compiling under windows, turn off "expansion of inline function" in the compiler optimization option, otherwise the program will generate non-sense results. Support for windows has not been extensively tested.

##  Linux (Ubuntu, CentOS) and MacOS X
  Simply cd to the source directory and type make -f makefileOPENMP. If successful, the binary executable can be found in the ./bin folder. If the bin folder is missing, please mkdir bin prior to making. The serial version, which can be compiled with typing "make", is no longer extensively tested and should not be used in production. 

# Installation:
Copy Admixem.exe (on windows) or Admixem (on Linux), export_genotype.php and export_phenotype.php to the same folder. Add the folder to the $PATH environment variable.

#OpenMP Support
Use `make -f makefileOPENMP` to enable OpenMP support on a multicore machine. **Note that exact output will no longer be repeatable** due to randomness in the execution (although the qualitative outcome of the simulation should remain the same), so if you use a OpenMP version to run the simulation, you must keep all raw output files. The OpenMP version is the recommended version for production.

# Usage:

## Marker generation:

Execute Admixem.exe, choose option 1 - Generate markers. 
The program will ask for the following information:
* Random Seed (0,1). remember this number to repeat the marker generation process.
* Chromosome configuration including sizes in base-pairs and position of the centromere. The position of the centromere can be set to an arbitrary value (within the size range of the chromosome of course) if you want to use uniformly distributed recombination fractions. 
* Provide the total number of markers as well as parameters of the allelic frequencies in the ancestral populations. To simulate completely ancestral informative markers, set the average frequency to 1 and standard deviation to 0 so that the markers are fixed in the two parental pops.
* Output file name. 

The program will then save the marker setup to the specified file, and then it will ask if you want to create recombination fractions. Say "y" and provide the following information:

Total expected recombination events per meiosis. If you want on average 1 recombination per arm, set this to 4n. This will be distributed over the genome depending on size of arms.

Distribution of recombination fraction. 

1 - Uniform
The recombination is uniformly distributed regardless of the break point's position relative to the centromere.

** New RECOMMENDED option for uniform recombination rate: ** if you're using uniform distribution, you only need to provide at least 1 pre-defined break point/chromosome in this setting (which will be ignored later), and ask Admixem to draw a random breakpoint on demand during run time, by setting the option `UseUniformRec	=	yes` in the main configuration file.

2 - Parabola
The recombination fraction increases as a function of the distance from the parabola. This will make recombination very unlikely near the centromere and extremely frequent close to the telomere. 
If you choose this option, provide the shape parameter for males and females.


Then specify the number of breakpoint samples to put. Usually this should be at least the same as the number of markers/genes.

You can also specify fold difference in recombination fraction between sexes.

Simulation:

Setting up a configuration file

The configuration file is a tab-delimited text file with variable names followed by a tab, then by "=", then by another tab, then the value. Comments starts with "#".
**The parser is not very sophisticated so use the existing config as a template.**
Variable names are **case-sensitive**.


See this example:


> RandomSeed		=	0.33	#Specify the same random seed to repeat the simulation. If OpenMP is enabled the exact results will not be repeatable regardless of this setting.

> MarkerFile		=	K:\apps\Admixem\test\simul3_markers.txt		#Marker File Containing marker info generated using option 1. Put spaces around = sign!

> NaturalSelection	=	K:\apps\github\Admixem\test\naturalsel_disruptive.txt		#definition of natural selection

> SexualSelection	=	K:\apps\github\Admixem\test\sexualsel.txt		#definition of sexual selection

> MarkerProbFile	=	K:\apps\Admixem\test\simul3_recomb.txt	#Recombination fraction file generated using option 1

> IgnoreMarkerFreq	=	yes											#Ignore marker frequencies specified in the recombination fraction file and make them reciprocally fixed in the parental pops

> GeneFile		=	K:\apps\Admixem\test\genes2.txt	#Gene file, which specifies genetic loci underlying phenotypes

> GeneMutationFile	=	genes_mutation.txt	#Define mutational rates and models

> PhenotypeFile	=	K:\apps\Admixem\test\phenotypes2.txt			#Phenotype File, which specifies formulae from which phenotypes are calculated 

> OutputFolder	=	K:\apps\Admixem\test\epistasis\2\		#where should the program spit files into

> pop1_name		=	malinche				#name of parental pop 1

> pop1_ancestry_label =	m						#only one character is allowed, this is used in the output file to specify the real ancestry of a marker

> pop2_name		=	birchmanni				#name of parental pop 2

> pop2_ancestry_label =	b						#only one character is allowed

> hybrid_name		=	hybridzone				#name of hybrid pop 0

> hybrid1_name		=	hybridzone1				#name of hybrid pop 1

> pop1_init_size	=	200						#how many individuals to create in the initial parental pop 1

> pop2_init_size	=	200						#how many individuals to create in the initial parental pop 2

> pop1_size_limit	=	200					#Pop Size limit

> pop2_size_limit	=	200					#Pop Size Limit

> hybrid_size_limit =	2000					#Hybrid Pop 0 Size Limit	

> hybrid1_size_limit =	2000					#Hybrid Pop 1 Size Limit

> pop1_male_ratio		= 0.5					#Sex ratio of pop1, see below

> pop2_male_ratio	=	0.5					#Sex ratio of pop2

> gen1_pop1_to_hybrid	=	5				#In generation 0 , the hybrid pop is empty. So you need to let animals come into the hybrid zone to breed

> gen1_pop2_to_hybrid1	=	5				#You can specify gene flow between any two pops by following this format: gen1_outofpop_to_intopop

> migration_only_first_gen	=	no			#gene flow only happen before generation 1? if no, the following parameters of gene flow will be used for later generations

> pop1_to_hybrid	=	100					#number of individuals from pop1 to hybrid zone in each gen. If you omit any pairs of pops, it will be default as 0

> pop2_to_hybrid	=	0

> hybrid_to_pop1	=	0

> hybrid_to_pop2	=	0

> pop1_to_pop2	=	0

> generations		=	20				#how many generations to simulate? 

> samplefreq	=	5					#write result files every 5 generations. note that generation 0, 1 and 2 will always be written.

> MarkerOutput	=	Off	# Turn off marker output to increase speed. Use this if you just want to use Admixem to look at phenotype/QTL dynamics

> SampleMate		=	20	#during mate choice how many males on average does each female sample?

> samplegens		=	samplegens.txt	#In addition to generations sampled specified by samplefreq, also output generations specified in this file

> kids_per_female_func    =    Poisson #This could be Poisson or blank. If poisson, the mean is the expected offspring per female given the carrying capacity. If blank, offspring number is normally distributed with the mean being the same as poisson and variance 1/4 of the mean.

Note that sex needs to be specified in the phenotype file. The sex ratios in the configuration only acts as filters in generation 0. If your genetic and phenotypic settings for sex (say, only females are produced) cannot meet these sex ratio filters (say 0.5), then the program will not stop but try to create more individuals until it meets the filter. For a typical XY organism, specify an imaginary male determining locus in the gene file:

> name	Chromosome	position	Dominant Allele	Dominant Allele Value	Recessive Allele	Recessive Allele Value	Mode	Dominant Freq Pop1	Dominant Freq Pop2

> chr10_3000000	10	3000000	A	1	a	0	Hemizygous	0.5	0.5

And then specify a phenotype called "Sex" (case-sensitive) in the phenotype file:

> Phenotype	Formula

> Sex		chr10_3000000

The "dominant allele" of this sex-determining locus has the frequencies of 0.5 in both parental populations and takes on the value 1. The "Sex" phenotype will evaluate to 1 when the sex determining locus has a "dominant allele". If "Sex" evaluates to non-zeros, the individual will be treated as male, otherwise female. Note that you should specify the "Mode" of the sex-determining locus as Hemizygous, so that only Aa or aa genotypes are created during initialization of parental pops. Feel free to try other genetic sex-determining mechanisms. This program doesn't deal with environmental sex-determination yet.

### The Marker file ###

The marker file is generated automatically and has the following header:
`HaploidChromosomeNum = 3`
`RandomSeed = 0.3`
`Pop1AvgAlleleFreq = 1`
`Pop1AvgAlleleFreqStdev = 0`
`Pop2AvgAlleleFreq = 1`
`Pop2AvgAlleleFreqStdev = 0`

In the marker file each chromosome has the following header:
`:chr 1	len = 2.3e+07	centromere = 2.3e+07	paternaltransbias = 0.5`

The last parameter "paternaltransbias" is optional and refers to the probability of transmitting the paternal chromosome into gametes. By default this is 0.5, meaning that paternal and maternal chromosomes are equally likely to be passed into gametes. When setting this to 0, only the maternal copy will be passed into gametes. This simulates the mitochondrion (REMEMBER, disable recombination for this chromosome in the recombination file). When calculating phenotypes, please only use the values of the A2 alleles if simulating mitochondrial markers. For example, chr1_100000_a2 refers to the allele inherited from Mom.

### The gene file:
This tab-delimited file gives the genomic positions and other information about the genetic loci you want to model. 

**IMPORTANT: sort this file in excel by Chromosome and then position, failure of doing so will cause undefined behavior of the program! **

These columns are needed:

**name	** - should be in the format chr[ChromosomeNumber]_[Position in bp]. You can use the excel function CONCATENATE() to automatically create this field from the next two columns.

**Chromosome**	- Chromosome number

**position** - position of gene, in bp

**Dominant Allele**	- Label of the "dominant" allele, only one character allowed. 

**Dominant Allele Value**	- the allele's "value" for calculating phenotypes

**Recessive Allele**	- Label of the "recessive" allele, only one character allowed

**Recessive Allele Value**	- the allele's "value" for calculating phenotypes

**Mode	**- Hemizygous: the genome can never homozygous for the "dominant" allele. Dominant - the locus will take on the value of the dominant allele. Additive - the locus will take on the summation of the values of the alleles.

**Dominant Freq Pop1**	- the frequency of the "dominant" allele in pop1

**Dominant Freq Pop2**	- the frequency of the "dominant" allele in pop2

### The gene mutation file:
This tab-delimited file gives the genomic positions and other information about the genetic loci you want to model. 

**IMPORTANT: the first three columns of this file need to exactly match the gene file. The genes also need to be listed in exactly the same order. Failure to do so will result in undefined behavior of the program. **

There are a long and short line format, for the SHORT format, these columns are needed:

**name** - should be in the format chr[ChromosomeNumber]_[Position in bp]. You can use the excel function CONCATENATE() to automatically create this field from the next two columns.

**Chromosome**	- Chromosome number

**position** - position of gene, in bp

**Mutation Prob**	- The probability for this locus to mutate on one haplotype per meiosis. 

**Lower**	- Lowerbound of the genic value of an allele at this locus

**Upper**	- Upperbound of the genic value of an allele at this locus

**Formula**	- the new genic value of the allele will be evaluated by this formula. Use rand([upper]) function to generate a random number from 0~[upper], and then you can rescale this to the value you want. The variable CurrVal holds the current genic value. For example, CurrVal+(rand(200)/100-1)*3 will plus or minus a random number between [-3, 3] to the current genic value.

For the LONG format, you can further specify what population and generation range you want the mutation to occur:

**name** - Same as SHORT format.

**Chromosome**	- Same as SHORT format.

**position** - Same as SHORT format.

**Population** - Name of the population to apply rule to. Specially !ANYPOP means apply to all pops. !ANYPOP is default for the SHORT format.

**StartingGen** - apply rule starting from what generation (inclusive), -1 means apply to all generations.

**EndGen** - apply rule starting until what generation (inclusive).

**Mutation Prob**	- Same as SHORT format.

**Lower**	- Same as SHORT format.

**Upper**	- Same as SHORT format.

**Formula**	- Same as SHORT format.




### Phenotype file
The phenotype file allows you to specify complex mathematically rules coding for phenotypes:
Two columns are needed: 

**Phenotype** - name of phenotype. Remember, you should specify "Sex" so that the program can proceed.

**Formula**  - specify the formula for the phenotype. You can use common mathematical operations such as `+ - * / () pow()` as well as functions such as `sin() cos() exp() sqrt()` etc. **DO NOT** use ` ^ ` for power operation, instead, use the `pow()` function. Formula interpretation is done by a mathematical parser written by Nick Gammon https://github.com/nickgammon/parser.  
Macros are special variables whose values are filled by Admixem during runtime. In the phenotype file, macros can be used to refer to genes. For example, chr6_10000000 refers to the so-named gene in the gene file. The value of chr6_10000000 will be calculated during run-time depending on the gene settings as well as the genotypes of the individual. 

**NEW feature** - You can now refer to parents' phenotypes by using Phe_Mom_PhenotypeName or Phe_Dad_PhenotypeName. This feature now allows simulation of culturally (independent of genes) transmitted traits (memes).



### Natural selection file and Sexual selection file
Selection (frequency-independent and frequency-dependent) can be specified in these two files. They have the same formats and thus will be covered together.

Three columns are required in this tab-delimited text file:

**Population** - the population to apply this selection rule to, use the population names you specified in the main configuration to refer to a population. Again, this is case-sensitive

**Generation** - Specify when to apply this rule. Use -1 to apply this to all generations. If you specify a positive integer other than 1, then this rule will override all global rules (-1 rules) in that generation.

**Formula** - Similar to how to specify formulae in the phenotype file, you can use any supported mathematical operations. The operation must return a survival (or acceptance for sexual selection) probability between [0, 1]. An easy way to do this is through a Gaussian function, such as `exp( - pow( Swordlen- 6 , 2)/(2 * pow(1.5,2)))`. This will select the phenotype named "Swordlen" at an optimal value of 6 with the strength of 1.5.  

The following prefixes are supported by Admixem in the macro variables. 

`My_ ` prefix refers to the focal individual.

`Courter_ ` refers to the phenotype of the courting individual. 

`PopCourter_Avg_` and  `PopCourter_Std_` refers to the population mean and standard deviation of a certain phenotype of all courters (males).

`PopChooser_Avg_` and  `PopChooser_Std_` refers to the population mean and standard deviation of a certain phenotype of all choosers(females).

`Pop_Avg_` and  `Pop_Std_` refers to the population mean and standard deviation of a certain phenotype of all individuals.

Similar to the above two prefixes, you can also refer to the phenotypic average or standard deviations of the previous generations. Complexities arise from migration, therefore two types of previous populations are distinguished: "CurrPop" and "PrevPop". CurrPop refers to the current population the individual is in, PrevPop is the original population the individual was from if it was a new migrant. If an individual did not migrate, CurrPop is equal to PrevPop. The following 12 macros are available in the sexual selection file, and their meanings are the same as the above 6.

`PrevGenCurrPop_Avg_`, `PrevGenCurrPop_Std_`; `PrevGenCurrPopCourter_Avg_`, `PrevGenCurrPopCourter_Std_`;`PrevGenCurrPopChooser_Avg_`, `PrevGenCurrPopChooser_Std_`;  

`PrevGenPrevPop_Avg_`, `PrevGenPrevPop_Std_`; `PrevGenPrevPopCourter_Avg_`, `PrevGenPrevPopCourter_Std_`;`PrevGenPrevPopChooser_Avg_`, `PrevGenPrevPopChooser_Std_`; 

`Dad_` and `Mom_` refer to the phenotype of one's father/mother. These two macros are only available in the sexual selection file.

For example, to specify frequency-independent sexual selection, one can use `exp( -pow( My_PrefSwordlen - Courter_Swordlen , 2)/(2*pow(2 , 2)))`. Keep in mind that the `My_ ` prefixes can be omitted, especially in the natural selection file, to make it semantically more appealing. Therefore, `My_Swordlen` is equivalent to `Swordlen`.

If you want selection to act on only one sex, use this: `if (Sex, [formula for male], [formula for female])`. Remember that Sex is the phenotype that evaluates to 0 (==false) when it is female.

###samplegens file

This file lets you specify additional generations to output. This is useful if you do not want to waste disk space on intermediate generations or generations that is of no interest to you. This file can contains multiple lines, each with 1 or 2 columns. For example:

>21
>23
>45 49

This file will make the program sample generation 21, 23 and 45-49, in addition to generations specified in samplefreq parameter. Note that generations 0, 1 and 2 are always outputted. 

### Output
**Gen[Number of Generation]_genes.txt**
This file has the following format:
<individual id>   <pop id>    <sex 0-female 1-male>    <father id>    <mother id>   -1  ......
Each chromosome starts with -1 and all the genes are listed in order, with the alleles labeled as specified in the gene file, followed immediately with the real ancestry of that locus using population labels specified in the main configuration file. For example, Km means that this locus has the allele K and the ancestry m. Each individual has two lines, representing the homologous chromosome pairs.  

**Gen[Number of Generation]_markers.txt**
This file has the same format as the gene output. The two alleles are represented by A and a respectively. This file could get very huge. To turn this off, set MarkerOutput to Off.

**Gen[Number of Generation]_phenotypes.txt**
This file contains the same initial columns as the above two files and a header. Phenotypic values are listed for each individual. 

**Gen[Number of Generation]_phenostats.txt**
This file contains the mean and standard deviations for each phenotype in each population. These are listed in the order of Pop, Males and Females. 

**Exporting to admixmap**
You can use the program's option 2 to export a simulated dataset to admixmap. Make sure that php is correctly installed and php.exe is in your $PATH variable. The program doesn't do subsampling yet so you will need to put -1 -1 -1 when it asks for sample size. 