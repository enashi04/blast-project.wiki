# Ballast composition

Ballast consists of several C files, each containing functions to run the Ballast program

## addprofils.c

The "loadHSP.c" file is a C language source code file. It contains a function "addprofils()" that takes two double pointer arguments and an integer argument as input, and adds the corresponding elements of the two input arrays. The result is stored in the first input array.

Function Name: addprofils()

Arguments:
* double *profil1: pointer to the first double array.
* double *profil2: pointer to the second double array.
* int length: integer length of the arrays.
* Return Value: none
* Functionality: This function adds the corresponding elements of two input arrays and stores the result in the first input array.
## ballast.c (executable)

## consmotif.c

The "consmotif" function is a C language implementation that takes a Motif structure, a character sequence, an integer offset, and two float weights as input. The function then modifies the profile of the input Motif structure based on the given parameters.

Function Name: consmotif()

Arguments:
* Motif *motif: pointer to a Motif structure.
* char *seq: pointer to a character sequence.
* int offset: integer offset.
* float weight: float weight.
* float maxweight: float maximum weight.
* Return Value: none
* Functionality: This function modifies the profile of the input Motif structure based on the given parameters.

## consseq.c

The "consseq" function creates a formatted FASTA sequence from a pattern profile, keeping only residues with a positive value in the profile. The FASTA sequence is then written to an output file.

Function name : consseq()

Arguments:

* double *profile: a pointer to the input pattern profile
* int length : the length of the profile
* char *filename : the name of the output file where the FASTA sequence will be written
* char *conserved : an array of characters containing the residues kept in each position of the profile
* The function returns nothing.

The function starts by deriving the name of the sequence file from the name of the output file by adding the extension ".csq". Then the sequence is written to the FASTA sequence file by traversing the pattern profile and writing the corresponding residue to the file if it is positive, otherwise by writing an "x". The maximum length of each line of the FASTA sequence is 50 characters.

## countmatches.c

The "countmatches" function counts the number of matching words in a sequence. It takes as input a pointer to the first SimPrf structure in a chained list and returns the total number of matches in the list.

The function uses a while loop to go through the chained list, adding the number of matches of each SimPrf structure to the variable n. It then returns the final value of n.

## extractmotifs.c

The extractmotifs function is a C function that extracts motifs from a profile. It takes in a profile, its length, and a table of conserved residues found in any HSP. The function then extracts motifs from the profile by iterating over the profile values and identifying regions where the profile values are non-zero. For each such region, the function calculates a score based on the profile values and adds it to the list of extracted motifs if the score is above a threshold value.

The extracted motifs are stored as linked list elements of the Motif struct, which contains information such as the beginning and end positions of the motif, the score of the motif, and the peak position of the motif. The function returns a pointer to the first element of the linked list.

The function includes debugging statements that can be enabled by defining the DEBUG macro before including the header files. It also includes a MINSCORE macro that defines the minimum score required for a motif to be added to the list of extracted motifs.

Overall, the extractmotifs function is a key component of this program to identify conserved motifs.

## filter.c

This file is a program in C language which contains a function named "filter". This function takes two strings as input: "seqhsp" and "seq". The string "seqhsp" is an alignment sequence of type BLAST HSP (High-scoring Segment Pair) and "seq" is the reference sequence.

The "filter" function implements a filtering algorithm that aims at eliminating the sub-sequences of "seqhsp" that are of low complexity and therefore potentially uninformative. 

To do this, the function computes for each position i of "seqhsp" a window centered on i of length 2*DEMIFEN (where DEMIFEN is defined as a constant equal to 3) and searches for the simplest subsequence in this window. 

The simplicity of a subsequence is determined by a complexity measure that is the sum of the squares of the frequencies of the amino acids that compose it. If this complexity measure exceeds a certain threshold THRESHOLD (also defined as a constant equal to 29), the simplest subsequence is removed by replacing it with 'x' characters in the string "seq". 

If the total length of all deleted subsequences exceeds a certain threshold LSEUIL (calculated as one third of the length of the string "seqhsp"), then the whole alignment is considered uninformative and rejected.

## freesbjmotifs.c

The "freesbjmotifs" function is a C function that frees the memory allocated to a linked list of Subject motif structures. The function takes a pointer to the first element of the linked list as its input and traverses the list, freeing the memory of each element one by one until it reaches the end of the list.

The Subject motif structure is defined in the "types.h" header file and contains information about a motif in a subject sequence. The function uses two pointers, "sbjmot" and "prev", to keep track of the current and previous elements in the linked list. The memory for the current element is freed using the "free" function from the standard library, and the "sbjmot" pointer is moved to the next element in the list.

Once the end of the list is reached, the memory for the last element is freed, and the function returns. This function is useful in preventing memory leaks in programs that use linked lists, as it ensures that all memory allocated to the list is properly freed when the list is no longer needed.

## gcgcheck.c
## getargs.c
## getsbjmotifs.c
## handlegaps.c
## initres.c
## maskprofil.c
## mhalign.c
## overlap.c
## printheader.c
## printmsf.c
## printnicedouble.c
## printqueryseq.c
## printstats.c
## printusage.c
## profilBuilding.c
## profilplot.c
## readmask.c
## readprofil.c
## redundout.c
## riseup.c
## scalaire.c
## showmotifs.c
## smoothprofil.c
## sortbyegdb.c
## sortbysc.c
## stjsp.c
## substring.c
## trimprofil.c
## trimprofilext.c

