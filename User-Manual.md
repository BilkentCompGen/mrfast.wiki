mrFAST is a read mapper that is designed to map short reads to reference genome with a special emphasis on the discovery of structural variation and segmental duplications. mrFAST maps short reads with respect to user defined error threshold, including indels up to 4+4 bp. This manual, describes how to choose the parameters and tune mrFAST with respect to the library settings. mrFAST is designed to find 'all'  mappings for a given set of reads, however it can return one "best" map location if the relevant parameter is invoked.

**NOTE**: mrFAST is developed for Illumina, thus requires all reads to be at the same length. For paired-end reads, lengths of mates may be different from each other, but each "side" should have a uniform length.

**_If the lengths of the reads are not the same in a file, it may crash or output incorrectly formatted SAM files._**

***
## Citations
[Personalized copy number and segmental duplication maps using next-generation sequencing.](http://www.ncbi.nlm.nih.gov/pubmed/19718026) Can Alkan, Jeffrey M. Kidd, Tomas Marques-Bonet, Gozde Aksay, Francesca Antonacci, Fereydoun Hormozdiari, Jacob O. Kitzman, Carl Baker, Maika Malig, Onur Mutlu, S. Cenk Sahinalp, Richard A. Gibbs, Evan E. Eichler. Nature Genetics, Oct, 41(10):1061-1067, 2009.

[Accelerating read mapping with FastHASH.](http://www.ncbi.nlm.nih.gov/pubmed/23369189) H. Xin, D. Lee, F. Hormozdiari, S. Yedkar, O. Mutlu, C. Alkan. BMC Genomics, 14(Suppl 1):S13, 2013.

***

## General
Please pull the latest version from GitHub or download from [Sourceforge](http://mrfast.sf.net) page. Run 'make' to build mrFAST.

mrFAST:

1. generates an index of the reference genome and
2. maps the reads to reference genome.

**Requirements:**

* [zlib](http://zlib.net) for the ability to read compressed FASTQ and write compressed SAM files.
* C compiler (mrFAST is developed with gcc versions > 4.1.2)

**Building**

On Unix/Linux systems, we recommend using GNU gcc version > 4.1.2 as your compiler and type 'make' to build. Example: 

    linux> make
      gcc -c -O3 baseFAST.c -o baseFAST.o
      gcc -c -O3 CommandLineParser.c -o CommandLineParser.o
      gcc -c -O3 Common.c -o Common.o
      gcc -c -O3 HashTable.c -o HashTable.o
      gcc -c -O3 MrFAST.c -o MrFAST.o
      gcc -c -O3 Output.c -o Output.o
      gcc -c -O3 Reads.c -o Reads.o
      gcc -c -O3 RefGenome.c -o RefGenome.o
      gcc baseFAST.o CommandLineParser.o Common.o HashTable.o MrFAST.o Output.o Reads.o RefGenome.o  
	-o mrFAST -lz -lm
      rm -rf *.o

**Parallelization**: The best way to optimize mrFAST is to split the reads into chunks that fit into the memory of the cluster nodes, and implement an MPI wrapper in an _embarrassingly parallel_ fashion. The multithreaded version of mrFAST will be released after extensive testing. We recommend the following criteria to split the reads (assuming ~2 GB main memory):

* Single End Mode: The number of reads should be approximately ((M-600)/(4*L)) million where M is the size of the memory for the cluster node (in megabytes) and L is the read length. If you have more nodes, you can make the chunks smaller to use the nodes efficiently. For example, if the library length is 50bp and the memory of nodes is 2 GB, each chunk should contain (2000-600)/(4*50)= 7 million reads.
* Paired End Mode: The number of reads in each file should not exceed 1 million (500,000 pairs), however chunk size of 500,000 reads (250,000 pairs)  is recommended.
