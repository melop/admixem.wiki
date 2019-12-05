The aim of this program is to allow users to simulate admixture with selection and recombination, but this program can also be used as a general purpose population simulator. The capabilities of this program include simulating realistic genetic architectures (recombination, chromosomal structure, realistic number of markers genome wide, linkage markers loci), complex selection including natural and sexual selection, frequency dependent selection, indirect genetic effects and demographic processes including migration and bottlenecks. A strength of this program is the ability to specify selection based on any mathematical operation, allowing flexibility without requiring user reprogramming. It is realistic to simulate populations with ~10,000 individuals with complex selection for thousands of generations, using **multiple CPU cores**. Our simulation shows that when selection is complex, the performance improvement scales linearly with the increase of core numbers.

If you use this program, please cite our publication:

**Cui, R., Schumer, M., & Rosenthal, G. G. (2016). Admix’em: a flexible framework for forward-time simulations of hybrid populations with selection and mate choice. Bioinformatics, 32(7), 1103-1105.**

The program is **empiricist-minded**, such that selection must act through phenotypes. Users cannot directly impose selection based on genetic composition of simulated individuals (i.e. "hybrid index"), but can instead do this indirectly through specifying genetically coded phenotypes. Admix'em doesn't directly simulate a controlled cross in the lab. However, users can take advantage of a combination of different selection rules to simulate this process. 

For instance, if users want to produce only F1 individuals in the hybrid population, one can use the natural selection rules to kill off all males of parental 1 and all females of parental 2 to force heterospecific mating. Alternatively, one can also use the sexual selection file to force females of a particular parental species to only mate with heterospecifics in the hybrid population. Flexibility provided by Admix'em should give users different solutions to the same problem.

A unique strength of Admix'em is the ability to simulate indirect genetic effects, such as sexual imprinting. Simulating cultural evolution (memes) is also possible, allowing exploration of complex interactions between genetic and non-genetic effects during evolution. 

Admix'em is driven by a set of configuration files, please read the [documentation](/melop/admixem/wiki/Admixem---a-general-framework-for-simulating-admixture-process-with-selection).

An [FAQ](/melop/admixem/wiki/Frequently-asked-questions) is updated to reflect questions mostly asked by users. Some of these turned out to be bugs that were fixed in the latest release. So make sure you download the latest code and make it on your system.

For questions, please contact Rongfeng Cui rcui (at) age.mpg.de