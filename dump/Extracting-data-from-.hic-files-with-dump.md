The Juicebox tools command *dump* is used to extract data from .hic files. The .hic files can be local or stored on a web-accessible server. 

For programmatic access to .hic files, please see [straw, our fast data extraction software](https://github.com/theaidenlab/straw/wiki)

(To be completed, in the meantime also see http://www.aidenlab.org/commandlinetools/docs.html )

# Usage #
```
     juicebox dump <observed/oe/pearson/norm/eigenvector> <NONE/VC/VC_SQRT/KR> <hicFile(s)> <chr1> <chr2> <BP/FRAG> <binsize>
```
The “dump” command takes 7 arguments and produces text in sparse matrix format
(row, column, value). Hi-C matrices are symmetric. Here are the arguments:
* The kind of matrix you would like to dump. Must be one of 
observed/oe/norm/expected/eigenvector. The latter 3 will produce vectors.  
* The kind of normalization you want to apply. Must be one of 
NONE/VC/VC_SQRT/KR. VC is vanilla coverage, VC_SQRT is square root of vanilla 
coverage, and KR is Knight-Ruiz or Balanced normalization.
* The .hic file or files you want to dump. If you list multiple files, the 
matrices will be summed together then dumped
* chr1: The first chromosome. 
* chr2: The second chromosome. 
* The unit of resolution, BP/FRAG. BP is base-pair delimited resolution and 
FRAG is fragment delimited.
* The bin size. For BP, this must be one of <2500000, 1000000, 500000, 250000,
100000, 50000, 25000, 10000, 5000> and for FRAG this must be one of <500, 200,
100, 50, 20, 5, 2, 1>

-------------
Dump Examples
-------------
  ./juicebox dump observed KR filename.hic 1 1 BP 2500000 > chr1_2.5MB.txt
This will dump the observed matrix of chromosome 1 with KR normalization at 
2.5Mb resolution to the file chr1_2.5MB.txt

  ./juicebox dump norm VC filename.hic X X BP 5000 > chrX_norm.txt
This will dump the VC normalization vector of chromosome X at 5Kb resolution to
the file chrX_norm.txt

  ./juicebox dump oe NONE filename.hic 2 2 FRAG 10 > chr2_oe.txt
This will dump the O/E matrix with no normalization of chromosome 2 at 10f 
resolution.

  ./juicebox dump observed VC_SQRT filename.hic 1 5 BP 100000 > chr1_chr5.txt
This will dump the observed interchromosomal matrix of chromosome 1 vs 
chromosome 5 with square root VC normalization at 100Kb resolution to the file 
chr1_chr5.txt.