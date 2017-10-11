
This section links to material on the changes and new functionality planned or underway for BRCA Exchange development.

This page is updated quarterly. To get the most recent roadmap, please see our [Waffleboard](https://waffle.io/bd2kgenomics/brca).

***

## Big Picture

* [Here](https://docs.google.com/document/d/1ha3hTsu2JdH5pYVZfZ1Oo9dBVFxJlER3MTrnKHrbh3s/edit?usp=sharing) are notes from a brainstorming meeting on upcoming development priorities.  

* The UCSC and ETH Zurch BRCA Exchange teams held a joint meeting in Santa Cruz on Aug 21-23, 2017. Here are some [planning notes](https://docs.google.com/document/d/1n8UMr4zJgG2skk-JyHYQbM2gSdDmkFP-cyGamwoYeC8/edit?usp=sharing), the meeting  [agenda](https://docs.google.com/document/d/1_UXS_hXzQ1fu-Mrey1xlnWSYYfEfHIVbU37bj0B43FE/edit?usp=sharing), and [meeting report](https://docs.google.com/document/d/1kHzFSup5OPwL2NyU0mwoZYGE0009kIKZ6hnUSEn_mxs/edit?usp=sharing) with slides.

***

## Portal Development

* Mobile app (Faisal)

* Restructure the help pages.  [Here](https://docs.google.com/a/ucsc.edu/document/d/1uGwxT32X4-TPSV6-fioj59LAiTmOtFb1_Vhgv3ghAfA/edit?usp=sharing) is a prototype page for background information targeted to a BRCA testing patient.  [Here](https://docs.google.com/document/d/1j7Yc48pgv3xEUnNffp1GXvuFiGL72bjQrwFe7L6phz4/edit?ts=597788e0) is an outline of questions to ask of stakeholders such as patient advocates ([Amy](https://ucsc-cgl.atlassian.net/wiki/display/DIS/Amy+Coffin%3A+Curation+of+online+help+and+educational+material+for+BRCA+Exchange)).  And [here](https://docs.google.com/a/soe.ucsc.edu/document/d/1a5cZiRAd21nolavKSLcW_eSHkyZ-IJup4yaEOJvxFog/edit?usp=sharing) is a recent draft.

* Reporting on Beacons of all variants.  This code was developed by Audrey, and has not yet been integrated into the pipeline. There are throughput issues with all-against-all Beacon searches.  [These](https://drive.google.com/open?id=1TALr-H1HepT0N_oTBKQN1Zr7uvxY3Hs5qU9AjP0cCUI) wireframes propose an alternative approach, whereby Beacon data is fetched or refreshed per-variant, as demanded by users.

* Literature search: currently refining the method for production (Audrey, Chloe).

* BRCA Exchange / MuPIT integration (Melissa)

* Implement BRCA Exchange News (see the [wireframes](https://docs.google.com/presentation/d/1_nrMLev7kFo9pcNPDVA26mFaI6Fjc0TdWov_bcpT-Wg/edit#slide=id.p)).  (Charlie)

* Expand the suite of unit tests ([Collin](https://ucsc-cgl.atlassian.net/wiki/display/BRCAEX/Collin+Abidi%3A+Unit+Testing))

***


## Collecting and presenting variant-level evidence

### Splicing and prediction of truncation
* [Team Splicing](https://ucsc-cgl.atlassian.net/wiki/display/DIS/Team+Splicing) is gathering the ingredients for computing the splicing prior, including predicting truncating variants (Tyler, Melissa M, Luis).  These documents describe respectively the [method](https://docs.google.com/document/d/1RVMKMGpkRJ9Ej9thVwmML8zZaci9R6gyQ8a3WmLPggw/edit?usp=sharing) and the [data](https://docs.google.com/document/d/1oXXEKKdqsBUfT7e8BKmhGEUNUqwzyH73HucuzyaDqnc/edit?usp=sharing), and [this](https://docs.google.com/presentation/d/1qKPQ0cQBi0dweD-q32PQR2r7j5U78zj1e1B1edfhT5c/edit?usp=sharing) document shows wireframes for splicing data visualization.  Finally, [this](https://docs.google.com/presentation/d/1195v-QnOi_PTc-a-X3d2Fyv2mO96xRq1rBbv5d7IvDA/edit?usp=sharing) document lists pseudocode for calculating the priors.

### Gathering and presenting allele frequency data
* Adding subpopulation data from ExAC: 

    * The BRCA Exchange output data now includes allele counts, allele numbers, homozygous counts and allele frequencies for the seven ExAC subpopulations: AFR, AMR, EAS, FIN, NFE, OTH, SAS.

    * Prototype allele frequency graphs are under development ([Joe](http://brcaexchange-dev.cloudapp.net:9001/))

* Incorporating data from gnomAD: Awaiting the release of "gnomAD minus TCGA" (Sam)


***

## Collecting case-level evidence

* See the [draft specification](https://docs.google.com/document/d/1Sf9IeCZtjiN39pk6KQ101r-mtkAcO5oBB8C0UfbbFTg/edit?usp=sharing) of forms of evidence by analysis type.

### Analysis Types

* Co-occurrence
    * See the [draft specification](https://docs.google.com/document/d/1dnQaRebqlEauLbT3z1Puk_Mi61KspIrmoUU2zzOH4Yg/edit?usp=sharing) for the data needed for co-occurrence (Melissa).

* Summary family history
    * See the UCSC [IRB exemption](https://drive.google.com/open?id=0B5RbGUy2SNSMWjhDNU03TzVKV2M) for the ENIGMA [pilot](https://drive.google.com/open?id=0B5RbGUy2SNSMVVlZTEw1OWVvYjQ)

### Data collection issues

* Parsing text data from images of reports
    * OCR methods ([Chloe](https://ucsc-cgl.atlassian.net/wiki/display/DIS/Chloe+Dlott%3A+Interpreting+images+of+patient+medical+records)).  
    * We have some scans of blank test order forms [here](https://drive.google.com/drive/folders/0ByXL2gFeQzlXd21oa1NpLWNDT0E?usp=sharing)

* Managing redundancy: one-way cryptographic hashes ([Johnnie](https://ucsc-cgl.atlassian.net/wiki/display/BRCAEX/Johnnie+Chang%3A+One-Way+Cryptographic+Hashes+for+Patient+Data))
 
