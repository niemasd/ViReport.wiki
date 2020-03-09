# Input Files
ViReport takes as input 2 files: viral sequences (FASTA) and a list of sample times for each sequence (TSV).

## Viral Sequences
The viral sequences must be in the [FASTA format](https://en.wikipedia.org/wiki/FASTA_format). Avoid using special characters in the sequence identifiers (ideally, use only alphanumeric and underscore). You can provide DNA or amino acid sequences (ViReport will automatically detect the sequence type). Below is an example of a valid sequence file:

```
>influenza_sample1_USA
ACGTACGTACGT...
>influenza_sample2_Canada
ACCTACGTACGT...
>influenza_sample3_Mexico
ACCTACCTACGT...
```

## Sample Times
Sample times must be provided in the Tab-Separated Values (TSV) format. Specifically, it must be a TSV with 2 columns: sequence IDs (column 1) and sample times (column 2). Each sequence in the viral sequences FASTA file must have a sample time. Sample times must be provided in the ``YYYY-MM-DD`` format. If a sample time is only ``YYYY-MM``, it will be interpreted as ``YYYY-MM-01`` (i.e., the first day of the month). If a sample time is only ``YYYY``, it will be interpreted as ``YYYY-01-01`` (i.e., the first day of the year). Below is an example of a valid sample time file to pair with the example viral sequence file shown above (where ``<TAB>`` denotes a tab character, i.e., ``\t``, not the actual string ``"<TAB>"``):

```
influenza_sample1_USA<TAB>2020-02-25
influenza_sample2_Canada<TAB>2020-02-24
influenza_sample3_Mexico<TAB>2019-11-25
```