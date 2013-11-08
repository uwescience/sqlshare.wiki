
## Interolog Background ##

Biology researchers are interested in patterns of protein interactions.  These [http://en.wikipedia.org/wiki/Protein–protein_interaction](protein interaction networks) are fundamental to many cellular processes, including DNA replication, transcription, and signaling.  Unfortunately, our knowledge of protein/protein interactions is incomplete.  Studying interactions is difficult and time-consuming.  There are [dozens of techniques](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC239356/pdf/590094.pdf), with different tradeoffs in terms of cost, applicability, and accuracy.

<img src="http://upload.wikimedia.org/wikipedia/commons/thumb/5/56/1dfj_RNAseInhibitor-RNAse_complex.jpg/227px-1dfj_RNAseInhibitor-RNAse_complex.jpg" style="float:right">

One way to enhance our knowledge of protein interaction networks is to generalize knowledge across species.  Given information about protein interactions in species A, can we use this knowledge to make inferences about species B? The answer turns out to be yes.  We leverage the concept of a biological [ortholog](http://en.wikipedia.org/wiki/Ortholog#Orthology), which are proteins in different species that descended from a common ancestor.  An useful property of orthologs is that they behave in similar ways in both species -- this is called [annotation transfer](http://genome.cshlp.org/content/14/6/1107.full.pdf+html). Suppose we have a _pair_ of orthologs from two species A and B.  Suppose the proteins from species A demonstrate an interaction.  By virtue of annotation transfer, we expect the proteins in species B to demonstrate a similar interaction.

This basic intuition is captured in the concept of [interologs](http://en.wikipedia.org/wiki/Interolog).  An interolog is a pair of orthology pairs that preserve a protein/protein interaction.  An interolog can be visualized as a square.  The nodes represent proteins.  The horizontal edges represent protein/protein interactions, and the vertical edges represent orthology relationships.  The figure below depicts an interolog relationship between proteins in yeast and worm.

![](https://gist.github.com/7andrew7/7373722/raw/59e7fc89a40d2662989e97754edfd41a2721cc68/interolog-figure.png)

## Analyzing Interologs with SQL

It is straightforward to model 