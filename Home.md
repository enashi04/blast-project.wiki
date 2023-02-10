# Welcome to the blast-project wiki!

This git contains the different files useful for the realization of the blast-project.

## What is the blast-project ? 
The students of the bioinformatics course need to consult the data through a blast every day. The purpose of this blast is to check the proximity between different proteins from the target protein (query). This proximity is called homology. 

In order to facilitate the students in bioinformatics in the consultation of these data, the blast project is then set up. 

## Blast-project: composition
This project is divided into two big parts:

### BALLAST
BALLAST is a program to predict local maximum segments form a single Blast database search and to highlight these divergent homologues.
Ballast take a Blast file, **_blastp_**, to look for the local maximum segments. 
This program has been realized in March 2000 but it's not valuable for the new blastp file format. 

### XMLParser
