# Bader2027
Data repository for 10X Genomics datasets related to manuscript: Bader, D.L.V. et al 2027.

### Purpose
This repository includes paired heavy and light chain antibody sequences identified in SC01 mice, a humanized V(D)J-rearranging mouse line with the human IGHV1-46\*01 and IGKV3-20\*01 genes knocked in. 

*Data 1.   SC01_unimmunized.csv.gz* <br>
Naïve B cells were isolated from the splenocytes of unimmunized SC01 mice by fluorescence-activated cell sorting (FACS) without antigen-probe selection, and subjected to 10x Genomics paired heavy/light chain BCR sequencing to characterize the baseline naïve antibody repertoire in an antigen-unbiased manner.

*Data 2.   SC01_GT1_immunized_sorted.csv.gz* <br>
Antigen-specific (561c-GT1++) memory B cells (MBCs) were isolated from SC01 splenocytes harvested 6 weeks post-vaccination by FACS and subjected to 10x Genomics paired heavy/light chain BCR sequencing. Epitope-specific knock-out (KO) probes were included in the sort to allow bioinformatic quantification of epitope-specific responses. Sequences with an antigen barcode (AgBC1) count greater than 100 are considered 561c-KO probe-positive, indicating recognition of epitopes outside the CD4-binding site targeted by 561-class antibodies (GT1++KO+).

*Data 3.   SC01_GT1_elicited_561c_mAbs.xlsx* <br>
This repository contains information that links GT1-elicited 561-class memory B cells and their corresponding inferred germline (iGL) precursors selected and expressed as monoclonal antibodies for biophysical characterization.  

Together, this repository hosts the processed datasets that were used to evaluate a germline-targeting priming immunogen, 561c-GT1 gp151, in its capacity to elicit immune responses with 561-class immunogenetic signatures (IGHV1-46\*01/IGKV3-20\*01-paired BCRs).
<br>
<br>

### Directory Structure
```
Bader2027/
├── data/
|   ├── SC01_unimmunized.csv.gz              # paired H/L 10x dataset (naive, not probe specific)
|   ├── SC01_GT1_immunized_sorted.csv.gz     # paired H/L 10x dataset (post-vaccination, sorted 561c-GT1++)
|   └── SC01_GT1_elicited_561c_mAbs.xlsx     # info sheet on characterized 561-class mAbs
└── README.md
```

### Data

This repository includes three datasets.

*Data 1.*
*SC01_unimmunized.csv.gz* includes the processed 10X dataset with paired heavy and light chain sequences recovered from unimmunized SC01 mice. In addition to having all AIRR compliant fields, this dataset contains the following columns:

| Column | Description |
|---|---|
| `barcode` | The barcode from the 10x GEM |
| `sequence_id` | Sequence ID assigned in processed 10x Genomics dataset |
| `animal_id` | Unique ID for individual SC01 mice {m1, m2, ..., m6} |
| `cluster` | cluster ID pairing B cells derived from the same clonal lineage following the nomenclature: "animal-ID_mouseIGHV_mouseIGKV_#clone_#sequence" |
| `LCDR3_length` | LCDR3 length (aa) in Kabat (IMGT length -2) |
| `HCDR3_length` | HCDR3 length (aa) in Kabat (IMGT length -2) |
<br>

*Data 2.*
*SC01_GT1_immunized_sorted.csv.gz* includes the processed 10X dataset with paired heavy and light chain sequences recovered from antigen-specific cell sorting after immunization. In addition to having all AIRR compliant fields, this dataset contains the following columns:

| Column | Description |
|---|---|
| `barcode` | The barcode from the 10x GEM |
| `sequence_id` | Sequence ID assigned in processed 10x Genomics dataset. ID was used for naming vaccine-elicited antibodies |
| `animal_id` | Unique ID for vaccine-recipient SC01 mice, following the nomenclature as XX-Y {XX = group_id ; Y = #unique number} e.g. BB-15 |
| `AgBC1` | Antigen-specific barcode 1 (KO probe UMI count; >100 = GT++KO+ positive) |
| `epitope_specific` | TRUE (GT++KO-) or FALSE (GT++KO+), KO-positive MBCs are determined bioinformatically with 561c-KO probe UMI counts greater than 100 |
| `cluster` | cluster ID pairing MBCs derived from a single progenitor B cell following the nomenclature: "animal-ID_mouseIGHV_mouseIGKV_#clone_#sequence" |
| `timepoint` | Weeks post priming. 6 (group B), 12 (groups BB and BP) |
| `vaccine_regimen` | Prime (561c-GT1 >> ), GT1-boost (561c-GT1 >> 561c-GT1), PBS-boost (561c-GT1 >> PBS) |
| `group_id` | Prime (B), GT1-boost (BB), PBS-boost (BP) |
| `LCDR3_length` | LCDR3 length (aa) in Kabat (IMGT length -2) |
| `HCDR3_length` | HCDR3 length (aa) in Kabat (IMGT length -2) |
| `561c_key_mutations_light_count` | Number (#) of key 561-class mutations in light chain |
| `561c_key_mutations_heavy_count` | Number (#) of key 561-class mutations in heavy chain |
| `561c_key_mutations_light` | List of key 561-class mutations in heavy chain (Kabat numbering) |
| `561c_key_mutations_heavy` | List of key 561-class mutations in light chain (Kabat numbering) |
<br>

*Data 3.*
*SC01_GT1_elicited_561c_mAbs.xlsx* contains sequences and binding affinity data for 561-class monoclonal antibodies (mAbs) elicited post vaccination with 561c-GT1 gp151 immunogens in SC01 mice. The inferred germline (iGL) precursor mAbs corresponding to the selected MBCs are included. These mAbs are representative of GT1-elicited 561-class memory B cells (MBCs) and were expressed as IgG for biophysical characterization. This excel sheet contains the following information:

| Column | Description |
|---|---|
| `Antibody name` | Antibody identifier as reference in Bader, D.L.V. et al 2027 |
| `Sequence ID` | Sequence ID assigned in processed 10x Genomics dataset |
| `Tissue` | MBC, GC, or naive |
| `Group` | Prime (B), GT1-boost (BB), PBS-boost (BP) |
| `561-class type` | Type I (9-aa LCDR3); Type II (10-aa LCDR3); Type III (8-aa LCDR3) |
| `561-class key HCDR3 residues` | X number of total 6 key 561-class bnAb-like HCDR3 residues (max = 6/6) |
| `Affinity by SPR (M)` | Dissociation constant (KD) of the antibody binding to 561c-GT1 Env trimer, measured by SPR in molar units |
| `v_SHM_aa_heavy` | Frequency (%) of SHM in variable heavy chain (VH) gene |
| `v_SHM_aa_light` | Frequency (%) of SHM in variable light chain (VK) gene |
| `561c_SHM_heavy` | Number (#) of key 561-class mutations in heavy chain |
| `561c_SHM_light` | Number (#) of key 561-class mutations in light chain |
| `HCDR3 length` | HCDR3 length (aa) in Kabat (IMGT length -2) |
| `LCDR3 length` | LCDR3 length (aa) in Kabat (IMGT length -2) |
| `aa_sequence_heavy` | Amino acid sequence (V-D-J) of heavy chain |
| `aa_sequence_light` | Amino acid sequence (V-J) of light chain |
