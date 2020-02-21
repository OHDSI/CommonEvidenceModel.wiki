Post Processing - Evidence Unify
====================
This post processing step is to take all translated evidence and place into one unifyed table structure called CEM_UNIFIED. 

| Column | Description |
| --- | --- |
| ID | Unique identifier for each row |
| CONCEPT_ID_1 | Each row represents a pair of concepts, this is the first of the pair represented by an OMOP Concept ID |
| SOURCE_CODE_1 | For CONCEPT_ID_1 what was the original code provided by the source |
| SOURCE_CODE_TYPE_1 | For SOURCE_CODE_1, what was the type of code given by the source (e.g. MeSH) |
| CONCEPT_ID_2 | Each row represents a pair of concepts, this is the second of the pair represented by an OMOP Concept ID |
| SOURCE_CODE_2 | For CONCEPT_ID_2 what was the original code provided by the source |
| SOURCE_CODE_TYPE_2 | For SOURCE_CODE_2, what was the type of code given by the source (e.g. MeSH) |
| SOURCE_ID | Identifier for the source where this row of evidence came from |
| EVIDENCE_TYPE | Sometimes the source will provide additional qualifiers of the evidence (e.g. a publication is of type "Clinical Trial" or the stat provided is a PRR score) |
| RELATIONSHIP_ID | Description of the type of relationship between the two concepts for the row |
| STATISTIC_VALUE | The evidence provided by the source |
| STATISTIC_VALUE_TYPE | Describes what the STATISTIC_VALUE is |
| UNIQUE_IDENTIFIER | Some rows of evidence have a unique identifier (e.g. PMID), that is listed here |
| UNIQUE_IDENTIFIER_TYPE | Description of what the UNIQUE_IDENTIFIER is |
| COUNT_HOW | Describes how to use the evidence in aggregate |

Currently the evidence that is populated in the CEM_UNIFIED table includes:
 - Label data from SPLICER
 - Information from Medline using Winnenburg approach
 - Information from Medline using Avillach approach
 - Adverse event information from SemMedDB
 - European Product Label adverse event information
 - Spontaneous Report information from AEOLUS (PRR, ROR, CHI_SQUARE, COUNT)
 - Co-occurrence of terms found from PubMed
 - Clinical trial data from SPLICER (Randomized Trials with Parallel Assignment Only)
 
For more information on these data approaches [here](https://github.com/OHDSI/CommonEvidenceModel/wiki#data-status).

