This workflow outlines how to transfer coordinates of CDS (ie exons) from genome scaffolds to genes. A GFF file with mRNA and CDS regions was published and with the oyster genome -Zhang, G; Fang, X; Guo, X; Li, L; Luo, R; Xu, F; Yang, P; Zhang, L; Wang, X; Qi, H; Zhu, Y; Yang, L; Huang, Z (2012) Genomic data from the Pacific oyster (Crassostrea gigas). GigaScience. http://dx.doi.org/10.5524/100030

<hr>
<img src="https://www.evernote.com/shard/s10/sh/9eb7c221-8d27-476f-b009-6e0d815b228e/62be962180ae36159e30683aec067ab7/deep/0/Screenshot%205/24/13%201:47%20PM.png" alt="Screenshot%205/24/13%201:47%20PM" width = 60%/>
<hr>

Files were separated based on Column3 (in TextWrangler) uploaded to SQLShare.
In SQLShare they were _Edited_ to have only Gene IDs in Column9 (for joining purposes).

<img src="https://www.evernote.com/shard/s10/sh/473da017-8dcb-4923-aec5-d6e1e4708559/461b3c1ad4ee355a73e8c2fe8bee0516/deep/0/Screenshot%205/24/13%201:49%20PM.png" alt="Screenshot%205/24/13%201:49%20PM" width = 60% />
<hr>
<https://sqlshare.escience.washington.edu/sqlshare#s=query/sr320%40washington.edu/oyster_v9_mRNA%20GFF>
<hr>
<img src="https://www.evernote.com/shard/s10/sh/44246e68-def8-413c-a360-77303bc3922b/32f4c61c7c83bcba0b2e2e7703ed7f2d/deep/0/Screenshot%205/24/13%201:54%20PM.png" alt="Screenshot%205/24/13%201:54%20PM" width = 60% />
<hr>
<img src="https://www.evernote.com/shard/s10/sh/70fdac3f-eb29-4580-ad5c-4df3af8cd1e7/391d14510152050d860e73eceaacfd5e/deep/0/Screenshot%205/24/13%201:56%20PM.png" alt="Screenshot%205/24/13%201:56%20PM" width = 60% />
<hr>
<https://sqlshare.escience.washington.edu/sqlshare#s=query/sr320%40washington.edu/Snapshot%20of%20CDS%20GFF>
<hr>

Next step is to join the two files on Column9 (GeneID) and then change Start and Stop (C4 and C5) numbers so are able to map CDS (in the correct orientation - 5' 3') to the genes. Eventually hope to develop gene specific "genome browser".

**Left Join**

<img src="https://www.evernote.com/shard/s10/sh/8d833949-a09b-45be-b142-ffecaf902dc6/b9985e140715f5da74bdefd95e30bca9/deep/0/Screenshot%205/24/13%202:01%20PM.png" alt="Screenshot%205/24/13%202:01%20PM" width = 70%/>
<hr>

**Query producing new coordinate system**  

<img src="https://www.evernote.com/shard/s10/sh/ea3337d6-5d69-4cb0-97b9-2896242e0351/da1e5fa48d4498c56ec546a0512d40b2/deep/0/Screenshot%205/24/13%202:08%20PM.png" alt="Screenshot%205/24/13%202:08%20PM" width = 70%/>

<hr>
<img src="https://www.evernote.com/shard/s10/sh/7116a491-1efc-4138-aa8e-8ea1bc343a93/bdfa4c97fd99175e9553880cb9179997/deep/0/Screenshot%205/24/13%202:12%20PM.png" alt="Screenshot%205/24/13%202:12%20PM" width = 60%/>

<hr>
**Creating new GFF**

    SELECT
    cd.Column9 as seqname,  
    cd.Column2 as source,  
    cd.Column3 as feature, 
   
    Case when Column7 = '+'
    then Column4 - mRNA_start + 1
    Else mRNA_end - Column4 + 1
    END as start,
  
    Case when Column7 = '+'
    then Column5 - mRNA_start + 1
    Else mRNA_end - Column5 + 1
    END as [end],
  
    cd.Column6 as score,  
    cd.Column7 as strand,  
    cd.Column6 as frame,  
    cd.Column6 as attribute  
  
    FROM 
    [sr320@washington.edu].[CDS GFF with Gene start and stop] cd
   
    Order by Column1 Desc, Column9 --makes it easy to see big genes
    
<img src="https://www.evernote.com/shard/s10/sh/bdc51cbb-1256-4877-96f1-80c5f9a54251/03201a84927e6a94be1b36868847a213/deep/0/Screenshot%205/24/13%202:29%20PM.png" alt="Screenshot%205/24/13%202:29%20PM" width = "60%"/>  

<img src="https://www.evernote.com/shard/s10/sh/e773d9c8-0364-41d1-ad89-0a81d9460a75/a81ee415349b8b7601a2c4d4c46f249e/deep/0/Screenshot%205/24/13%202:31%20PM.png" alt="Screenshot%205/24/13%202:31%20PM" width = "40%"/>
<hr>
<https://sqlshare.escience.washington.edu/sqlshare#s=query/sr320%2540washington.edu/Gene%20Specific%20CDS%20GFF&q=>
<hr>

Now this can be downloaded and used in Genome Browser (ie IGV)

_**NOTE Updated 3/26/13 - IGV (and likely other software) does not want minus frame start and stop flipped**_

<img src="https://www.evernote.com/shard/s10/sh/e09d9e2f-ef4b-4447-9896-9e51b969547b/906ba8e3a966a411da29e56c7439b372/deep/0/Screenshot%205/24/13%202:34%20PM.png" alt="Screenshot%205/24/13%202:34%20PM" width = "60%"/>
<hr>
<img src="https://www.evernote.com/shard/s10/sh/e12f9ec7-3f81-4d9b-94a9-91af0bf36719/3ec74d706b2c112e7949c4739cc1ea1c/deep/0/Screenshot%205/24/13%202:38%20PM.png" alt="Screenshot%205/24/13%202:38%20PM" width = "60%"/>
<hr>
<img src="https://www.evernote.com/shard/s10/sh/8524a6e1-f9ba-4f99-9ceb-0aed11c9a7d2/593005e19016ed71f355120bb7fefce0/deep/0/Screenshot%205/24/13%202:41%20PM.png" alt="Screenshot%205/24/13%202:41%20PM" width = "60%"/>



    
    
​