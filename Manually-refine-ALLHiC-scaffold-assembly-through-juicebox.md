# Introduction
The collapsed region and chimeric contig will usually affects the scaffolding result from ALLHiC. Althought we have developed ALLHiC_correct to reduce potential contig assembly error,  the effect can't be complete eliminate. For correcting assembly errors more intuitive, we can import results of ALLHiC into JuiceBox to interactively improve scaffold assembly.

# Dependencies
The examples below require:
- [Chromap](https://github.com/haowenz/chromap) 
- [matlock](https://github.com/phasegenomics/matlock) and [pairtools](https://github.com/open2c/pairtools)
- [3d-dna](https://github.com/aidenlab/juicer)
- [juicebox_scripts](https://github.com/phasegenomics/juicebox_scripts)
- [juicebox](https://github.com/aidenlab/Juicebox)


# Data prepare
Juicebox requires ***.hic*** and ***.assembly*** as input files.The former is a binary file that provides rapid random access to the hic matrices, the latter is a text file which records contigs contained in each scaffold and thire orientation.

- The *.assembly* file looks like:

![assembly_1.png](https://github.com/Yujiaxin419/my_graph/blob/main/assembly_1.png)
![assembly_2.png](https://github.com/Yujiaxin419/my_graph/blob/main/assembly_2.png)
- One line represent a scaffold
> [More infomation of *.hic*](https://github.com/aidenlab/juicer/wiki/Data)  

## *.assembly* files
The *.assembly* files can be converted from *.agp* files by a python script ```agp2assembly.py``` in [juicebox_scripts](https://github.com/phasegenomics/juicebox_scripts)
```
python agp2assembly.py groups.agp groups.assembly
```
- ```groups.agp``` :ALLHiC scaffold assembly result


## *.hic* files
*.hic* file needs uniq Hi-C mapping pairs to build HiC contact map. Therefore, we can filter mutiple aligment in ```prune.bam``` or remapping HiC reads to ```draft.asm.fasta```. There are two methods below:
### Method I. Filter bam using pairtools
Notice : the pre-filter bam was generate by ```-5SPM``` parameter.
#### Generate ```draft.asm.sizes``` file
```bash
samtools faidx draft.asm.fasta |cut -f 1,2 > draft.asm.sizes
```
- NOTICE: Contig assembly, ```draft.asm.fasta```, must be corresponding to ```groups.agp```. otherwise, errors are likely to occur in subsequent steps.
#### Identify valid Hi-C pair
- The valid pair looks like:

![image](https://pairtools.readthedocs.io/en/latest/_images/terminology.png)
> reference: [pairtools documentation](https://pairtools.readthedocs.io/en/latest/)

```bash
samtools view -h prune.bam | \ 
    pairtools parse -c draft.asm.sizes -o parsed.pairsam.gz
pairtools sort --nproc 8 -o sorted.pairsam.gz parsed.pairsam.gz
pairtools dedup --mark-dups -o deduped.pairsam.gz sorted.pairsam.gz
pairtools select \
    '(pair_type == "UU") or (pair_type == "UR") or (pair_type == "RU")' \
    -o filtered.pairsam.gz deduped.pairsam.gz

pairtools split --output-sam sample.filtered.bam filtered.pairsam.gz
```
#### Convert *.bam* file to long format used by juicer (*merged_nodups.txt*)
> [More infomation of long formats](https://github.com/aidenlab/juicer/wiki/Pre#long-format)
```
matlock bam2 juicer sample.filtered.bam out.links.txt
```
#### Creates a *.hic* file
```
sort -k2,2 -k6,6 out.links.txt > out.sorted.links.txt
bash 3d-dna/visualize/run-assembly-visualizer.sh -p false groups.assembly out.sorted.links.txt
```
Finally, ```groups.hic```will be create, which corresponding to ```groups.assembly```.

### Method II. Remapping Hi-C reads 
Benefit by choromap, This method is usually faster than method I. 
#### Mapping Hi-C reads to ```draft.asm.fasta``` using Chromap
```bash
## build index
chromap -i -r draft.asm.fasta -o index

## alignment
chromap --preset hic -x index -r draft.asm.fasta -1 HiC_read1.fq.gz -2 HiC_read2.fq.gz -o aln.pairs
```


#### Getting a *.hic* file from a *.pair* file and *.assembly* file
```bash
## Convert .pair file to merged_nodups.txt formats
grep -v '#' aln.pairs | \
  awk '{if($6!="+") $6=16; else $6=0; if($7!="+") $7=16; else $7=0} \
  $2<=$4{print $6, $2, $3, 0, $7, $4, $5, 1, "1 - - 1  - - -" } \
  $4<$2{print $7, $4, $5, 0, $6, $2, $3, 1, "1 - - 1  - - -" }' > out.links.txt

## creates a .hic file 
bash 3d-dna/visualize/run-assembly-visualizer.sh -p false groups.assembly out.links.txt 
```
- Similar with method I, ```groups.hic``` will be created.
--------


# Usage of juicebox
We recommend you study the usage of juicebox in [juicebox wiki](https://github.com/aidenlab/Juicebox/wiki). And there are some tutorials below which may be useful.

> 1. [The tutorial video for Juicebox Assembly Tools in youtube](https://www.youtube.com/watch?v=Nj7RhQZHM18)        
>  2. [Genome assembly cookbook of aidenlab](http://aidenlab.org/assembly/manual_180322.pdf)

--------
# Getting corrected scaffold assembly
We use ```juicebox_assembly_converter.py```, a python3 scripts in [juicebox_script](https://github.com/phasegenomics/juicebox_scripts), to genarete corrected ```.agp```, ```.fasta``` files.
```bash
## getting corrected scaffold after modified by juicebox
python juicebox_assembly_converter.py -a <modified_assembly> <original_premodification_fasta> -p <prefix> -s

## getting corrected contig after modified by juicebox
python juicebox_assembly_converter.py -a <modified_assembly> <original_premodification_fasta> -p <prefix> -s -c
```