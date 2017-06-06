# **Universal reader**
- Iteratively reads FastA, FastD, FastC, FastS and EFastS files. Return corresponding objects.
- Called by rsq.IO.reader(infile, ftype='guess')

## **Examples**

Read FastS file and print to stdout.
<pre><code>for item in rsq.IO.Reader("demo.fs"):
    print item</code></pre>
Output:
<pre>>YOR369C
CACGGAGCAGUUUAAUUAUCUUACUGUCGAAGAAGUCAAAAACUAGACUAUAUAUUAUUGAGAAGAAAAAUGUCUGACGUUGAAGAAGUCGUUGAAGUUCAAGAAGAAACUGUUGUUGAACAAACUGCCGAAGU
UACUAUCGAAGAUGCUUUGAAGGUUGUUUUGAGAACCGCUUUGGUUCACGAUGGUCUAGCUAGAGGUUUGAGAGAAUCUACCAAGGCUUUAACCAGAGGUGAAGCUUUAUUGGUUGUUUUGGUCAGCUCUGUUA
CUGAAGCUAACAUUAUCAAGUUGGUUGAAGGUUUGGCUAACGACCCAGAAAACAAGGUUCCAUUGAUCAAGGUUGCUGAUGCUAAGCAAUUAGGUGAAUGGGCUGGUUUGGGUAAGAUCGACCGUGAAGGUAAC
GCCAGAAAGGUUGUCGGUGCCUCCGUUGUUGUUGUCAAGAACUGGGGUGCUGAAACUGAUGAAUUGUCCAUGAUCAUGGAACACUUCUCCCAACAAUAAACGGUGUGAUGUUCAUUAGUACUUUUUCUAGAGUU
AGAUCACAUAAUAAUAUAUAGUUAAACUUUUAUUUAAUUGUAAGUUAUAU
...................(((((.........(((.........(((((((((((((((............((((((...((((((((.(((((.((((((.((.......)).)))))).............
.....(((((.....)))))............(((((.....)))))..(((..(.(((((...(((...((((.....((((((((...(((((((((.....))))..)))))))))))))...))))...)
))..)))))..)..)))..((((((..(....)..)))))).(((((((......((.((((((.(((..(((((((.......))))))).))).))))))))..)))))))....))))).(((((.((.((
(((......(((.((((..((((.((..(((....)))..)).))))..)))))))....(((.(((((((....))))).)).)))..............))))).)).)))))....))))))))....)))
))).....)))))))))))))))..)))...........)))))......      (-141.9)
...................(((((..(....(((((.........(((((((((((((((............((((((...((((((((.......((((((.((.......)).)))))).....((((((((
.....(((((...((.......))...))))).....))))))))...................(((((....)))))..((.(((((((.(((...))))))))))....)).....................
...................((((((..(....)..)))))).(((((((......((.((((((.(((..(((((((.......))))))).))).))))))))..)))))))............(((.((.((
(((..........((((..((((.((..(((....)))..)).))))..)))).......(((.(((((((....))))).)).)))..............))))).)).)))......))))))))....)))
))).....)))))))))))))))..)))))......)..)))))......      (-124.1)
......</pre>


