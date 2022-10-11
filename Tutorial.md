# Tutorial: using iravnet to obtain intron retention associated variant

## Preparation

### System requirements

 - CPU: 4vCPUs
 - Memory: 8GByte RAM
 - Free space: 150GByte

### Pull singularity images

Use the following command to pull the required singularity images.

```
mkdir $PWD/image
singularity pull $PWD/image/sra-tools_3.0.0.sif docker://ncbi/sra-tools:3.0.0
singularity pull $PWD/image/star_2.7.5c.sif docker://aokad/star:2.7.5c
singularity pull $PWD/image/iravnet_0.1.0b15.sif docker://friend1ws/iravnet:0.1.0b15
```

### Download reference files

Use the following command to download the reference.

 - GRCh38.d1.vd1.fa.tar.gz  
    md5: 3ffbcfe2d05d43206f57f81ebb251dc9  
    file size: 875.3 MB

 - star-2.7.5c_GRCh38.d1.vd1_gencode.v36.tgz  
    md5: acafb76bba5e3e80eb028dc05f002ffc  
    file size: 25 GB

 - GRCh38.d1.vd1_GATK_indices.tar.gz  
    md5: f64be73587a7f376c0d8353f1636dca7  
    file size: 104 KB

```
mkdir $PWD/reference

wget https://api.gdc.cancer.gov/data/254f697d-310d-4d7d-a27b-27fbf767a834 -O $PWD/reference/GRCh38.d1.vd1.fa.tar.gz
tar -xvf $PWD/reference/GRCh38.d1.vd1.fa.tar.gz -C $PWD/reference/
rm $PWD/reference/GRCh38.d1.vd1.fa.tar.gz

wget https://api.gdc.cancer.gov/data/c0008693-0583-4eac-bd5c-583070763893 -O $PWD/reference/star-2.7.5c_GRCh38.d1.vd1_gencode.v36.tgz
tar -xvf $PWD/reference/star-2.7.5c_GRCh38.d1.vd1_gencode.v36.tgz -C $PWD/reference/
rm $PWD/reference/star-2.7.5c_GRCh38.d1.vd1_gencode.v36.tgz

wget https://api.gdc.cancer.gov/data/2c5730fb-0909-4e2a-8a7a-c9a7f8b2dad5 -O $PWD/reference/GRCh38.d1.vd1_GATK_indices.tar.gz
tar -xvf $PWD/reference/GRCh38.d1.vd1_GATK_indices.tar.gz -C $PWD/reference/
rm $PWD/reference/GRCh38.d1.vd1_GATK_indices.tar.gz
```

### Download ClinVar data files

Use the following command to download ClinVar data files.

 - clinvar_20200113.vcf.gz  
    md5: 4228564a483611e90a9df1a0bf557eca  
    file size: 24 MB

```
mkdir $PWD/database
wget https://ftp.ncbi.nlm.nih.gov/pub/clinvar/vcf_GRCh38/archive_2.0/2020/clinvar_20200113.vcf.gz -P $PWD/database/
wget https://ftp.ncbi.nlm.nih.gov/pub/clinvar/vcf_GRCh38/archive_2.0/2020/clinvar_20200113.vcf.gz.tbi -P $PWD/database/
```

### Sequence data

RNA-sequencing of 465 lymphoblastoid cell lines from the 1000 Genomes is available from public sequence repository services. (BioProject ID: PRJEB3366):

https://www.ncbi.nlm.nih.gov/Traces/study/?acc=ERP001942&o=acc_s%3Aa

