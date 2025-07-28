# VirDisc introduction

**VirDisc** is a bioinformatics pipeline designed for the discovery of de novo assembled viral and viroid putative sequences for use within **CLC Genomics**, a data analysis software developed by Qiagen.

---

## 🔹 Overview

The pipeline processes Illumina sequencing data obtained from **plant rRNA-depleted total RNA**. Key steps include:

- **Quality trimming** of reads
- **De novo assembly**
- **Consensus sequence extraction** (minimum read depth: 10)
- Selection of **consensus sequences > 100 nt**

---

## 🔹 Sequence Identification

The selected consensus sequences undergo two major analyses:

1. **BLAST-based identification:**
   - Sequences are first analyzed using **MegaBLAST** (with local **NCBI nt** database).
   - Sequences with no hits are analyzed using **DIAMOND** (with local **NCBI nr** database).
   - **Results are visualized using Krona** to identify putative viral or viroid sequences.

2. **Protein domain identification:**
   - A **Pfam domain search** is performed using 6-frame translations of the consensus sequences.

To mitigate issues caused by high coverage (which may fragment assemblies), the entire pipeline is repeated using **1% of the trimmed reads**.

---

## 🔹 First line and process control

The pipeline also includes a control analysis using the trimmed reads for:

1. **Plant species identification:**
   - Assembly of the **chloroplast rbcL gene**
   - Identification using **MegaBLAST**
   - Visualization with **Krona**

2. **rRNA depletion assessment:**
   - Mapping reads to **nuclear and chloroplast rRNAs**
   - Evaluation of rRNA depletion efficiency and number of non-rRNA reads

3. **Sequencing control using ERCC spike-ins:**
   - Mapping to selected **ERCC sequences**
   - Monitoring of sequencing efficiency
   - Detection of **contamination** or **cross-talk** from control to diagnostic samples

---

## 🔹 Pipeline Diagram

<img width="1052" height="492" alt="flowchart" src="https://github.com/user-attachments/assets/7b3da61e-6f19-442e-a105-6d6c734f4782" />

***Figure 1:** Flowchart including dataflow and modules used in the VirDisc pipeline.* 
> - **Green**: Input files  
> - **Pink**: CLC internal applications  
> - **Beige**: CLC external applications  
> - **Orange**: BLAST databases  
> - **Blue**: Output files  

*Internal and external applications are numbered according to their corresponding module descriptions.*

---

## 🔹 Additional Resources

- Each pipeline module is [described](description) in detail in this wiki.
- CLC External Applications (CEAs) have dedicated GitHub pages (linked from their module descriptions).
- The wiki also includes:
  - Description of the **[analysis environment](environment)**
  - An **[installation guide](installation)** for setting up the pipeline

