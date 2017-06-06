# **[FastD](mformat#FASTD) Generation**

- When strand-specific BigWig files are ready, secondary structure depth information can be generated when a Bed region is given.
<pre><code>usage: rsq genFastD [-h] [-a sacCer2_SGDother.gpd] -i interested.bed
                    [-g sacCer2.fa] [-S sacCer_SS [sacCer_SS ...]]
                    [-D sacCer_DS [sacCer_DS ...]] [-d 5]
                    [-m {truncate,extend}] [-l 3000] [-wS 0.5 [0.5 ...]]
                    [-wV 0.5 [0.5 ...]] [-o sacCer2.fd] <br>
Program: rsq genFastD (Generating FastD format data.)<br>
optional arguments:
  -h, --help            show this help message and exit<br>
Input options:
  -a sacCer2_SGDother.gpd, --annotation sacCer2_SGDother.gpd
                        Gene annotation file in GenePred (.gpd) format. See
                        UCSC genePred format for details.
  -i interested.bed, --interested interested.bed
                        Interested Bed regions for structures quantification.
  -g sacCer2.fa, --genome sacCer2.fa
                        Genome file in Fasta format.
  -S sacCer_SS [sacCer_SS ...], --single-prefix sacCer_SS [sacCer_SS ...]
                        Prefixes of BigWig files for single-strand depth in
                        format: prefix_plus.bw and prefix_minus.bw.
  -D sacCer_DS [sacCer_DS ...], --double-prefix sacCer_DS [sacCer_DS ...]
                        Prefixes of BigWig files for doublestrand depth in
                        format: prefix_plus.bw and prefix_minus.bw.<br>
Parameters:
  -d 5, --depth 5       Minimum coverage depth. For data has either stem or
                        loop data, depth = #reads / RNA_length. For data has
                        both stem and loop, depth = (#stems+#loops) /
                        RNA_length. [default = 5]
  -m {truncate,extend}, --method {truncate,extend}
                        Transcripts grouping method. Default is 'truncate'.
  -l 3000, --length 3000
                        Maximum sequence length. Longer sequences are not
                        included in output files. Set '0' if no limitation.
                        [default = 3000]
  -wS 0.5 [0.5 ...], --Sweights 0.5 [0.5 ...]
                        Weights for single-strand replicates. Weight ranges in
                        [0,1]. NOTE: sum(weights) dosen't need to be 1.
                        [default = [1.0, ..., 1.0]].
  -wV 0.5 [0.5 ...], --Vweights 0.5 [0.5 ...]
                        Weights for double-strand replicates. Weight ranges in
                        [0,1]. NOTE: sum(weights) dosen't need to be 1.
                        [default = [1.0, ..., 1.0]].<br>
Output:
  -o sacCer2.fd, --output sacCer2.fd
                        Output file. Default is stdout.<br>
dependency rsq,ngslib
</code></pre>

### Example:

- <pre><code>> ./rsq genFastD -a hg19_RefSeq_clean.genepred.gz -g ~/Data/genomes/hg19/hg19.fa -i test.bed \\
-S test_S1_rep1 test_S2_rep2 -D test_V1_rep1 test_V1_rep2 -wS 0.7 0.8 -wV 0.6 0.9 -m extend -d 5 -l 3000 -o test.fd</code></pre>

### Output：

- <pre>Open genome and BigWig files ...
Generating FastD file ...
A total of 1 Bed regions are processed.
0 item(s) failed to pass depth (>=5) filter.
0 item(s) failed to pass length (<=3000) filter.
Finally 9 item(s) were written into test.fd
Gene groups were written into test.grp.</pre>


<div class="section" id="TRANSGROUP">

## **Topic 1: Group Transcripts**

Multiple transcript can be transcribed from a genomic locus. Possible reasons are:

1. Alternative splicing
2. Dynamic usage of promoters
3. Co-transcribed mRNA and noncoding RNA
4. Nested transcription within another gene

When RNA structure profiling technologies capture conformation information from a genomic locus, the signals can be from any (polyA) RNA transcribed from this locus. Thus the transcripts should be grouped together for the following analysis.

### Strategy 1: Extended grouping.

1. For a given genomic region, all overlapping transcripts are grouped together.
2. Other transcripts overlapped with any transcript in this group will be added in the group in iteration, until no more transcripts can be added in.
3. An extended region will be defined to cover all the transcripts in the group.
4. Signals in the extended region will be re-distributed among all transcripts in the group.

An example for HSPD1 gene locus. The highlighted region is the query BED region.

<table align=center><tr><td>[[Image:AMIfv95LjGNfftZ1t_afp_XOJlKeF79JuRZqrauoLJdae5qVBXQlc-VzafJU58HDFCR86E98cxaTOfw-RmQQzXjKpIiLhd6jq896XgE4BFbqPKAfkdrrlaverxFYOsRdarpWrPK7tTap1kU7kfR_wFlaImQTQGkyCg;size=1000]]</td></tr></table>


### Strategy 2: Truncated grouping.

1. For a given genomic region, all overlapping transcripts are grouped together.
2. Transcripts are truncated to fit the region. 
3. Signals in the region will be re-distributed among all transcripts in the group.

An example for HSPD1 gene locus.
<table align=center><tr><td>[[Image:AMIfv97tnUuBQK7XYhD58DrEO8SEJ0Oeod63jEGB4lYhvpV9LsJbMocPCymGo5e5ALfqVV3C8QrzMLMi8_66b14LZtKIra6Gs243nfnZpyxYC6X4QhBzt4Jz8rjYWNCYEOah36ul8UrGTSbXYcwGoGMco9l3LPFsBg;size=1000]]</td></tr></table>
</div>

<div class="section" id="FASTDMERGE">

## **Topic 2: Merge replicates**

- When biological/technical replicates are available, RSQ can merge their depth by weights.
- Weights are defined from either prior knowledge or **Fitness scores** to the known structures.
- NOTE: Weights are contribution ratio of each replicate, so they are limited to range in [0,1], but are not constrained to sum to 1.

### Example

- Using Fitness scores to known structures as weights
<pre><code># Get FastD depth of known genes (known.bed)
&gt; rsq genFastD -a hg19_RefSeq_clean.genepred.gz -g ~/Data/genomes/hg19/hg19.fa -i known.bed \
-S test_S1_rep1 -D test_V1_rep1 -m trucate -d 5 -l 0 -o known.fd <br>
&#35; Calculate fitness scores
&gt; rsq fitness -d known.fd -s known.fs -t 0 -o known.fitness <br>
&#35; Calculate average fitness scores
&gt; awk 'BEGIN{FS=OFS="\t";aS=0;aD=0;cnt=0}{aS+=$2;aD+=$3;cnt+=1}END{print "wS="aS/cnt,"wD="aD/cnt}' known.fitness</code></pre>

### Output:

- Weights for replicate 1
<pre>wS=0.793248     wD=0.696645</pre>
- Similarly to replicate 2
<pre>wS=0.765488     wD=0.686589</pre>

### Final weights:

- wS = [0.793, 0.765]
- wD = [0.697, 0.687]
</div>
