# 🔧 Installation Guide for VirDisc Pipeline

To use the **VirDisc** pipeline, several tools and dependencies must be installed. The pipeline is built as a **CLC workflow** containing both **internal and external CLC applications (CEAs)**. Therefore, the following are required:

- **CLC Genomics Workbench**
- **CLC Server**
- Proper installation and configuration of **CEAs and dependencies** across all job nodes
- The workflow must be **imported or manually reconstructed**

---

## 🖥️ Installing CLC Software

Up-to-date user manuals for installing CLC software:

- [CLC Genomics Workbench Manual (PDF)](https://resources.qiagenbioinformatics.com/manuals/clcgenomicsworkbench/current/User_Manual.pdf)
- [CLC Server Admin Manual (PDF)](https://resources.qiagenbioinformatics.com/manuals/clcserver/current/admin/User_Manual.pdf)

**Note:**  
To configure CLC Server components (e.g. importing CEA files), use the **admin web portal**.

---

## ⚙️ CEAs and Dependencies

As described in the module descriptions:

- **CEA001**, **CEA002**, and **CEA005** are open-access tools.
- **CEA003**, **CEA004**, **CEA007**, and **CEA008** are custom Python 3 scripts, available at:  
  ➤ [NPPO-NL CLC External Applications GitHub](https://github.com/NPPO-NL/CLC-External-Applications/)

### ➤ Python & BioPython
- Scripts **CEA003**, **CEA004**, and **CEA008** require:
  - **Python 3**
  - **BioPython v1.74**
- Ensure these are installed on **all job nodes**.

### ➤ NCBI Taxonomy
- **CEA007** and **CEA008** require the **NCBI taxonomy ID list**, downloadable from:  
  ➤ [NCBI Taxonomy FTP](https://ftp.ncbi.nih.gov/pub/taxonomy/)

### ➤ BLAST+ for CEA001
- Requires **BLAST+** (we used version **2.12.0**)  
- Download: [NCBI BLAST+ Latest](https://ftp.ncbi.nlm.nih.gov/blast/executables/blast+/LATEST/)

> ⚠️ If using a different version, adjust this in the **CEA config file** using the CLC Server portal.

- The **nt database** used in the pipeline can be downloaded from:  
  ➤ [NCBI nt.gz](https://ftp.ncbi.nlm.nih.gov/blast/db/FASTA/nt.gz)

> 💡 BLAST databases should be stored on **SSD drives** for optimal performance.

### ➤ KronaTools for CEA005
- Documentation and installation:  
  ➤ [KronaTools Wiki](https://github.com/marbl/Krona/wiki/KronaTools)

> Ensure both **taxonomy** and **accession-to-taxonomyID** databases are installed. These can be placed on any accessible location.

---

## 🧩 Importing CEA XML Configuration

1. Download the XML configuration file from:  
   ➤ [VirDisc Pipeline GitHub](https://github.com/NPPO-NL/VirDisc-pipeline)

2. Open the **CLC Server web portal**
3. Go to **Extensions → External Applications**
4. Click **"Import configuration..."**
5. Browse to and select the downloaded XML file  
   *(See Figure 1A & 1B below)*<br><br>

<img width="1101" height="705" alt="CLCportal" src="https://github.com/user-attachments/assets/633085ba-7023-4254-9078-08c22e3d52da" />


*Figure 1: CLC portal screenshots* 📸 *, illustrating how to import an external application configuration file **A** and the browse window **B**.*


### 🔧 Update Script Paths

After importing the XML:

- Ensure all **script/database paths** are accessible.
- If not, update them **manually** in the "Command line" textbox of each CEA configuration (Figure 2).<br><br>

<img width="1093" height="725" alt="external_application_editing_view" src="https://github.com/user-attachments/assets/75b02e0d-d061-4193-969d-5b2c8071bbea" />

*Figure 2:* 📸 *External Application editing view in the CLC portal*.  


More details on importing XML files:  
➤ [CLC Server Admin Manual](https://resources.qiagenbioinformatics.com/manuals/clcserver/current/admin/User_Manual.pdf)

---

## 📥 Importing the Workflow

1. Download the `VirDisc_pipeline.clc` file from:  
   ➤ [VirDisc GitHub Repository](https://github.com/NPPO-NL/VirDisc-pipeline)

2. In **CLC Genomics Workbench**, use the **Import Workflow** function

> ✅ If all CEAs are configured correctly, the workflow is ready to use.

If the configuration is incomplete or causes issues:

- Use **Figure 1** from the [introduction](Introduction) and **Figure 3** below to **manually reconstruct** the workflow.

*Figure 3: CLC visualization for manually rebuilding the VirDisc workflow.*