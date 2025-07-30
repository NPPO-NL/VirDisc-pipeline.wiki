# Analysis environment

CLC Genomics Workbench installed for multiple users needs to be connected to CLC Server. Licenses can be assigned to users upon opening of the workbench and files could be stored on a storage disk connected to the CLC Server and JobNodes. Making use of CLC external applications is a feature of CLC Server. Therefore, end users are mandatory to select CLC Server to run the VirDisc pipeline. Subsequently, the server distributed analyses to Jobnodes (Figure). 

CLC software running on the server and jobnodes were all installed on an ubuntu linux version 20.04.4.LTS system. The server was a 4 cores 16GB RAM machine with 8GB RAM assigned to the CLC software. All Jobnodes were 8 cores and 64GB RAM machines with 50GB RAM assigned to the CLC software. The VirDisc pipeline runs in approximately 18 hours using a dataset of 2Gbases 150PE WGS Illumina reads.

<img width="390" height="228" alt="CLC" src="https://github.com/user-attachments/assets/3b5ce0cc-ef8a-4116-8d2b-114fca28390b" />

*Figure: Simple visualization of a CLC architecture example.*
