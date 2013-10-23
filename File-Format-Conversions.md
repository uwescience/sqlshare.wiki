Examples of queries that will convert between standard file formats
<hr>
### methratio (BSMAP) to GFF

```
SELECT 
chr as seqname,  
'methratio' as source,  
'CpG' as feature, 
pos as start,
pos + 1 as [end],
ratio as score,  
strand,  
'.' as frame,  
'.' as attribute

FROM [sr320@washington.edu].     
[BiGO_betty_plain_methratio_v1.txt] betty 
where 
context like '__CG_' --_=single character wildcard
and
CT_Count > 9
```
Explanation:
<hr>
### methratio (BSMAP) to IGV

```
SELECT 
chr as seqname,  
pos - 1 as start, -- compensating for going to zero-based
pos + 1 as [end], 
'CG' as feature, 
ratio as score

FROM [sr320@washington.edu].     
[BiGill_methratio_v9_A.txt] yel 
where 
context like '__CG_' --_=single character wildcard
and
CT_Count >= 5​
```
Explanation:
<hr>

###Methratio outputs to format needed for methylKit in SQLShare

starting file for Gill: BiGill_methratio_v9_A
starting file for Gonad: BiGO_betty_plain_methratio_v1

Used 3 steps in SQLshare - 
here is workflow for gill:
```
step1
SELECT 
  chr as chr,
  pos as start,
  '+' as strand,
  cast (CT_count as float) as CT_count,
  cast (C_count as float) as C_count
FROM [sr320@washington.edu].[BiGill_methratio_v9_A.txt]
  where 
context like '__CG_'
and
  CT_Count >= 5 
and 
  ratio <> 'NA'
```
step2

```
  SELECT 
  chr as chr,
  start as start,
  strand as strand,
  CT_count as CT_count,
 C_count as C_count,
  C_count/CT_count as freqC
FROM [mgavery@washington.edu].[test]
```
step3
```
SELECT 
  chr as chr,
  start as start,
  strand as strand,
  CT_count as CT_count,
  freqC as freqC,
    1-freqC as freqT
FROM [mgavery@washington.edu].[test2]
```
--
name of step3 table: [mgavery@washington.edu].[BiGill_v9_A_MethylKit]

here is workflow for gonad:
step1

```
SELECT 
  chr as chr,
  pos as start,
  '+' as strand,
  cast (CT_count as float) as CT_count,
  cast (C_count as float) as C_count
FROM [sr320@washington.edu].[BiGO_betty_plain_methratio_v1.txt]
  where 
context like '__CG_'
and
  CT_Count >= 5 
and 
  ratio <> 'NA'
```
step2

```
SELECT 
  chr as chr,
  start as start,
  strand as strand,
  CT_count as CT_count,
 C_count as C_count,
  C_count/CT_count as freqC
FROM [mgavery@washington.edu].[test_GO]
```
step3

```
 SELECT 
  chr as chr,
  start as start,
  strand as strand,
  CT_count as CT_count,
  freqC as freqC,
    1-freqC as freqT
    FROM [mgavery@washington.edu].[test2_GO]
```

name of step3 table: [mgavery@washington.edu].[MethylKit_BiGO]

downloaded files as .csv..

screenshot of an example file

![ss](https://www.evernote.com/shard/s74/sh/051a489f-2851-4320-a613-ee1402417b30/ef6a40b2af6e77ae6c03fa0dda46b527/res/ef950e69-87f7-4f3a-812d-962cdbcadb32/gill_methylkit.txt-1.jpg?resizeSmall&width=832)