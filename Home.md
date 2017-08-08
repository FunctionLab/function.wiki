Welcome to the function wiki!


## Building genesets

Supported databases: OMIM, HGMD, GWASCAT, GO

Disease genes from OMIM, propagated with Disease Ontology

    python flib/utils/build_genesets.py -o disease.gmt -d OMIM -p

Human gene ontology, biological process genes, filtered by experimental evidence

    python flib/utils/build_genesets.py -o gene-ontology.gmt -d GO -n biological_process -e EXP IDA IPI IMP IGI IEP -p

