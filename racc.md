## **RNA accessibility**

Based on the quantification result of RSQ, the accessibility of a given transcript can be easily quantified. 

Let <i>A<sub>ij</sub>=1</i> denotes that structure <i>T<sub>j</sub></i> is accessible at the <i>i</i>th position, otherwise <i>0</i>. If transcript <i>T</i> has a miRNA binding targets located from <i>s</i> to <i>e</i>, <i>1≤s<e≤L</i>, on its primary sequence, then its overall accessibility for the miRNA is calculated by 

[[https://github.com/tsznxx/imgs/blob/master/rsq/acc.png]]

The product of <i>A<sub>ij</sub></i> from <i>s</i> to <i>e</i> means that a continuous region is considered to be accessible only when all the positions inside are accessible.
