# Admixem Manual

by Rongfeng (Ray) Cui and Molly Schumer
http://raycui.com
http://mollyschumer.com

This program performs individual-based simulation of admixture between two populations. Since it also implements selection, mutation, migration, and population size changes, it can be used as a general purpose population simulator.

If you use Admix'em in your publication, you can use the following citation:

**Citation:**
Cui R., Schumer M., Rosenthal G. 2015. Admix’em: A flexible framework for forward-time simulations of hybrid populations with selection and mate choice. _Bioinformatics_. doi: 10.1093/bioinformatics/btv700.

# System requirements
This program was developed in Visual C++ Express 10.0 mainly focused on Linux compatibility. The source code can be compiled in Win32, Win64 or Linux64 (tested on CentOS and Ubuntu) platforms, with or without OpenMP support. To export results to admixmap, installation of the latest version of Php 5 is required. Though the program can be compiled on a 32 bit platform, 4GB of RAM may not be sufficient to simulate a realistic number of individuals and marker loci.

# Compilation
##  Linux (Ubuntu, CentOS) and MacOS X
Recommended - compilation with OpenMP support: cd into the admixem source directory and type make -f makefile (or simply "make"). Note that output will not be exactly repeatable due to randomness in the execution (although the qualitative outcome of the simulation will remain the same). If you use an OpenMP version to run the simulation, we recommend keeping all raw output files. The OpenMP version is the recommended version for production.

To install without OpenMP support on any of these systems, simply cd into the admixem source directory and type make -f makefileSERIAL. If successful, the binary executable can be found in the ./bin folder. The serial version is no longer extensively tested. 

##  Win64
To enable 64bit compilation, you have to first install WinSDK and go through several steps. See http://social.msdn.microsoft.com/Forums/en/Vsexpressvc/thread/4ce313a3-cb5f-43fc-bbb9-50233f8ed11b for more information. If you are compiling under windows, turn off "expansion of inline function" in the compiler optimization option, otherwise the program will generate unusable results. Admixem has not been extensively tested on windows. 

