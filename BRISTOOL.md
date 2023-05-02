# BRISTOOL

The main goal of BRISTOOL is to enrich the blast data and convert it into a more readable file type (JSON).

Here are the different files present to realize BRISTOOL : 

## parsing.c
EXECUTABLE
## option.c

This C code provides some functions to parse the command-line arguments passed to the program. The code is contained in a file called options.c and it includes a header file options.h and another header file log.h for logging purposes.

The code includes the following functions:

### help(char **argv): 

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

## parameters.h
## blastInfo.c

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

## fillStructure.c

The function fillStructure() reads a file called "taxonomy.dat" and fills a structure called "SpeciesInfo". This function takes the file buffer as an input and returns a pointer to the filled structure.

The structure "SpeciesInfo" contains information about different species, such as their names, IDs, and parent IDs. The function reads the input file line by line, and for each line, it extracts the required information and fills the structure accordingly.

The code starts by allocating memory for the output structure using the malloc function. Then, it uses the strtok function to extract the first line of the file buffer, which is skipped since it only contains the header of the file.

Next, a loop is initiated that iterates over the number of species defined by the constant "SPECIES_SIZE". For each iteration, the function extracts the required information from the current line using the sscanf function, which reads formatted data from a string.

After that, the function converts the ID of the species from a string to an integer using the atoi function. If the ID of the species matches the index of the current iteration, the function proceeds to extract the parent ID of the species from the line by iterating over the characters of the line and counting the number of tab characters. Once the ninth tab character is encountered, the function extracts the parent ID of the species from the remaining characters of the line.

Finally, the function fills the current position of the output structure with the extracted information and moves to the next line of the file buffer.

If the ID of the species does not match the index of the current iteration, the function fills the current position of the output structure with empty values.

## hashmap.c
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

## lineage.c


## extractmotifs.c
## retrieveInfo.c
## XMLtoBlast.c


