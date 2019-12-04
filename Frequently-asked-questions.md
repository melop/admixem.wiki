# Why the recombination pattern looks weird?
Make sure you set centromere = chromosome length in the markers file. This parameter was there for legacy reasons and will messed up the recombination if set to a different number. If you use the program to generate the marker files, then this should be automatically set for you.

# Selection rules are not applied at the expected generation.
Please put the default selection rules (Generation = -1) at the end of the file, after other rules. For example, the rule only meant for generation 5 should be stated before the rule for generation -1. 