[SRA-toolkit](https://github.com/ncbi/sra-tools) is a set of tools for working with data registered in the SRA.

Use the following command to download sequence data.  
We use ERR188021 as an example.
```
mkdir -p $PWD/fastq/ERR188021
singularity exec $PWD/image/sra-tools_3.0.0.sif fasterq-dump -e 8 -O $PWD/fastq/ERR188021 ERR188021
```

Create a shell script named $PWD/run_STAR.sh and write the following command.
```
#!/bin/bash
set -euxo pipefail 

SAMPLE=$1

# STAR
/usr/local/bin/STAR \
  --genomeDir $PWD/reference/star-2.7.5c_GRCh38.d1.vd1_gencode.v36 \
  --readFilesIn $PWD/fastq/${SAMPLE}/${SAMPLE}_1.fastq $PWD/fastq/${SAMPLE}/${SAMPLE}_2.fastq \
  --outFileNamePrefix $PWD/bam/${SAMPLE}/${SAMPLE}. \
  --runThreadN 4 --outSAMstrandField intronMotif --outSAMunmapped Within --alignMatesGapMax 500000 \
  --alignIntronMax 500000 --alignSJstitchMismatchNmax -1 -1 -1 -1 --outSJfilterDistToOtherSJmin 0 0 0 0 \
  --outSJfilterOverhangMin 12 12 12 12 --outSJfilterCountUniqueMin 1 1 1 1 --outSJfilterCountTotalMin 1 1 1 1 \
  --chimSegmentMin 12 --chimJunctionOverhangMin 12 --outSAMtype BAM Unsorted

# samtools sort
/usr/local/bin/samtools sort \
  -T $PWD/bam/${SAMPLE}/${SAMPLE}.Aligned.sortedByCoord.out \
  -@ 4 -m 3G \
  $PWD/bam/${SAMPLE}/${SAMPLE}.Aligned.out.bam \
  -O bam > $PWD/bam/${SAMPLE}/${SAMPLE}.Aligned.sortedByCoord.out.bam

# samtools index
/usr/local/bin/samtools index \
  $PWD/bam/${SAMPLE}/${SAMPLE}.Aligned.sortedByCoord.out.bam

# Remove temporary files
rm $PWD/bam/${SAMPLE}/${SAMPLE}.Aligned.out.bam
```

Next, run the script file created above.

```
singularity exec $PWD/image/star_2.7.5c.sif bash $PWD/run_STAR.sh ERR188021
```

## iravnet

This step gets intron retention associated variant.

Create a shell script named $PWD/run_iravnet.sh and write the following command.
```
#!/bin/bash
set -euxo pipefail 

SAMPLE=$1

mkdir -p $PWD/iravnet/${SAMPLE}

# iravnet get
iravnet get $PWD/bam/${SAMPLE}/${SAMPLE}.Aligned.sortedByCoord.out.bam \
  $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.vcf.tmp1 $PWD/reference/GRCh38.d1.vd1.fa

bcftools norm $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.vcf.tmp1 \
  -f $PWD/reference/GRCh38.d1.vd1.fa > $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.vcf.tmp2

# iravnet annotate
iravnet annotate $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.vcf.tmp2 \
  $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.vcf \
  --gnomad_exome https://storage.googleapis.com/gcp-public-data--gnomad/release/2.1.1/liftover_grch38/vcf/exomes/gnomad.exomes.r2.1.1.sites.liftover_grch38.vcf.bgz \
  --gnomad_genome https://storage.googleapis.com/gcp-public-data--gnomad/release/3.0/vcf/genomes/gnomad.genomes.r3.0.sites.vcf.bgz \
  --clinvar $PWD/database/clinvar_20200113.vcf.gz

bgzip -c $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.vcf > $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.vcf.gz
tabix -f -p vcf $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.vcf.gz
bcftools filter -e "INFO/GNOMAD_GENOME[0] > 0.01 | INFO/GNOMAD_EXOME[0] > 0.01 \
  | IR_MT / (SJ_WT + IR_MT) < 0.1 | IR_MT_MOH < 25" $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.vcf.gz \
  > $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.filt.vcf

# iravnet filt_bam
iravnet filt_bam $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.filt.vcf \
  $PWD/bam/${SAMPLE}/${SAMPLE}.Aligned.sortedByCoord.out.bam \
  $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.filt.bam

# samtools index
samtools index $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.filt.bam

# bgzip & tabix
bgzip -f $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.filt.vcf
tabix -f -p vcf $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.filt.vcf.gz

# Remove temporary files
rm -rf $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.vcf.tmp1
rm -rf $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.vcf.tmp2
rm -rf $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.vcf
```

Next, run the script file created above.
```
singularity exec $PWD/image/iravnet_0.1.0b15.sif bash $PWD/run_iravnet.sh ERR188021
```

After successful execution, you will be able to find the result file names as `$PWD/iravnet/ERR188021/ERR188021.iravnet.filt.vcf.gz`.


## Appendix
### Download gnomAD data files

You can also download the gnomAD data files to local storage and run `iravnet annotate`.

Use the following command to download gnomAD data files.

 - gnomad.exomes.r2.1.1.sites.liftover_grch38.vcf.bgz  
    md5: cff8d0cfed50adc9211d1feaed2d4ca7  
    file size: 86 GiB
 - gnomad.genomes.r3.0.sites.vcf.bgz  
    md5: f3501102192975da34b5d2c32f7c0791  
    file size: 236 GiB

```
mkdir -p $PWD/database

wget https://gnomad-public-us-east-1.s3.amazonaws.com/release/2.1.1/liftover_grch38/vcf/exomes/gnomad.exomes.r2.1.1.sites.liftover_grch38.vcf.bgz -P $PWD/database/
wget https://gnomad-public-us-east-1.s3.amazonaws.com/release/2.1.1/liftover_grch38/vcf/exomes/gnomad.exomes.r2.1.1.sites.liftover_grch38.vcf.bgz.tbi -P $PWD/database/

wget https://gnomad-public-us-east-1.s3.amazonaws.com/release/3.0/vcf/genomes/gnomad.genomes.r3.0.sites.vcf.bgz -P $PWD/database/
wget https://gnomad-public-us-east-1.s3.amazonaws.com/release/3.0/vcf/genomes/gnomad.genomes.r3.0.sites.vcf.bgz.tbi -P $PWD/database/
```

Next, run iravnet annotate
```
iravnet annotate $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.vcf.tmp2 \
  $PWD/iravnet/${SAMPLE}/${SAMPLE}.iravnet.vcf \
  --gnomad_exome $PWD/database/gnomad.exomes.r2.1.1.sites.liftover_grch38.vcf.bgz \
  --gnomad_genome $PWD/database/gnomad.genomes.r3.0.sites.vcf.bgz \
  --clinvar $PWD/database/clinvar_20200113.vcf.gz
```