##  Windows 10
**New** If you are using Windows 10, install the [Windows subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/install-win10), and [install buildessential tools as in Ubuntu](https://code.visualstudio.com/docs/cpp/config-wsl). You should then be able to compile Admix'em following the same protocol as in Linux with gcc.

## Running the program:
Link or copy x64/Release/admixsimul.exe (on windows) or admixemp (on Linux), export_genotype.php and export_phenotype.php to the folder where simulations will be performed. Alternatively, add the x64/Release/ (on Windows) or ./bin (on Linux) folder to the system's $PATH environment variable so that you can access Admixem from any where in your system. On Linux, you can usually set $PATH by editing the ~/.bashrc. 

# Preparing to run the program

Admixem requires a configuration file and several additional files to specify the locations of markers, recombination parameters, focal markers ("genes"), phenotypes, natural selection, and sexual selection. Optionally, users may also want to specify mutation and generations to sample files. We support marker and recombination file generation through running the Admixem program and provide templates for the other required files.

## Generating marker and recombination files:

Execute admixsimul.exe (Win) or admixemp (Linux):

`./admixemp`

The program will then query:
`What do you want to do? 0 - Cancel, 1 - Generate markers, 2 - Export simulated results, 3 - Simulation:`

Choose option 1 - Generate markers. 

The program will ask:

`Enter a random seed (0.0~1.0). Write down this number to repeat simulation:`

Enter a number and record it.

`Enter the number of chromosomes in the haploid genome (n): `

Enter the number of chromosomes you want to simulate.

`Enter the size of chromosome 1(enter a negative number to finish, enter 0 set it to the same number as the previous one):`

Enter the length of the focal chromosome in basepairs. After you have entered the length for all chromosomes, the program will ask:

`How many markers in total? (this will be distributed to all chromosomes weighted by their lengths):`

Enter the total number of markers you want to simulate. Ancestry at these markers will be tracked in addition to the focal loci in each simulation.

The program will ask you to specify the frequency and standard deviation of the frequency of these markers in the parental populations (you can override these frequencies in the configuration file, see below) and to provide an output file name.

`For parental population 1, what is the average frequency of the more abundant allele [ 0.5~1.0 ]   ` 

`For parental population 1, what is the standard deviation of the more abundant allele [ 0~0.5 ]    `

`For parental population 2, what is the average frequency of the more abundant allele [ 0.5~1.0 ]    `

`For parental population 2, what is the standard deviation of the frequency of the more abundant allele [ 0~0.5 ]  `
 
`Output File name :    ` 

The program will then save the marker setup to the specified file and then it will ask if you want to create recombination file:

`Do you want to generate random recombination probabilities along these chromosomes? y - yes, n - no:`

To generate the recombination file, answer yes. The program will then ask:

`Total expected recombination events in the whole genome per meiosis.` 

If you want 2 recombinations per chromosome, set this to 4n where n is the number of chromosomes. These events will be distributed over the genome depending on size of chromosomes. 

If you are interested in using a genetic map to limit recombination to hot-spots, you can manually enter the locations of these hotspots in the recombination file following completion of the interactive interface and turn off uniform recombination in the configuration file (see below).

>In the generated marker.txt file, the parameter "centromere" should always be set to the length of the chromosome. This parameter is a relic from an ancient version of Admix'em and will interfere with results if not set this way.

Finally, the program will ask you to specify recombination rate differences between males and females:

`Fold difference between female:male [0.1,10]:`

## Setting up the configuration file:

The configuration file is a tab-delimited text file with variable names followed by a tab, then by "=", then by another tab, then the value. Comments starts with "#". **We recommend using the provided configuration file as a template.** Variable names are case-sensitive.

The resulting recombination description file is easy to edit using a regular text editor. 

Example configuration file:

>RandomSeed = 0.33 #Specify the same random seed to repeat the simulation. If OpenMP is enabled the exact results will not be repeatable regardless of this setting. Put spaces around = sign, RandomSeed=0.33 will not be parsed properly

>MarkerFile = simul_markers.txt #Marker File Containing marker info generated using option 1. 

>NaturalSelection = naturalsel.txt #file containing natural selection functions

>SexualSelection = sexualsel.txt #file containing sexual selection function

>MarkerProbFile = simul_recomb.txt #Recombination fraction file generated using option 1

>IgnoreMarkerFreq = yes #setting this option to yes will treat all markers as ancestry informative, regardless of their frequency specified in the markers file 

>GeneFile = genes.txt #file that specifies the loci underlying phenotypes and their location

>GeneMutationFile = genes_mutation.txt #define mutation rates and models

>PhenotypeFile = phenotypes.txt #Phenotype File, which specifies the formula from which phenotypes are calculated 

>OutputFolder = epistasis\2\ #name of the output folder

>pop1_name = malinche #name of parental population 1

>pop1_ancestry_label = m #only one character is allowed, this is used in the output genes and markers files to specify the true ancestry of a marker

>pop2_name = birchmanni #name of parental pop 2

>pop2_ancestry_label = b #only one character is allowed, this is used in the output genes and markers files to specify the true ancestry of a marker

>hybrid_name = hybridzone #name of hybrid population 0

>hybrid1_name = hybridzone1 #name of hybrid population 1 (note, an arbitrary number of hybrid populations can be specified)

>pop1_init_size = 1000 #how many individuals to create in the source parent 1 population

>pop2_init_size = 1000 #how many individuals to create in the source parent 2 population

>pop1_size_limit = 1000 #Parent 1 source population size limit

>pop2_size_limit = 1000 #Parent 2 source population size Limit

>hybrid_size_limit = 1000 #Hybrid Population 0 Size Limit 

>hybrid1_size_limit = 1000 #Hybrid Population 1 Size Limit (note, this must be defined for all hybrid populations being simulated)

>pop1_male_ratio = 0.5 #Sex ratio of population 1, see below

>pop2_male_ratio = 0.5 #Sex ratio of population 2

>gen1_pop1_to_hybrid = 100 #In generation 0, the hybrid population is empty. Hybrid populations can be filled from individuals from the parental (or other hybrid populations) at any time after generation 0 with migration. This parameter refers to migration from parental species 1. It can be set to have migration occur at a different generation with "gen10_", for example.

>gen1_pop2_to_hybrid1 = 100 #In generation 0, the hybrid population is empty. Hybrid populations can be filled from individuals from the parental (or other hybrid populations) at any time after generation 0 with migration. This parameter refers to migration from parental species 2. It can be set to have migration occur at a different generation with "gen10_", for example.

>migration_only_first_gen = no #Is gene flow only occurring at the beginning of the simulation? If no, the following parameters of gene flow will be used for later generations

>pop1_to_hybrid = 100 #Number of individuals from parent 1 to hybrid population 0 each generation (continuous migration). If you omit any pairs of populations, the program assume that migration between those populations is zero. It is also possible to specify migration rates instead of migration of a set number of individuals. This can be set with "UseBinomMigrateRate = yes" and then specifying rates for these values, for example pop1_to_hybrid = 0.02 

>pop2_to_hybrid = 0

>hybrid_to_pop1 = 0

>hybrid_to_pop2 = 0

>pop1_to_pop2 = 0

>generations = 20 #How many generations to simulate? 

>samplefreq = 5 #Write result files every 5 generations. Note that generation 0, 1 and 2 will always be written.

>MarkerOutput = Off #Turn off marker output to increase speed. If turned to On, admix’em will output genotypes for each individual at each marker for all the specified generations.

>SampleMate = 20 #During mate choice, how many males on average does each female sample?

>samplegens = samplegens.txt #In addition to generations specified by samplefreq, if this option is present, the program will also output the generation range specified in this file (format example: 100\t150\n)

>kids_per_female_func = Poisson #This can be set to Poisson or left blank. If Poisson, the mean is set to the expected offspring per female given the carrying capacity. If blank, offspring number is normally distributed with the mean being the same as Poisson and variance is 1/4 of the mean.

### The genes file:
This tab-delimited file gives the genomic positions and other information about the focal loci in your simulation. 

Note: this file should not contain all the markers in your simulation, only those under selection and the sex-determining region. 

*IMPORTANT: sort this file in excel by Chromosome and then position! *

*IMPORTANT: different genes must have different genomic coordinates. Genes with exactly the same coordinate results in unpredictable behavior of the program. *

The following columns are required in the genes file:

**name	** - name of the locus, which should be in the format chr[ChromosomeNumber]_[Position in bp]. You can use the excel function CONCATENATE() to automatically create this field from the following two columns.

**Chromosome**	- Chromosome number

**position** - position of gene on the chromosome, in bp

**Allele 1** - Label of allele 1, only one character allowed (for e.g. A). If you are implementing dominance under Mode (below), this allele is by default the dominant allele.

**Allele1val** - the allele's "value" for calculating phenotypes (for e.g. 1), see more detailed descriptions below.

**Allele2**	- Label of allele 2, only one character allowed (for e.g. a). f you are simulating dominance under Mode (below), this allele is by default the dominant allele.

**Allele2val**	- the allele's "value" for calculating phenotypes, see below  (for e.g. 2)

**Mode	**- *Dominant* - the locus will take on the value of the dominant allele. *Additive* - the locus will take on the summation of the values of the alleles; this can allow for flexible implementation of dominance in the phenotypes file (see below). For example, this will result in the value of 2 for an AA genotype, the value of 3 for an Aa genotype, and the value of 4 for an aa genotype.  Each of these genotypes can then be given different fitnesses in the phenotypes file (see below). *Hemizygous* - the genome can never homozygous for the "dominant" allele.

**Dominant Freq Pop1**	- the frequency of the "dominant" allele in pop1 (0-1)

**Dominant Freq Pop2**	- the frequency of the "dominant" allele in pop2 (0-1)

Here is an example of a genes file for a simulation with three loci of interest:

`name chrom position Allele1 Allele1val Allele2 Allele2val Mode Freqal1pop1 Freqal1pop2`

`chr1_10000 1  10000      A       1        a         2   Additive   1.00       0.00`

`chr2_500000 2  500000    B       4        b         8   Additive   1.00       0.00`

`chr10_3000000 10 3000000 A       1        a         0   Hemizygous 0.5         0.5`

Note that sex needs to be specified in the genes file. The sex ratio in the configuration only acts as a filter in generation 0. For a typical XY organism, a sex-determining locus in the gene file could be specified with the following:

`chr10_3000000 10 3000000 A       1       a          0   Hemizygous 0.5        0.5`

The "dominant allele" of this sex-determining locus has the frequency of 0.5 in both parental populations and takes on the value 1. The "Sex" phenotype will evaluate to 1 when the sex determining locus has a "dominant allele". If "Sex" evaluates to non-zeros, the individual will be treated as male, otherwise female. Note that you should specify the "Mode" of the sex-determining locus as Hemizygous, so that only Aa or aa genotypes are created during initialization of parental pops. Environmental sex-determination is also possible by using a rand() function within the Phenotype file when specifying the "Sex" phenotype, i.e. sex-determination need not be genetic.

### Phenotype file
The phenotype file allows you to specify the relationship between genotype and phenotype. This can range from a phenotype controlled by a single locus to phenotypes controlled by genotypes at many loci and environmental variables. The phenotypes formulas can also incorporate complex mathematical rules (see below). 

Two columns are required in this file, the phenotype name and formula.

**Phenotype** - name of phenotype. 

**Formula**  - specify the formula for the phenotype. You can use common mathematical operations such as `+ - * / () pow()` as well as functions such as `sin() cos() exp() sqrt()` etc. **DO NOT** use ` ^ ` for power operation, instead, use the `pow()` function. Formula interpretation is done by a mathematical parser written by Nick Gammon https://github.com/nickgammon/parser.  

The phenotype "Sex" must be included for the sex-determining locus.

Here is an example phenotypes file for selection on only one locus. Using the example genotype values outlined in the previous section for chromosome 1 site 10000, the value of of the AA genotype is 2 (1+1), the value of the Aa genotype is 3 (1+2), and the value of the aa genotype is 4 (2+2). Using these unique numbers to identify each genotype, we can specify fitness for each genotype in the phenotypes file.

`Phenotypes      Formula`

`Trait0  chr1_10000`

`Fitness0        fIs=chr1_10000, if(fIs==2,0.9,if(fIs==3,0.95,if(fIs==4,1,0)))`

`Sex     chr10_3000000`

In this case, the relative fitness of the AA genotype is 0.9 and the locus is codominant.

### Natural selection file and Sexual selection file
Selection is specified in two separate files. The Natural selection file contains information used by the program to calculate an individual's probability of survival. The Sexual selection file contains fitness information for traits or genotypes that affect mating success. They have the same format and thus will be described together.

Three columns are required in these tab-delimited text files:

**Population** - the population to apply this selection rule to. Use the population names you specified in the main configuration. Again, these names are case-sensitive.

**Generation** - Specify when to apply this rule. Use -1 to apply this to all generations. If you specify a positive integer other than 1, then this rule will override all global rules (-1 rules) in that generation.

**Formula** - Formula to calculate overall individual fitness. Similar to in the phenotypes files, any supported mathematical operations can be used. The operation must return a probability between 0 and 1. If fitness is simply dependent on the genotype at chromosome 1 site 10000, and this genotype only affects fitness in the hybrid population, your natural selection file should read:

`Population      Gen     Selection`

`malinche        -1      1`

`birchmanni      -1      1`

`hyb     -1      Fitness0`

Alternatively if fitness is the multiplicative effect of multiple loci under selection, your natural selection might read:

`Population      Gen     Selection`

`malinche        -1      1`

`birchmanni      -1      1`

`hyb     -1      Fitness0*Fitness1*Fitness2*Fitness3`

For sexual selection, the format is identical, except that the value describes the probability of mating instead of the probability of survival. If all females in the hybrid population prefer mating with males with the AA genotype, your sexual selection file might read:

`Population Gen  Selection`

`malinche   -1    1`

`birchmanni -1   1`

`hyb     -1      if(Courter_Trait0==2,0.9,0.5)`

In this case if the randomly selected male from the population has the genotype AA at Trait0 (trait name based on designation in the phenotypes file), he has a 90% probability of mating success. If he has any other genotype, his probability of mating success is 0.5. 

We can also specify sexual selection as a function of the female's phenotype. For example:

`Population Gen  Selection`

`malinche   -1    1`

`birchmanni -1   1`

`hyb     -1      if(My_Trait0==Courter_Trait0,0.9,0.5)`

In this scenario, males have a high probability of mating success if their genotype matches the genotype of the focal female (90%) and lower probability if it does not (50%).

An example of how this might be implemented for sexual selection is through a Gaussian function, such as:

`exp( - pow( Swordlen- 6 , 2)/(2 * pow(1.5,2)))`

This will select the phenotype named "Swordlen" at an optimal value of 6 with the strength of 1.5. 

### Specifying more complex selection and using population variables

In addition to selection being specified as the result of genotypes at different loci, Admixem also supplies a series of individual and population-level variables during runtime that can be used to implement different types of selection, for example learned mate preference and frequency dependent selection. To use the predefined population variables, the variable prefix is used in combination with the trait name. For example, for a trait named Signal in the phenotypes file:

`Dad_Signal` 

refers to the Signal phenotype of the focal individual's father. Using this in the variable name, we can implement sexual selection on the Signal phenotype driven by imprinting. For example:

Sexual selection file
`Population	Gen	Selection`  
`Parent1	-1	if(Courter_Signal == Dad_Signal, 1, 0.3)`  
`Parent2	-1	if(Courter_Signal == Dad_Signal, 1, 0.3)`  
`HybridZone	-1   if(Courter_Signal == Dad_Signal, 1, 0.3)`  

In this scenario, if the sampled male's Signal phenotype, specified using the "Courter_" variable prefix, equals the female's father's Signal phenotype, specified using the "Dad_" variable prefix, that male has 100% mating probability. Otherwise the male has a 30% probability of mating success. 

As above, more complex functions are possible using these variables. For example:

Sexual selection file
`Population	Gen	Selection`  
`Parent1	-1	exp( - pow( Courter_Signal – Dad_Signal , 2)/(2 * pow(1.5,2)))`  
`Parent2	-1	exp( - pow( Courter_Signal – Dad_Signal , 2)/(2 * pow(1.5,2)))`  
`HybridZone	-1   exp( - pow( Courter_Signal – Dad_Signal , 2)/(2 * pow(1.5,2)))`  

In this case, females evaluate the sampled male using a Gaussian function based on the similarity of the sampled male to their paternal phenotype. The "choosiness" (i.e. the slope of the Gaussian function) can be set to lower values (<1.5) to make the females in the population more choosy, or higher values (>1.5) to make the females in the population less choosy. 

Another example of a population level variable is the prefix "Pop_Avg_". To simulate frequency dependent selection on a trait called "Trait0" in the phenotypes file, the following entry could be used in the Natural Selection file:

Natural selection file
`Population	Gen	Selection`
`Parent1	-1	1       exp( - pow( Signal – Pop_Avg_Signal , 2)/(2 * pow(1.5,2)))  `
`Parent2	-1	1       exp( - pow( Signal – Pop_Avg_Signal , 2)/(2 * pow(1.5,2)))  `
`HybridZone	-1 	exp( - pow( Signal – Pop_Avg_Signal , 2)/(2 * pow(1.5,2)))  `

Based on this function, individuals with phenotypes closest to the population mean have the highest fitness.

The following is a list and definitions of available predefined variables in Admixem:


Phenotype prefix	Meaning  
`My_`	 focal individual  
`Courter_`	 phenotype of the male sampled for a potential mating event  
`PopCourter_Avg_`	 population mean of a certain phenotype of all courters (males)  
`PopCourter_Std_`	 population standard deviation of a certain phenotype of all courters (males)  
`PopChooser_Avg_`	 population mean of a certain phenotype of all choosers (females)  
`PopChooser_Std_`	 population standard deviation of a certain phenotype of all choosers (females)  
`Pop_Avg_`	 population mean of a certain phenotype of all individuals  
`Pop_Std_`	 population standard deviation of a certain phenotype of all individuals  
`PrevGenCurrPop_Avg_`	Pop_Avg_ of the previous generation, for use in the current population  
`PrevGenCurrPop_Std_`	Pop_Std_ of the previous generation, for use in the current population  
`PrevGenCurrPopCourter_Avg_`	PopCourter_Avg_ of the previous generation, for use in the current population  
`PrevGenCurrPopCourter_Std_`	PopCourter_Std_ of the previous generation, for use in the current population  
`PrevGenCurrPopChooser_Avg_`	PopChooser_Avg_ of the previous generation, for use in the current population  
`PrevGenCurrPopChooser_Std_`	PopChooser_Std_ of the previous generation, for use in the current population  
`PrevGenPrevPop_Avg_`	If an individual is a migrant from another population, one may be interested in basing its phenotype or preferences on the population it migrated from. This value is the Pop_Avg_ of the previous generation in the original population of an individual. If the individual did not migrate, this takes the same value as PrevGenCurrPop_Avg_  
`PrevGenPrevPop_Std_`	This value is the Pop_Std_ of the previous generation in the original population of an individual. If the individual did not migrate, this takes the same value as PrevGenCurrPop_Std  
`PrevGenPrevPopCourter_Avg_`	This value is the PopCourter_Avg _ of the previous generation in the original population of an individual. If the individual did not migrate, this takes the same value as PrevGenCurrPopCourter_Avg_  
`PrevGenPrevPopCourter_Std_`	This value is the PopCourter_Std _ of the previous generation in the original population of an individual. If the individual did not migrate, this takes the same value as PrevGenCurrPopCourter_Std_  
`PrevGenPrevPopChooser_Avg_`	This value is the PopChooser_Avg _ of the previous generation in the original population of an individual. If the individual did not migrate, this takes the same value as PrevGenCurrPopChooser_Avg_  
`PrevGenPrevPopChooser_Std_`	This value is the PopChooser_Std of the previous generation in the original population of an individual. If the individual did not migrate, this takes the same value as PrevGenCurrPopChooser_Std_  
`Dad_`	Father’s phenotype  
`Mom_`	Mother’s phenotype  

**NEW feature** - You can now refer to parents' phenotypes by using Phe_Mom_PhenotypeName or Phe_Dad_PhenotypeName. This feature now allows simulation of culturally (independent of genes) transmitted traits (memes).

### Running admixem simulations

Once you have generated all the necessary files for simulation, make sure the configuration file, admixem link, phenotypes, genes, markers, recombination, sexual and natural selection files are all in the same directory. Then simply run:

`./admixemp CONFIGURATION_FILE_NAME`   

When the program is finished all results will be written to the folder name specified in the configuration file. If you run the same configuration file multiple times in the same directory, admixem will append the folder name (e.g. "_2") to avoid overwriting results.


### Output files
**Gen[Number of Generation]_genes.txt**
This file has the following format:

`cut -f 1-8 Gen50_genes.txt | tail`

`425431	5	0	416695	416448	-1	ab     0.00000

`425431	5	0	416695	416448	-1	ab`    0.00000

`425432	5	0	416431	416103	-1	Am`    1.00000

`425432	5	0	416431	416103	-1	Am`    1.00000

`425433	5	0	416574	416518	-1	ab`    0.00000

`425433	5	0	416574	416518	-1	Am`    1.00000`

`425434	5	0	416486	416942	-1	ab`    0.00000`

`425434	5	0	416486	416942	-1	Am`    1.00000`

`425436	5	0	416878	416332	-1	Am`    1.00000`

`425436	5	0	416878	416332	-1	ab`    0.00000`

The first column specifies the individual's unique ID, the second column specifies the population ID, the third and fourth columns specify the maternal and paternal IDs. Each chromosome starts with -1 and all the genes are listed in order, with the alleles labeled as specified in the gene file, followed immediately with the real ancestry of that locus using population labels specified in the main configuration file. For example, Am means that this locus has the allele A and the ancestry m. Each individual has two lines, representing the homologous chromosomes. Following the allele label and the ancestry label, the allelic value is given as a float-point number. This number would be identical with the allelic value specified in the genes file, except in the case where there has been mutation that changes the allelic value. The first line is the paternal copy and the second line is the maternal copy.

**Gen[Number of Generation]_markers.txt**
This file has similar format as the gene output file, except that no allelic values are given after each allele label and ancestry label (because no mutation is currently implemented for neutral markers). The two alleles are represented by A and a respectively based on how they were defined in the genes file. Because this file records all markers in the genome, not just genes of interest like Gen[Numer of Generation]_genes.txt, this file can be very large. To suppress this output, set MarkerOutput to Off in the configuration file.

`cut -f 1-10 Gen50_markers.txt | tail`

`425431	5	0	416695	416448	-1	ab	ab	ab	ab`

`425431	5	0	416695	416448	-1	Am	Am	Am	Am`

`425432	5	0	416431	416103	-1	ab	ab	ab	ab`

`425432	5	0	416431	416103	-1	ab	ab	ab	ab`

`425433	5	0	416574	416518	-1	Am	Am	Am	Am`

`425433	5	0	416574	416518	-1	Am	Am	Am	Am`

`425434	5	0	416486	416942	-1	ab	ab	ab	ab`

`425434	5	0	416486	416942	-1	Am	Am	Am	ab`

`425436	5	0	416878	416332	-1	Am	ab	ab	ab`

`425436	5	0	416878	416332	-1	ab	ab	ab	ab`

**Gen[Number of Generation]_phenotypes.txt**
This file contains the same initial columns as the above two files and a header. Phenotypic values and fitnesses are listed for each individual for each trait. For example:

`cut -f 1-8 Gen50_phenotypes.txt | tail`

`425425	5	0	416921	416088	1.0	0.0	19.0`

`425428	5	0	416167	416992	1.0	0.0	19.0`

`425429	5	0	416421	416469	0.9	0.0	14.0`

`425430	5	0	416421	416514	1.0	0.0	15.0`

`425431	5	0	416695	416448	1.0	0.0	16.0`

`425432	5	0	416431	416103	0.9	0.0	14.0`

`425433	5	0	416574	416518	1.0	0.0	15.0`

`425434	5	0	416486	416942	1.0	0.0	19.0`

`425436	5	0	416878	416332	1.0	0.0	15.0`

In this simulation, an epistatic interaction was specified between two genes, such that allelic values of 14 and 18 have a fitness of 0.9 and all other allelic values have a fitness of 1. This can be seen in the output of this simulation file. The fitness of the individual based on this phenotype is given in column 6, column 7 specifies sex, and column 8 specifies the allelic value. When more phenotypes are included in the simulation, their fitnesses and allelic values will also be included in this output file, in the order that the traits are specified in the phenotypes file.

**Gen[Number of Generation]_phenostats.txt**
This file contains the mean and standard deviations for each phenotype in each population. These are listed in the order of Pop, Males and Females. For example:

`tail Gen50_phenostats.txt`

`4	Trait0	14.201[3.00343]	14.0226[2.99202]	14.3696[3.00446]`

`4	Trait1	14.555[2.886]	14.5082[2.81438]	14.5992[2.95144]`

`4	Trait2	15.547[2.88128]	15.5535[2.86173]	15.5409[2.89963]`

`5	Fitness0	0.9625[0.0484123]	0.963022[0.0482745]	0.961972[0.0485456]`

`5	Fitness1	0.9526[0.0360311]	0.950596[0.0359429]	0.954628[0.0360068]`

`5	Fitness2	0.9552[0.0497289]	0.956064[0.049631]	0.954326[0.0498125]`

`5	Sex	0.503[0.499991]	1[0]	0[0]`

`5	Trait0	15.249[2.81123]	15.3817[2.81247]	15.1147[2.80358]`

`5	Trait1	15.506[2.84991]	15.5964[2.82599]	15.4145[2.87101]`

`5	Trait2	15.92[2.83471]	15.9404[2.88487]	15.8994[2.78288]`

For example, looking at the entries for population 5 (5 in the first column), the average fitness based on Trait0 ("Fitness0") is 0.9526 for the population, with a standard deviation of 0.0484123. The next two entries on this line give the values for males and females respectively. If we look at the population 5 entry for this trait ("Trait0"), we see that the average allelic value for this trait is 15.249 with a standard deviation of 2.81123. 

**Gen[Number of Generation]_natselprobdump.txt**
This file contains information on each individuals overall fitness and whether that individual survived to reproduce.

`tail Gen15_natselprobdump.txt`   
`0	54562	50908	3	50306	3	0.750000	1`  
`0	54563	50789	3	50560	3	0.562500	1`  
`0	54564	49982	3	51198	3	0.750000	0`  
`0	54565	50527	3	49909	3	0.765625	1`  
`0	54566	50379	3	49989	3	0.375000	0`  
`0	54567	49898	3	50810	3	0.586182	1`  
`0	54568	50782	3	51203	3	0.750000	0`  	
`0	54569	49955	3	49849	3	1	1`  
`0	54570	50900	3	50968	3	0.574219	0`  	
`0	54571	50320	3	50656	3	1	1`  

Looking at the first entry printed from this file, we can see that this individual's id is 54562, its paternal id is 50908, the original population of the father is population 3, the maternal id is 50306, and the original population of the mother is population 3. The last two entries in each line contain total individual fitness (in this case 0.750000) and whether the individual survived (0 for no survival and 1 for survival).

**Exporting to admixmap**
You can use admixem export a simulated data set to admixmap. Make sure that php is installed, you have added the export php scripts (under scripts/ and also the bin/ folders in the source directory) in $PATH, and that php.exe is in your $PATH. Simply run admixem from the folder in which the simulation was performed and select option 2:

`./admixemp`

`What do you want to do? 0 - Cancel,  1 - Generate markers, 2 - Export simulated results, 3 - Simulation:`

The program will prompt you to answer a series of questions:

`Enter simulation configuration file name:  `  
`Which generation to sample? :  `  
`Which replicate to sample? :  `  
` Export to folder :  `  
` How many markers to sample? max: 10000 :  `  
` Random Seed? 0-1 :  `   

The program will generate the specified results folder and output all files necessary for admixmap analysis there.

**Note** for export to work, make sure you ran the initial simulation with the option MarkerOutput = On, and that there are individuals in the parental populations in the generation you wish to sample.

###Optional files - the samplegens file

This file lets you specify specific generations to output results for. This is useful if you do not want to waste disk space on intermediate generations. This tab-delimited file can contains multiple lines, each with 1 or 2 columns. For example:

>21

>23

>45    49

This file will make the program sample generation 21, 23 and 45-49, in addition to generations specified by the samplefreq parameter. Note that generations 0, 1 and 2 are always output. 

##Disable output for first 3 generations

By default, admixem always write initial generations 0-2. If you do not need this, you can turn them off to save time by using the `DisableOutputForFirst3Gens = yes` option.

##Optional files - the gene mutations file:

This tab-delimited file gives the genomic positions and other information about the focal loci in your simulation for which you want to allow mutation.
 
*IMPORTANT: the first three columns of this file need to exactly match the gene file. The loci also need to be listed in order for the program to function correctly. *

There is a long and short line format. For the SHORT format, the following columns are needed:

**name** - should be in the format chr[ChromosomeNumber]_[Position in bp]. You can use the excel function CONCATENATE() to automatically create this field from the next two columns.

**Chromosome** - Chromosome number

**position** - position of gene, in bp

**Mutation Prob** - The probability of mutation of this locus on one haplotype per meiosis. 

**Lower** - Lowerbound of the genic value of an allele at this locus

**Upper** - Upperbound of the genic value of an allele at this locus

**Formula** - the new allelic value of this locus will be determined by this formula. There are several approaches to implementing mutation with a formula. One useful approach is to use the rand([upper]) function to generate a random number from 0-[upper], and then rescale this to the desired value. The predefined variable CurrVal holds the current genic value. For example, `CurrVal+(rand(200)/100-1)*3` will add or subtract a random number between [-3, 3] to the current allelic value if a mutation occurs.

For the LONG format, you can further specify what population and generation range you want mutation to occur in:
name - Same as SHORT format.

**Chromosome** - Same as SHORT format.

**position** - Same as SHORT format.

**Population** - Name of the population to apply rule to. Specially !ANYPOP means apply to all pops. !ANYPOP is default for the SHORT format.

**StartingGen** - apply rule starting from what generation (inclusive), -1 means apply to all generations.

**EndGen** - apply rule starting until what generation (inclusive).

**Mutation Prob** - Same as SHORT format.

**Lower** - Same as SHORT format.

**Upper** - Same as SHORT format.

**Formula** - Same as SHORT format.

### Other options - simulating the mitochondria or Y-chromosome ###

To simulate a mitochondrial marker (or non-recombinant Y chromosome), several changes are required to the marker file and recombination file. These files are generated automatically (see above). 

The marker file has the following header:

`HaploidChromosomeNum = 3`

`RandomSeed = 0.3`

`Pop1AvgAlleleFreq = 1`

`Pop1AvgAlleleFreqStdev = 0`

`Pop2AvgAlleleFreq = 1`

`Pop2AvgAlleleFreqStdev = 0`

Below this header, specific entries are listed for each chromosome: 

`:chr 1	len = 2.3e+07	centromere = 2.3e+07	paternaltransbias = 0.5`

The last parameter "paternaltransbias" refers to the probability of transmitting the paternal chromosome into gametes. By default this is 0.5, meaning that paternal and maternal chromosomes are equally likely to be passed into gametes. When this is set to 0, only the maternal copy will be passed into gametes. This can simulate the mitochondrion:

`:chr 1 len = 2.3e+07 centromere = 2.3e+07 paternaltransbias = 0`

To repress recombination in this chromosome, the recombination file should be changed so that recombination probabilities are 0:

`:chr 1  `
`:ExpectedMaleRecPerMeiosisArm1 = 0  `
`:ExpectedMaleRecPerMeiosisArm2 = 0  `
`:ExpectedFemaleRecPerMeiosisArm1 = 0  `
`:ExpectedFemaleRecPerMeiosisArm2 = 0  `

Finally, in the phenotypes file, you should add a _a2 suffix to the locus name, such as chr1_position_a2 refers to the maternal locus in the phenotype definitions. For example:

Phenotypes file entry:
`Phenotypes 	Formula`  
`MitoTrait		chr1_98992_a2`  

Use the _a1 suffix to refer to the paternal locus, for example when simulating a non-recombining Y chromosome.

### Examples - simulating underdominance ###
To simulate underdominant selection, as might be expected for a chromosomal inversion, we want to exert selection on any heterozygous genotype. To achieve this, we specify the location of the inversion in the genes file:
 
Genes file entry:
`name chrom position Allele1 Allele1val Allele2 Allele2val Mode Freqal1pop1 Freqal1pop2`  
`chr1_10 1      10      A         1        a         2   Additive   1.00       0.00`  

To implement selection only on heterozygotes, we use the allele values specified in the genes files. The value of a heterozygote (Aa) is the sum of each of the allele’s values (1+2). This value can be used to specify selection only on heterozygotes in the phenotypes file. In the following statement, selection (s) is set at 0.1 and fitness is defined as 1-s if the genotype is heterozygous (3) and 1 in all other scenarios.

Phenotypes file entry:
`Phenotypes Formula`  
`Trait0	ch1_10`  
`Fitness0	s=0.1, if(chr1_10==3,1-s,1)`  

Finally, we use the fitness file entry to specify that total individual fitness is completely dependent on the genotype at the inversion.

Natural selection file entry:
`Population Gen  Selection`  
`species1  -1    Fitness0`  
`species2  -1   Fitness0`  
`hybrid     -1      Fitness0`  

### Examples - simulating epistasis ###
To simulate a negative epistatic interaction, we need to specify an interaction between genotypes at two loci. To do this, we first need to define two genes in the genes file. In order to model selection on genotype combinations, we need to represent each possible genotype with a unique numerical value. We do this by giving each allele a unique value based on powers of 2 (2, 2^0, 2^1 etc.) in Allele1val and Allele2val entries:

Genes file entry:
`name chrom position Allele1 Allele1val Allele2 Allele2val Mode Freqal1pop1 Freqal1pop2`  
`chr1_10 1      10      A         1        a         2   Additive   1.00       0.00`  
`chr2_5  2      5       B         4        b         8   Additive   1.00       0.00`  
 
To simulate a classic recessive Bateson-Dobzhansky-Muller incompatibility that acts on an interaction between the A allele and the b allele, we want to define selection on the genotype AAbb in the phenotypes file. Given the allele values we assigned in the genes file we can uniquely target the AAbb genotype combination with value 18 (1+1+8+8). 

Phenotypes file entry:
`Phenotypes Formula`  
`Trait0	ch1_10+chr2_5`  
`Fitness0	s=0.9, if((chr1_10+chr2_5)==18,1-s,1)`  

As before, we specify the total fitness of the individual as dependent only on the genotype at the negative epistatic interaction.

Natural selection file entry:
`Population Gen  Selection`  
`species1   -1    Fitness0`  
`species2  -1   Fitness0`  
`hyb     -1      Fitness0`  

Another approach is to define the fitness function directly with a conditional statement in the natural selection file instead of the phenotypes file, for example:

`Population Gen  Selection`  
`species1   -1    Fitness0`  
`species2  -1   Fitness0`  
`hyb 	-1	s=0.9, if(Trait0==18,1-s,1)`  

### Examples - simulating sex-limited traits ###

It is straightforward to simulate traits that are only expressed in one sex (the special case of sex chromosome linkage, rather than sex limitation, is discussed below). First the sex-determining locus must be specified in the genes file. Note that in the following example, the sex-determining locus is chr2_10, and females take the value 0 while males are 1:

Genes file entry:
`name chrom position Allele1 Allele1val Allele2 Allele2val Mode Freqal1pop1 Freqal1pop2`  
`chr1_10 1      10      A         0.5        a         2   Additive   1.00       0.00`  
`chr2_10 2      10      S         1          s         0   Hemizygous 0.50       0.50`  

Using these allele values, a trait only expressed in males can be specified in the phenotypes file as the product of chr2_10 and chr1_10 (note that there are many other possible approaches): 

Phenotypes file entry:
`Phenotypes 	Formula`  
`MaleLimTrait	chr2_10 * chr1_10`  
`Sex   		chr2_10`  

In this definition, females will always have the trait value of 0. Males with the population 1 genotype will have a value of 1*(0.5+0.5)=1 using the definition in the phenotype file, males in population 2 will have a value of  1*(2+2)=4, and F1 hybrid males will have a value of 1*(2+0.5)=2.5. These unique trait values can be used to exert selection in the natural and sexual selection files.