# **[FastC](mformat#FASTC) constraints generation**

- Folding constraints can be provided by users if applicable.
- It can also be inferred from the RNA structure profiling data.
- Two kinds of constraints can be merged by **intersection** or **union**.


# **User defined constraints**

Although RSQ provides default ways to infer constraints from RNA structure profiling data, more reliable constraints inferred from other sources, such as CLIP observed RBP binding events, will be really helpful.

RSQ accepts user defined constraints in [FastC](mformat#FASTC) format. 

- For example, a gene is known to be bound by an RNA binding protein (motif UUUSGCGC), the binding sites are labeled as single-stranded (indicated as 'x').
- Double-stranded constraints are indicated as '|'.
- Demo constraints example
<pre>>Demo-partial
GUCAGCCCAAGGCCAACCCCACUGUCACUCUGU<font color=red>UUUCGCGC</font>UCCCGCCCUCCUCUGAGGAGCUCCAAGCCAACAAGGCCACACUAGUGUGUCUGAUCAGU
.................................xxxxxxxx...........................................................</pre>

# **RNA structure profiling data inferred constraints**

- For PARS data with both single- and double-strand information, an "exclusive" method will be applied to find regions exclusively to be single- or double- strand.
- For other technologies with only single-strand information, the regions with top depth are constrained as single-stranded.
<pre><code>usage: rsq FastC generate [-h] -i sce_genes.fd [-m {p,f,l,e,n}] [-st 0.05]
                          [-vt 0.05] [-o sacCer2.fc] <br>
Program: rsq FastC generate (Generating FastC format data.) <br>
optional arguments:
  -h, --help            show this help message and exit <br>
Input options:
  -i sce_genes.fd       Gene sequence in FastD format.
  -m {p,f,l,e,n}, --method {p,f,l,e,n}
                        Methods to convert FastD data to FastC format. 'p' for
                        'percentile', 'f' for 'fisher exact test', 'l' for
                        'log2(S+1)/(V+1)','e' for 'exclusive' and 'n' for
                        'none'.
  -st 0.05, --sthreshold 0.05
                        Threshold for S1 (loops) data.
  -vt 0.05, --vthreshold 0.05
                        Threshold for V1 (stems) data. <br>
Output:
  -o sacCer2.fc, --output sacCer2.fc
                        Output file. Default is stdout. <br>
dependency rsq</code></pre>

### Constraints inferring methods

<table align=center BORDER="1" CELLPADDING="5" CELLSPACING="2" BORDERCOLOR="00FFFF">
    <tr><td><b>Method</b></td><td><b>Data type</b></td><td><b>Constraints</b></td></tr></b></font>
    <tr><td>'p': percentile</td><td>Either single- or double-stranded</td><td>Positions with depth higher than specified percentile will be set as constraints.</td></tr>
    <tr><td>'f': fisher exact text</td><td>Both single- and double-stranded</td><td>Positions with significantly higher depth on one than the other.</td></tr>
    <tr><td>'l': log2(S+1)/(V+1)</td><td>Both single- and double-stranded</td><td>Positions with log2 ratio higher or lower than threshold.</td></tr> 
    <tr><td>'n': none</td><td>Any data type</td><td>No constraints are inferred.</td></tr>
</table>

### Example:

- <pre><code>> rsq FastC generate -i test.fd -m e -o test.fc</code></pre>

# **Merge constraints**

- When both constraints are provided, the constraints can be merged by doing either union or intersection on two constraints.
<pre><code>usage: rsq FastC merge [-h] -i sample.fc [sample.fc ...] [-m {i,u}]
                       [-o merged.fc]<br>
Program: rsq FastC merge (Merge FastC files.)<br>
optional arguments:
  -h, --help            show this help message and exit<br>
Input options:
  -i sample.fc [sample.fc ...], --infiles sample.fc [sample.fc ...]
                        A list of FastC files.
  -m {i,u}, --method {i,u}
                        Method used to merge constraints.'i' for interstion
                        and 'u' for union.<br>
Output:
  -o merged.fc, --output merged.fc
                        Output file. Common constraints are shown in the
                        output file.<br>
dependency rsq</code></pre>

### Examples:

- Given constraints from different sources:
<pre>&gt;Demo-partial-1
GUCAGCCCAAGGCCAACCCCACUGUCACUCUGU<font color=red>UUUCGCGC</font>UCCCGCCCUCCUCUGAGGAGCUCCAAGCCAACAAGGCCACACUAGUGUGUCUGAUCAGU
.................................xxxxxxxx...............||||..............xxx.......|||.............
&gt;Demo-partial-2
GUCAGCCCAAGGCCAACCCCACUGUCACUCUGU<font color=red>UUUCGCGC</font>UCCCGCCCUCCUCUGAGGAGCUCCAAGCCAACAAGGCCACACUAGUGUGUCUGAUCAGU
............xxx..................xxxxxxxx...............||||..............|||.......................
</pre>
- **Union**: merge constraints, conflict constraints are set to '.'
<pre><code>> rsq FastC merge -i partial1.fc partial2.fc -m u -o partial_union.fc</code></pre>
- Output:
<pre>&gt;Demo-partial-1
GUCAGCCCAAGGCCAACCCCACUGUCACUCUGU<font color=red>UUUCGCGC</font>UCCCGCCCUCCUCUGAGGAGCUCCAAGCCAACAAGGCCACACUAGUGUGUCUGAUCAGU
............xxx..................xxxxxxxx...............||||........................|||.............</pre>
- **Intersection**: take only common constraints
<pre><code>> rsq FastC merge -i partial1.fc partial2.fc -m i -o partial_intersection.fc</code></pre>
- Output:
<pre>&gt;Demo-partial-1
GUCAGCCCAAGGCCAACCCCACUGUCACUCUGU<font color=red>UUUCGCGC</font>UCCCGCCCUCCUCUGAGGAGCUCCAAGCCAACAAGGCCACACUAGUGUGUCUGAUCAGU
.................................xxxxxxxx...............||||........................................</pre>
