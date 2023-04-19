# Welcome to the blast-project wiki!

This git contains the different files useful for the realization of the blast project.

## What is the blast project? 
The students of the bioinformatics course need to consult the data through a blast every day. This blast aims to check the proximity between different proteins from the target protein (query). This proximity is called homology. 

In order to facilitate the students in bioinformatics in the consultation of these data, the blast project is then set up. 

## Blast-project: composition
This project is divided into two big parts:

### BALLAST
BALLAST is a program to predict local maximum segments from a single Blast database search and to highlight these divergent homologs.
BALLAST takes a Blast file, **_blastp_**, to look for the local maximum segments. 
This program was realized in March 2000 but is not valuable for the new blastp file format. 

### BRISTOOL
BRISTOOL is a C program that allows the enrichment of blast data and parsing it.
The original file format (blastp) is difficult for bioinformaticians to analyze. This is why the tool allows on the one hand to convert this file into JSON, a much better readable file type, and on the other hand to add the necessary information for the analysis.