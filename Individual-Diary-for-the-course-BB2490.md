# Monday 27/11 
### Group meeting where we worked upon the following:
                
                 * Started the presentation for Seminar 1.
                 * Made a schedule for our work during the 1st week and split the tasks and responsibilities.
                 * Discussed about our approach on the task and the steps we should take.
                 * Found information regarding oomycetes and P. andina.
                 * Agreed that our chosen assembler should have the following properties:

                         1. It will work for eukaryotic genomes.
                         2. It will handle short reads originating from Illumina sequencing.
                         3. It will handle repetitive regions.
                 

# Tuesday 28/11
### Individual tasks of the day:

                 * Looked at the available assemblers list in Uppmax and found out properties for all of them. 
                   Afterwards, made a list of the assemblers I judged that would be the most suitable for use in 
                   our project. The final choice of the assembler will be decided in the next meeting.
                 * Downloaded the sequence data from the project folder to my personal folder.
                 * Edited a part of the presentation for Seminar 1.

# Wednesday 29/11
Group meeting to decide the 3 most optimal assemblers for use in our project. We ruled out most of them and ended up with 3: AbySS, Velvet and SOAPdenovo. We also finalized our presentation for Seminar 1 on 30/11 and the Gannt schedule which we are going to follow during the project.

# Thursday 30/11 - Seminar 1
We attended seminar 1, where we presented our project and our plan. We also demonstrated which tools we are going to use in this timeframe. After the seminar we had a group meeting, where we searched online for more information regarding our chosen assemblers. We created a file where we stored the found information.

### Individual tasks:
I found a tutorial on how to use AbySS for assembling short reads. I read through the tutorial and followed the instructions on the webpage on how to make an assembly given certain fasta files. I made the exercise as training for the upcoming actual assembly part of the project.

# Friday 1/12
Group meeting where we started the assembly of p.andina genome. We tried different commands and different k-mer choice. Specifically, we tried assembling the genome using 15, 30 and 48 as k-mer sizes and we used Abyss as our assembler. After we encountered some minor problems in the creation of the sbatch file (mostly stupid mistakes!) we eventually submitted our jobs. I chose 30 k-mer length in my job and I included the following command in my sbatch file:

`abyss-pe name=p_andina k=30 in='/path/SRR1817238.fastq.gz'`

where
abyss-pe: instructs the assembler to run
name: the output file name
k: k-mer choice
in: input file

The sbatch file was successfully submitted using the command:

`sbatch -A g2017020 -t 10:00:00 -p core -n 8 -o p_andina_k_30.out sbatch_template.sh`

where
-A g2017020: specifies that the job is associated with the project 2017020
-t 10:00:00: the total computation and compiling time
-p core: specifies that I used a core partition
-n 8: CPU (number of cores) that I requested
-o p_andina_k_30.out: the output file

-------------------------Results pending------------------------------