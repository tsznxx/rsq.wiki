# Mapping instructions to transcriptome and/or genome

- This instruction is used to map the RNA structure profile data to transcriptome and/or genome. 
- Finally the file is converted to BigWig format.

### Step 0: Requirements

|  Tools   |                  Link                                             |
|:------   |:------------------------------------------------------------------|
| bowtie2  |[http://sourceforge.net/projects/bowtie-bio/files/bowtie2/2.2.5/](http://sourceforge.net/projects/bowtie-bio/files/bowtie2/2.2.5/) |
| samtools |[http://samtools.sourceforge.net/](http://samtools.sourceforge.net/) |
| ngslib   |[https://github.com/tsznxx/ngslib/wiki](https://github.com/tsznxx/ngslib/wiki) |
| rsq      |[https://github.com/tsznxx/rsq/wiki](https://github.com/tsznxx/rsq/wiki) |

### Step 1: Build index using Bowtie2-build

- Remove sequences like chr\*\_XXXXX from *hg19\_all.fa*
<pre><code># Filter out chrom names containing "\_"
&gt;awk '{if ($1 ~/&gt;/) {if ($1 ~/\_/) choose=0; else choose=1} if(choose == 1) print}' hg19_all.fa &gt;hg19.fa
&#35; Filter out chromosome names with "_"
&gt;awk '{if($3 !~/\_/) print}' hg19_RefSeq_all.genepred >hg19_RefSeq.genepred</code></pre>
- Remove non-polyA RNAs as many as you can from *hg19_RefSeq_all.genepred*
<pre># Custom designed script to remove small noncoding RNAs (starts with NR_ and shorter than 200 nt)
&gt; python filterout_sncrna.py hg19_RefSeq.genepred >hg19_RefSeq_rmsncRNA.genepred</pre>
- Remove genes on 'chr\*\_XXXX' from *hg19\_RefSeq\_rmsncRNA.genepred*
- Relabel duplicate transcript names. Duplicate names can be shown as NR_110999:2/4, which means this is the 2nd of the 4 replicates.
<pre><code>&gt;wCleanTranscriptome.py hg19_RefSeq_rmsncRNA.genepred > hg19_RefSeq_clean.genepred</code></pre>
- Build Bowtie2 index
<pre><code>&gt;wBedToFasta.py -i hg19_RefSeq_clean.genepred -g hg19.fa -f genepred -o hg19_RefSeq_clean.fa
&gt;bowtie2-build hg19.fa,hg19_RefSeq_Relabel.fa hg19_merge</code></pre>
**Note**: When *wBedToFasta.py* runs, an index file is built for *hg19.fa* as *hg19.fa.fai*. This file contains chrom names and sizes in the first two columns, and can be used in the following BAM->BigWig step.<br>
An alternative way to generate a chromosome sizes file is using UCSC executable [faSize](http://hgdownload.cse.ucsc.edu/admin/exe/linux.x86_64/faSize):
<pre><code>&gt;faSize -detailed hg19.fa >hg19.sizes</code></pre>

### Step 2: Mapping and sorting

- Using bowtie2 default reporting strategy, so that at most one alignment is reported for each read.
- Parameters in red are set specifically for the data we are using. Users can tune alignment parameters according to their own data quality.
<pre><code>&gt;bowtie2 <font color=red>-3 50</font> -p 10 -x hg19_merge -1 GM12878_S1_1.fastq -2 GM12878_S1_2.fastq|samtools view -Sbh - |samtools sort - GM12878_S1
&gt;samtools index GM12878_S1.bam</code></pre>

### Step 3: RNA structure profile extraction (BAM->BigWig)

- This step is technology dependent. Here we take PARS data as an example.
- The upstream -1 position is the recognition site.
- Multiple BAM files are accepted. BigWig files will be created for each BAM file.
<pre><code>&gt;wProfileExtraction.py --input GM12878_S1.bam GM12878_V1.bam --anno hg19_RefSeq_clean.genepred --chrsizes hg19.fa.fai --shift -1</code></pre>

<div class="footer">
    &copy; 2013, Yunfei Wang (yfwang0405ATgmail.com), The University of Texas at Dallas
</div>