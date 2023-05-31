# OBJECTIVE

The main goal of BRISTOOL is to enrich the blast data and convert it into a more readable file type (JSON).

> You can find the code of BRISTOOL [here](https://github.com/enashi04/blast-project/blob/e57c5a5908f1251c23defdb6afe7eae8558ded1b/BRISTOOL/README.md)

Here are the different files present to realize BRISTOOL : 

## [bristool.c](https://github.com/enashi04/blast-project/blob/e57c5a5908f1251c23defdb6afe7eae8558ded1b/BRISTOOL/code/bristool.c)

The file contains the main function that performs a BLAST processing on an XML file using several included files and functions.

This program reads an XML file containing a BLAST output and extracts specific information from it, according to user preferences. The program takes input parameters from the command line and then prompts the user to select which information they want to display. If the user selects the "silver" mode, they will be presented with a list of options to choose from. Once the user has made their selections, the program extracts the requested information and outputs it to a file or to the console.

## [options.c](https://github.com/enashi04/blast-project/blob/e57c5a5908f1251c23defdb6afe7eae8558ded1b/BRISTOOL/code/options.c)

This C code provides some functions to parse the command-line arguments passed to the program. The code is contained in a file called options.c and it includes a header file options.h and another header file log.h for logging purposes.

The code includes the following functions:

### void help(char **argv): 

This function displays help about how to use the program when the user requests it by passing -h or help as the first argument.

### char *modeChoice(int argc, char **argv, char *name): 
This function retrieves the mode name passed as argument by the user with -m. The mode can be one of bronze, silver, or gold. The function returns the name of the mode as a string.

### char *outputName(int argc, char **argv, char *name): 
This function retrieves the name of the output file passed as argument by the user with -o. The output file name must have the extension .json. The function returns the name of the output file as a string.

### invalidOptions(int argc, char **argv): 
This function checks if any invalid option was passed by the user. If an invalid option is found, the function displays an error message and exits the program.

### char *inputRecovery(int argc, char **argv, char *inputName): 
This function retrieves the name of the input file passed as argument by the user. The input file must have the extension .xml. If the input file has the extension .json, the function displays a warning and returns "stdin.xml" as the name of the input file. If the input file has an extension different from .xml or .json, the function displays an error message and exits the program.

_The functions use the logging functions INFO, WARNING, ERROR, and FATAL defined in the log.h header file to display information, warnings, errors, and fatal errors, respectively._

## [parameters.h](https://github.com/enashi04/blast-project/blob/e57c5a5908f1251c23defdb6afe7eae8558ded1b/BRISTOOL/code/parameters.h)

The parameters.h header file contains some constants and data structures used in the program.

Constants:

* MIN_SIZE: the minimum size for a string.
* MAX_SIZE: the maximum size for a string.
* MAXI_SIZE: the maximum size for a lineage.
* FILE_SIZE: the size of the taxonomy.dat file.
* SPECIES_SIZE: the maximum taxid number for a species.
* EXTRA_SIZE: the maximum number of characters in the output file.

Defines:

* FICHIER: the name of the taxonomy.dat file.
* BLAST_FILE: the name of the output file of a BLAST search.
* BALLAST_ACCESS: the path to the ballast executable.

Data structures:

* SpeciesInfo: a structure representing information about a species, containing:
   * name: the name of the species.
   * parentid: the taxid of the parent.
   * rank: the rank of the species in the taxonomy.
* FillSpeciesInfo: a structure representing information about a species, containing:
   * name: the name of the species.
   * rank: the rank of the species in the taxonomy.
   * lineage: the lineage of the species.
   * id: the taxid of the species.

## [blastInfo.c](https://github.com/enashi04/blast-project/blob/e57c5a5908f1251c23defdb6afe7eae8558ded1b/BRISTOOL/code/blastInfo.c)

blastInfo.c is a C source code file that contains functions used to extract information from a BLAST XML output file. This file is included in the blastInfo module.

### void blastVersion(xmlNode *node)

This function takes an xmlNode object as input, which represents a node in an XML file parsed with the libxml2 library. It extracts the value of the BlastOutput_version element and prints it to the output file in JSON format.

### void blastDB(xmlNode *node)

This function takes an xmlNode object as input. It extracts the value of the BlastOutput_db element and prints it to the output file in JSON format.

### char *getQuerySpeciesName(char *query_Species)

This function takes a string representing the name of the query species as input. It extracts the name of the query species from the input string and returns it as a new dynamically allocated string.

### char *getQuerySpeciesID(char *query_Species)

This function takes a string representing the name of the query species as input. It extracts the taxonomic ID of the query species from the input string and returns it as a new dynamically allocated string.

### void displayQuerySpecies(char *query_species)

This function takes a string representing the name of the query species as input. It extracts the taxonomic ID and name of the query species using the getQuerySpeciesID and getQuerySpeciesName functions, respectively, and prints them to the output file in JSON format.

### char *getRank(char *line)

This function takes a string representing a line in a BLAST taxonomy output file as input. It extracts the taxonomic rank of the species from the input line and returns it as a new dynamically allocated string.

### char *getQuerySpeciesId(char *species, char *buffer)

This function takes two strings as input: species represents the name of the query species, and buffer is a string containing the contents of a file taxonomy.dat. It extracts the taxonomic ID of the query species from the taxonomy.dat file using the species name and returns it as a new dynamically allocated string.

## taxonomy.dat

Taxonomy.dat is a database file containing information on the classification and taxonomy of organisms. It is used in bioinformatics to aid in the identification of organisms based on their DNA or protein sequences.

The taxonomy information is organized into a hierarchy, with each level of the hierarchy corresponding to a rank, such as kingdom, phylum, class, order, family, genus, and species. Each taxonomic unit is assigned a unique identifier called a taxid, which can be used to retrieve information on that unit from the database.

The file contains information on over two million named species, as well as additional information on unnamed organisms, such as environmental samples and metagenomic sequences. It includes taxonomic classifications for all three domains of life (Archaea, Bacteria, and Eukarya) as well as viruses and other small genetic elements.

## [fillStructure.c](https://github.com/enashi04/blast-project/blob/e57c5a5908f1251c23defdb6afe7eae8558ded1b/BRISTOOL/code/fillStructure.c)

The function fillStructure() reads a file called "taxonomy.dat" and fills a structure called "SpeciesInfo". This function takes the file buffer as an input and returns a pointer to the filled structure.

The structure "SpeciesInfo" contains information about different species, such as their names, IDs, and parent IDs. The function reads the input file line by line, and for each line, it extracts the required information and fills the structure accordingly.

The code starts by allocating memory for the output structure using the malloc function. Then, it uses the strtok function to extract the first line of the file buffer, which is skipped since it only contains the header of the file.

Next, a loop is initiated that iterates over the number of species defined by the constant "SPECIES_SIZE". For each iteration, the function extracts the required information from the current line using the sscanf function, which reads formatted data from a string.

After that, the function converts the ID of the species from a string to an integer using the atoi function. If the ID of the species matches the index of the current iteration, the function proceeds to extract the parent ID of the species from the line by iterating over the characters of the line and counting the number of tab characters. Once the ninth tab character is encountered, the function extracts the parent ID of the species from the remaining characters of the line.

Finally, the function fills the current position of the output structure with the extracted information and moves to the next line of the file buffer.

If the ID of the species does not match the index of the current iteration, the function fills the current position of the output structure with empty values.

## [hashmap.c](https://github.com/enashi04/blast-project/blob/e57c5a5908f1251c23defdb6afe7eae8558ded1b/BRISTOOL/code/hashmap.c)
hashmap.c is a C file implementing a hash map data structure

### unsigned int hash(const char *key)
This function hash is used to calculate the index of the array where the key-value pairs will be stored. The hash function takes a key (a string) as input and returns an unsigned integer, which represents the index of the array. This function uses a simple hash algorithm that iterates over the characters in the key string and uses the multiplication by 31 to create a hash value. The multiplication by 31 is used because it can be implemented efficiently using a simple bit shift. Finally, the hash value is reduced to the size of the array by taking the modulo operation with the constant SPECIES_SIZE.

### void insert(Hashmap *hashmap, const char *key, int value)
This function insert is used to insert a new key-value pair into the hash map. The function takes three arguments: a pointer to the hash map structure hashmap, a key (a string) and a value (an integer). First, the function calculates the index of the array where the key-value pair will be stored using the hash function. Then, the function searches for the element corresponding to the given key in the linked list of elements stored at the index of the array. If the key already exists, the function updates its value and returns. Otherwise, the function creates a new element, initializes it with the key and value, and adds it to the head of the linked list.

### void insert_othername(Hashmap *hashmap, const char *name, const char *value)
This function inserts a new key-value pair into the hashmap, where the key is the other name of a species and the value is the species ID. This function is called by the createHashMap function (described below) to populate the hashmap with other names of species.

### Hashmap *createHashMap(char *buffer)
a function that creates a new hashmap and populates it with key-value pairs, where the key is the name of a species and the value is the species ID. This function takes a buffer as input, which is a string containing the data to be added to the hashmap. The format of the data is assumed to be a tab-separated file with the following columns: ID, Kingdom, Phylum, Class, Order, Family, Genus, Species, and Other Names.

### int get(Hashmap *hashmap, const char *key)
The get function retrieves the value associated with a given key in the hashmap. It first computes the index of the key using a hash function and then searches for the key in the linked list of entries at that index. If the key is found, the corresponding value is returned. Otherwise, -1 is returned to indicate that the key is not in the hashmap.

## [makebuffer.c](https://github.com/enashi04/blast-project/blob/e57c5a5908f1251c23defdb6afe7eae8558ded1b/BRISTOOL/code/makebuffer.c)

char *makebuffer(char *buffer)
This function reads a taxonomy file and stores its contents in memory. It takes a filename as input and returns a character buffer that contains the contents of the file. The functions in lineage.c use several data structures and functions defined in other files, including log.h, lineage.h, blastInfo.h, and fillStructure

## [lineage.c](https://github.com/enashi04/blast-project/blob/e57c5a5908f1251c23defdb6afe7eae8558ded1b/BRISTOOL/code/lineage.c)

lineage.c is a C file that contains functions to create and manipulate lineages of species. This file is part of a larger software system that analyzes genetic sequences and produces data and reports.

### char *getLineage(SpeciesInfo *speciesInfo, char lineage[MAX_SIZE], int id)
This function takes a SpeciesInfo structure, an integer taxid, and a character array lineage as input. It recursively retrieves the lineage of the species with the given taxid and stores it in the lineage array.

### char *createLineage(SpeciesInfo *speciesInfo, char *species, Hashmap *hashmap)
This function takes a SpeciesInfo structure, a character array species, and a Hashmap structure as input. It creates a lineage for the given species by calling the getLineage function, and then adds information about the parent species to the lineage.

## [extractmotifs.c](https://github.com/enashi04/blast-project/blob/e57c5a5908f1251c23defdb6afe7eae8558ded1b/BRISTOOL/code/extractMotifs.c)
extractmotifs.c is a C source file that contains the implementation of the function getMotifs(). This function takes a string representing a file as an input and returns a string in JSON format that contains information about motifs found in the file.

The function first reads the contents of the file into a string and uses strtok() to extract each line. The first line is discarded since it is assumed to contain column headings. The remaining lines are processed one by one to extract the relevant information about motifs.

The information is extracted using sscanf() which reads data from the line according to a specified format string. The format string uses format specifiers to indicate the type and position of the data to be extracted. In this case, the line is assumed to have the format "pdebut - pfin:motifs:score", where pdebut and pfin are position values, motifs is the sequence of nucleotides or amino acids, and score is a numerical value indicating the significance of the motif.

For each line, the function creates a JSON object that contains the extracted information about the motif. The object has three fields: "position", "motif", and "score". These fields correspond to the values extracted from the line using sscanf(). The JSON object is constructed by concatenating strings using strcat() and realloc() to resize the memory allocated to the createJSON string as needed.

Finally, the function adds the JSON objects for each motif to an array and returns the array in string format. The resulting string is a JSON object that contains an array of objects, where each object describes a motif found in the input file.

## [retrieveInfo.c](https://github.com/enashi04/blast-project/blob/e57c5a5908f1251c23defdb6afe7eae8558ded1b/BRISTOOL/code/retrieveInfo.c)
### void blastOutPut_iteration(xmlDoc *fichier, char *mode, char *buffer, char tabInfo[13][2][20])

This function is used to extract information from a given XML file and convert it into JSON format. Specifically, it takes an XML file that contains output from a BLAST (Basic Local Alignment Search Tool) analysis and extracts relevant information such as the query name, query length, and iteration number. It then creates a JSON file containing this information along with additional information about the analysis.

Parameters:

* xmlDoc *fichier: a pointer to the XML document that contains the BLAST output
* char *mode: a string that indicates the mode of the BLAST analysis (e.g., "gold")
* char *buffer: a character buffer that contains the content of the XML file
* char tabInfo[13][2][20]: a 3-dimensional array used to store additional information about the analysis

The function begins by initializing some variables and getting the BLAST version and database information from the XML file. It then creates a structure to store species information and a hashmap to store the structure. If the mode is "gold," the function converts the XML file to a BLASTP file.

The function then begins iterating through the XML nodes and extracts relevant information. If the current node is "BlastOutput_iterations," the function iterates through its child nodes and extracts information for each iteration.

For each iteration, the function extracts the query definition, iteration number, and query length. It then displays the species name and calls another function to extract information about each hit in the iteration.

Finally, the function frees any memory that was allocated during its execution.

### void node_Iteration(xmlNode *node, char *mode, SpeciesInfo *speciesInfo, int query_length, FillSpeciesInfo *fillInfo, Hashmap *hashmap, char tabInfo[13][2][20], char *iteration_num)

The node_Iteration function is a C function that takes in a pointer to an xmlNode struct, a string mode, a pointer to a SpeciesInfo struct, an integer query_length, a pointer to a FillSpeciesInfo function, a pointer to a Hashmap struct, a 2-dimensional character array tabInfo, and a string iteration_num. The purpose of this function is to iterate over the subnodes of the given xmlNode struct and extract information from the "iteration_hits" and "Hit" nodes.

The function first prints a JSON key "hits": [ to an output file. It then iterates over the subnodes of the given xmlNode struct using a for loop, checking if the current node is the "iteration_hits" node. If it is, the function then iterates over the subnodes of the "iteration_hits" node using another for loop, checking if the current node is the "Hit" node. If it is, the function calls the node_HSP function to extract information from the HSP (high-scoring segment pair) node.

After the iteration is complete, the function prints a closing bracket to the output file. If the mode argument is "gold", the function performs additional processing to extract motifs from a BLAST file using the BALLAST_ACCESS tool. The extracted motifs are then printed to the output file in JSON format. If the mode argument is not "gold", the function simply prints a closing bracket to the output file to close the iteration JSON object.

### char *getHitAccession(xmlNode *node)

getHitAccession is used to extract the hit accession from an XML node.

The function takes an XML node as input and searches for the child node with the name "Hit_accession". If found, the function extracts the content of the node using xmlNodeGetContent and returns it as a string.
If the child node with the name "Hit_accession" is not found, the function returns a NULL pointer.
The second function is named "getSpecies" and is used to extract the name of the species from an XML node.

### char *getSpecies(xmlNode *node, char *fragment)

The function takes an XML node as input and searches for the child node with the name "Hit_def". If found, the function extracts the content of the node using xmlNodeGetContent and stores it in a char pointer called content.

The function then checks if content contains the words "fragment" or "partial". If it does, it sets the value of the fragment parameter to "yes".
The function then searches content for the substring enclosed in square brackets ([ and ]) and extracts the name of the species from it. The name of the species is returned as a char pointer.

If content does not contain a substring enclosed in square brackets, the function searches for the substring "OS" followed by "OX" and extracts the name of the species between these substrings. The name of the species is returned as a char pointer.

### void getHSP(xmlNode *node, const char *name)
The getHSP function is a C function that is used to extract information from an XML file. The information is then output to a JSON file. The function takes two parameters: node and name.

node is a pointer to the current node in the XML tree. name is a string that represents the name of the XML element that the function is looking for. 

The function first creates a label string by copying the name parameter and removing the first 4 characters. This is done because the first 4 characters of the name parameter are not used in the output (Hsp_).

The function then checks if the name parameter matches the name of the current node in the XML tree. If there is a match, the content of the node is extracted using the xmlNodeGetContent function and output to the output file stream in JSON format.

Overall, the getHSP function is a useful utility function that simplifies the process of extracting information from an XML file and outputting it to a JSON file.

### void node_HSP(xmlNode *node, char *mode,int query_length, SpeciesInfo *speciesInfo, FillSpeciesInfo *fillInfo, Hashmap *hashmap, char tabInfo[13][2][20])
node_HSP is a function that processes an XML node representing a Blast HSP (high-scoring segment pair) and extracts information about the hit accession, fragment, and species. It also retrieves taxonomic information about the species from a Hashmap and generates output in JSON format.

The function takes the following arguments:

* node: a pointer to an xmlNode struct representing the current HSP node in the XML tree.
* mode: a string specifying the output mode ("bronze", "silver", or "gold").
* query_length: an integer representing the length of the query sequence.
* speciesInfo: an array of SpeciesInfo structs containing taxonomic information about the species.
* fillInfo: an array of FillSpeciesInfo structs that will store information about the species encountered in the HSPs.
* hashmap: a pointer to a Hashmap containing taxonomic information about the species.
* tabInfo: a 13x2 array of strings that contains information about which taxonomic information to include in the output.

The function starts by retrieving the hit accession and species information from the XML node. It then iterates through the children of the node, looking for a child node with the name "Hit_hsps". If such a node is found, it iterates through its children looking for a node with the name "Hsp". For each such node, it first checks if the hit accession is empty, and if so, sets it to the current hit ID. It then retrieves the taxonomic ID of the species from the Hashmap and generates a JSON object representing the species, including its name, taxonomic ID, and rank.

If the tabInfo array indicates that the lineage of the species should be included in the output, the function calls the createLineage function to generate a string representing the lineage of the species, and adds it to the JSON object.

If the fillInfo array is empty, the function adds the new species to the array along with its taxonomic information and lineage (if requested). If the array is not empty, it first checks if the species is already present in the array. If it is, it retrieves its taxonomic information (and lineage, if requested) from the array. If it is not present, the function adds the new species to the array and generates its taxonomic information (and lineage, if requested).

After processing the species information, the function iterates through the children of the "Hsp" node, looking for a node with the name "Hsp_hit-from". It retrieves the hit-from and hit-to positions from this node and calculates the percent identity and percent coverage of the HSP. It then generates a JSON object representing the HSP, including its hit-from and hit-to positions, percent identity, percent coverage, and length.

Finally, the function generates the complete JSON output for the HSP, based on the specified output mode. The bronze mode includes only the hit accession, fragment, and species information. The silver mode adds the HSP information to the bronze output. The gold mode adds additional information about the query and subject sequences to the silver output. The output is written to a file specified by the output variable.

## [XMLtoBlast.c](https://github.com/enashi04/blast-project/blob/e57c5a5908f1251c23defdb6afe7eae8558ded1b/BRISTOOL/code/XMLtoBLASTP.c)


