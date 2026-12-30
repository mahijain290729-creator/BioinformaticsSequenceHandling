# BioinformaticsSequenceHandling
# FASTA Sequence Analysis

Reads FASTA files and reports length, AT content, GC content and base composition for each sequence.

## Files
- `Bioinformatics - sequence handling nb.ipynb`: the code, with output
- `sequence.fasta`: input data from NCBI
- `output.txt`: results

## How to run
1. Open the notebook in Google Colab.
2. Choose Runtime → Run all.

To analyse your own data, upload any `.fasta` file to Colab and run the analysis again.

## Dataset
NCBI accessions: NC_001422.1 (PhiX174), NC_012920.1 (human mitochondrion),
NM_001042576.2 (Humans ribosome binding protein)

## Notes
AT and GC percentages are calculated over the full sequence length, so ambiguous bases such as N lower both.
